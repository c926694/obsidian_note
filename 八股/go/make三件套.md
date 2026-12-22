# Slice

## 底层结构

切片是对数组的封装。实际上是一个结构体,包含三个字段:长度、容量、数组

```go
type slice struct {
	array unsafe.Pointer // 指向底层数组的指针
	len   int            // 当前元素个数
	cap   int            // 底层数组可用容量
}
```

## 扩容机制

按以下三步计算新容量：

1. **大跨度扩容**：如果期望容量 `newLen > 2 * oldCap`，直接使用 `newLen` 作为目标容量。
2. **常规增长**：
   - 当 `oldCap < 256` 时，新容量翻倍：`newCap = 2 * oldCap`。
   - 当 `oldCap >= 256` 时，循环按平滑公式递增：`newCap += (newCap + 3*256) / 4`，直到 `newCap >= newLen`（增长比例从 2 倍平滑过渡到接近 1.25 倍）。
3. **内存对齐（`roundupsize`）**：算出逻辑容量后，再按元素字节大小对照 Go 内存分配器的 size class 规格向上取整，最终得到的容量可能略大于公式计算值。

## 切片截取与函数传参的行为逻辑

把切片截取和函数传参放在一起看，核心只有一条规则：**切片本身是包含 `(array, len, cap)` 三个字段的 24 字节结构体，赋值与传参都是对这三个字段的值拷贝，拷贝后两个切片的 `array` 指针指向同一个底层数组**。

由此可以直接推导出所有常见行为：

1. **修改已有索引的元素（`s[i] = x`）**：只要未发生扩容，新旧切片共享同一块底层数组内存，修改元素会互相影响；若一方 `append` 触发扩容，底层数组会重新分配并拷贝，之后双方指向不同数组，修改互不影响。
2. **函数内 `append` 是否对调用方可见**：
   - 传切片值（`func f(s []int)`）：形参的 `len` 和 `cap` 是独立副本。即使函数内 `append` 没有触发扩容、确实把新元素写入了原底层数组，调用方的 `len` 依然没有增加，看不到新增元素；如果触发了扩容，形参的 `array` 指针指向了新数组，调用方更看不到。
   - 需要修改调用方的长度或底层数组指向时，必须返回新切片（`s = append(s, x)`）或传入切片指针 `*[]int`。

# Map

## 底层结构与关键设计原因

Go 的 `map` 在运行时是一个指向 `hmap` 结构体的指针，底层采用**数组 + 桶链表（拉链法）**的哈希表结构：

- **`hmap` 头部**：记录元素总数 `count`、桶数量对数 `B`（桶数组长度为 `2^B`）、哈希种子 `hash0`、当前桶数组指针 `buckets`、扩容期间的旧桶数组指针 `oldbuckets` 及迁移进度 `nevacuate`。
- **`bmap` 桶结构**：每个桶存放 **8 组键值对**、对应的 **8 个 1 字节 `tophash`**，以及指向下一个溢出桶的指针 `overflow`。

**两个关键底层设计原因**：

1. **为什么桶内先连续存 8 个 key、再连续存 8 个 value？**  
   如果按 `key1, val1, key2, val2` 交替存放，对于 `map[int8]int64` 这类 key 与 value 字节对齐要求差异大的类型，每对元素之间都会插入 7 字节内存对齐填充。把 8 个 key 放一起、8 个 value 放一起，可以彻底消除键值对之间的对齐空洞，显著节省内存。
2. **为什么额外存 8 个 `tophash`（哈希值的高 8 位）？**  
   查找 key 时，先用哈希值的低 `B` 位定位目标桶，然后在桶内先逐个比对 1 字节的 `tophash`：不相等直接跳过，只有 `tophash` 相等时才去做昂贵的完整 key 相等比较（如长字符串比对），大幅加速桶内查找。

```go
type hmap struct {
	count      int            // 当前元素总数
	flags      uint8          // 状态标志位（用于检测并发写）
	B          uint8          // 桶数量为 2^B
	noverflow  uint16         // 溢出桶数量近似值
	hash0      uint32         // 哈希种子（防哈希碰撞攻击）
	buckets    unsafe.Pointer // 指向当前 []bmap 桶数组
	oldbuckets unsafe.Pointer // 扩容时指向旧 []bmap 桶数组，非扩容时为 nil
	nevacuate  uintptr        // 扩容迁移进度，编号小于该值的旧桶已完成迁移
	extra      *mapextra      // 保存预分配及正在使用的溢出桶指针，辅助 GC
}
```

## 为什么 map 遍历顺序是随机的

1. 扩容搬迁会改变键值对所在的桶位置，map 本身就不承诺固定顺序。
2. 为了防止业务代码误依赖某种固定遍历顺序，Go 运行时在每次 `range` 遍历前，故意生成一个随机起始桶编号和随机桶内起始槽位，保证遍历结果随机。

需要按序输出时，将全部 key 提取到 slice 中排序后再逐个取值：

```Go
func main() {
   keyList := make([]int, 0)
   m := map[int]int{
      3: 200,
      4: 200,
      1: 100,
      8: 800,
      5: 500,
      2: 200,
   }
   for key := range m {
      keyList = append(keyList, key)
   }
   sort.Ints(keyList)
   for _, key := range keyList {
      fmt.Println(key, m[key])
   }
}
```

## map 扩容机制

触发扩容分为两种情况：

1. **双倍扩容（翻倍增长）**：当装载因子 `count / 2^B > 6.5` 时触发，桶数组容量扩大为原来的 2 倍（`B + 1`），用于降低哈希冲突。
2. **等量扩容（整理碎片）**：装载因子未超过 6.5，但溢出桶数量过多（`B < 15` 时 `noverflow >= 2^B`，`B >= 15` 时 `noverflow >= 2^15`）时触发。常见于频繁插入后又大量删除导致桶内空洞分散、溢出桶链过长，等量扩容将键值对重新紧凑排列到等大的新桶数组中。

**渐进式迁移**：扩容时 `oldbuckets` 指向旧桶数组、`buckets` 指向新桶数组，不会一次性拷贝全部数据造成 STW 抖动，而是在后续每次写入或删除操作时顺带迁移 1 到 2 个旧桶，并推进 `nevacuate` 计数器，直到全部旧桶迁移完毕后释放 `oldbuckets`。

## map 是否并发安全

不安全。多 goroutine 并发读是安全的；只要存在并发写入或删除（读写并发、写写并发），运行时会在操作时检查 `hmap.flags` 的写标志位，一旦发现写标志已置位，直接触发 `fatal error` 终止进程（无法通过 `recover` 捕获）。

## map的key一定要是可比较的吗?

**是的**

操作map传入key时,map会先对key进行hash运算得到hash值

然后**根据hash值确定key所处的桶**

不同的key可能会产生**相同的hash值**,这就是哈希冲突

因此,它必须在桶内进行逐个遍历，用我们传入的Key和桶里已有的每一个Key进行**相等==**比较。这样才能确保我们操作的是正确的键值对。

先hash(key)初步确定范围,然后用key具体比较

# Channel

## CSP

核心思想:通过通信来共享内存， 而不是通过共享内存来通信

Go的goroutine就是CSP思想的经典实现

特点:

1. 避免共享内存：协程（Goroutine）不直接修改变量，而是通过 Channel 通信
    
2. 天然同步：Channel 的发送/接收自带同步机制，无需手动加锁
    
3. 易于组合：Channel 可以嵌套使用，构建复杂并发模式（如管道、超时控制）
    

## 底层结构

Channel的底层是一个名为`hchan`的结构体，核心包含几个关键组件：

**环形缓冲区**：有缓冲channel内部维护一个固定大小的环形队列，用`buf`指针指向缓冲区，`sendx`和`recvx`分别记录发送和接收的位置索引。

**两个等待队列** `sendq` 和 `recvq`：用来管理阻塞的 goroutine。`sendq` 存储因 channel 满而阻塞的发送者，`recvq` 存储因 channel 空而阻塞的接收者（封装为 `sudog`）。队列用双向链表实现，支持 $O(1)$ 移除中间节点，当条件满足时唤醒对应 goroutine。

**互斥锁**：`hchan`内部有个mutex，所有的发送、接收操作都需要先获取锁，用来保证并发安全。虽然看起来可能影响性能，但Go的调度器做了优化，大多数情况下锁竞争并不激烈。

```Go
type hchan struct {
        // chan 里元素数量
        qcount   uint
        // chan 底层循环数组的长度
        dataqsiz uint
        // 指向底层循环数组的指针
        // 只针对有缓冲的 channel
        buf      unsafe.Pointer
        // chan 中元素大小
        elemsize uint16
        // chan 是否被关闭的标志
        closed   uint32
        // chan 中元素类型
        elemtype *_type // element type
        // 已发送元素在循环数组中的索引
        sendx    uint   // send index
        // 已接收元素在循环数组中的索引
        recvx    uint   // receive index
        // 等待接收的 goroutine 队列
        recvq    waitq  // list of recv waiters
        // 等待发送的 goroutine 队列
        sendq    waitq  // list of send waiters
        // 保护 hchan 中所有字段
        lock mutex
}
```

![](https://wcncb0zsg1fn.feishu.cn/space/api/box/stream/download/asynccode/?code=MzBjNWIzOGU5MDRkYWY1ZWMxYjY3OGVhYWRkNmEyMzFfMWZsN3RNYVhhRnBDZTZrejlOcFhkbWJIRDNvNjdoUU5fVG9rZW46VWZPTmJJWUx0b1JQTDh4N0ZGT2NOckhjbjBiXzE3ODI4MzM5NTg6MTc4MjgzNzU1OF9WNA&add_watermark=true&scene_type=CCM)

## 发送与接收的执行路径

所有发送与接收操作都在 `hchan.lock` 互斥锁保护下按“**优先直接交接 → 其次操作环形缓冲区 → 最后入队挂起**”三条路径依次执行：

### 发送数据（`ch <- v`）
1. **已关闭检查**：向已关闭的 channel 发送数据直接触发 `panic`。
2. **直接交接（最快路径）**：若 `recvq` 中有正在等待的接收者，出队一个 `sudog`，直接把数据拷贝到接收者目标地址并唤醒该 goroutine，**跳过缓冲区减少一次内存拷贝**。
3. **写入环形缓冲区**：若没有等待接收者且是有缓冲 channel 未满（`qcount < dataqsiz`），将数据写入 `buf[sendx]`，递增 `sendx`（环绕取模）与 `qcount`。
4. **阻塞挂起**：无缓冲（`dataqsiz == 0`）或缓冲区已满时，把当前 goroutine 与待发送数据封装成 `sudog` 加入 `sendq`，调用 `gopark` 释放锁并挂起，等待后续接收者取走数据并唤醒自己。

### 接收数据（`v, ok := <-ch`）
1. **已关闭且缓冲区为空**：立即返回元素零值与 `ok = false`（若缓冲区仍有残留数据，继续正常读出并返回 `ok = true`，直到清空后才返回 `false`）。
2. **有等待发送者（`sendq` 非空）**：
   - 无缓冲 channel：直接从队头发送者的 `sudog` 拷贝数据并唤醒对方。
   - 有缓冲 channel（此时缓冲区必满）：为了严格保持先进先出（FIFO），先取出队头元素 `buf[recvx]` 返回给当前接收者，再把队头发送者的数据填入该空位，推进 `recvx` 和 `sendx` 后唤醒发送者。
3. **从缓冲区读取**：若 `sendq` 为空且 `qcount > 0`，从 `buf[recvx]` 取出数据并更新 `recvx` 与 `qcount`。
4. **阻塞挂起**：缓冲区为空时，将当前 goroutine 封装为 `sudog` 加入 `recvq`，调用 `gopark` 挂起等待发送者唤醒。

## channel 引起的内存泄漏

channel 本身不会导致泄漏，常见内存泄漏源于**阻塞在 channel 上永远无法唤醒的 goroutine**：例如接收协程等待一个无人写入也无人关闭的 channel，或发送协程阻塞在无人消费的 channel 上。只要 goroutine 处于阻塞态，运行时会持续保留其自身及引用到的全部变量，无法被 GC 回收。

## channel 关闭规则

- **运行时触发 `panic`**：重复关闭已关闭的 channel、关闭 `nil` channel、向已关闭的 channel 发送数据。
- **编译期直接报错**：关闭只读 channel（`<-chan T`），在编译阶段即被拒绝，无法通过编译。

## `select` 多路复用执行机制

`select` 用于在单个 goroutine 中同时监听多个 channel 的读写就绪事件，底层执行分为三步：

1. **乱序轮询全部非 `nil` case**：运行时先对所有 case 生成随机轮询顺序，避免靠前的 case 长期抢占导致其他 case 饥饿；命中任意一个立即就绪的 channel 即执行对应分支并结束。
2. **执行 `default` 或同时挂入多个等待队列**：若所有 case 均未就绪，存在 `default` 则立刻执行 `default`（非阻塞）；没有 `default` 时，将当前 goroutine 封装为 `sudog` **同时加入所有非 `nil` case 对应 channel 的 `sendq`/`recvq` 队列**，随后调用 `gopark` 挂起。
3. **唤醒与清理**：一旦其中任意一个 channel 就绪并唤醒当前 goroutine，运行时立刻把该 goroutine 从其余 channel 的等待队列中摘除，继续执行被选中的分支。

**利用 `nil` channel 禁用分支**：读写 `nil` channel 在 `select` 中会被直接忽略（永不就绪）。当某个输入 channel 被关闭后，将其变量置为 `nil` 可使对应 case 失效，避免持续读出零值造成 CPU 空转。

```Go
select {
case data := <-ch1:
    // 处理ch1的数据
case ch2 <- value:
    // 向ch2发送数据  
case <-timeout:
    // 超时处理
default:
    // 所有channel都不可用时执行
}
```
# 代码题
## 控制协程超时退出
### `context.WithTimeout`
```go
package main

import (
	"context"
	"fmt"
	"time"
)

func main() {
	ctx, cancel := context.WithTimeout(context.Background(), 2*time.Second)
	defer cancel()

	done := make(chan struct{})
	go func() {
		defer close(done)
		timer := time.NewTimer(3 * time.Second)
		defer timer.Stop()

		fmt.Println("正在执行任务")
		select {
		case <-ctx.Done():
			fmt.Println("子协程收到取消信号，退出")
			return
		case <-timer.C:
			fmt.Println("子协程任务执行完毕")
		}
	}()

	select {
	case <-done:
		fmt.Println("任务完成")
	case <-ctx.Done():
		fmt.Println("任务超时取消")
		<-done // 等待子协程完成清理并退出
	}
}
```
### `time.After`
```go
package main

import (
	"fmt"
	"time"
)

func main() {
	done := make(chan struct{})
	go func() {
		defer close(done)
		timeout := time.After(2 * time.Second)
		ticker := time.NewTicker(500 * time.Millisecond)
		defer ticker.Stop()

		for {
			select {
			case <-timeout:
				return
			case <-ticker.C:
				fmt.Println("working")
			}
		}
	}()
	<-done
	fmt.Println("done")
}
```
## 实现子任务出错退出和全部完成时通知
### `done` channel 版本
```go
package main

import (
	"errors"
	"fmt"
	"sync"
)

func work(i int, done <-chan struct{}) error {
	select {
	case <-done:
		return nil
	default:
	}

	if i == 6 {
		return errors.New("失败了")
	}
	fmt.Println("执行子任务:", i)
	return nil
}

func main() {
	done := make(chan struct{})
	var wg sync.WaitGroup
	var once sync.Once

	for i := 0; i < 10; i++ {
		wg.Add(1)
		go func(i int) {
			defer wg.Done()
			if err := work(i, done); err != nil {
				once.Do(func() {
					close(done)
				})
			}
		}(i)
	}

	wg.Wait()
	select {
	case <-done:
		fmt.Println("有失败的 goroutine")
	default:
		fmt.Println("所有 goroutine 都执行完毕")
	}
}
```
### `context.WithCancel` 版本
- 有 error 则直接调用 `cancel()`（`cancel` 本身并发安全且幂等，无需套 `sync.Once`）
- 入口处 `defer cancel()` 确保全部成功时也能释放 context 资源
- 无论成功或失败都 `defer wg.Done()`
- `wg.Wait()` 返回后检查 `ctx.Err()` 判断是否存在失败任务

```go
package main

import (
	"context"
	"errors"
	"fmt"
	"sync"
)

func work(ctx context.Context, i int) error {
	select {
	case <-ctx.Done():
		return nil
	default:
	}

	if i == 6 {
		return errors.New("失败了")
	}
	fmt.Println("执行子任务:", i)
	return nil
}

func main() {
	var wg sync.WaitGroup
	ctx, cancel := context.WithCancel(context.Background())
	defer cancel()

	for i := 0; i < 10; i++ {
		wg.Add(1)
		go func(i int) {
			defer wg.Done()
			if err := work(ctx, i); err != nil {
				cancel()
			}
		}(i)
	}

	wg.Wait()
	if ctx.Err() != nil {
		fmt.Println("有失败的 goroutine")
	} else {
		fmt.Println("所有 goroutine 都执行完毕")
	}
}
```