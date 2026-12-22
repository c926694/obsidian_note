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

## 切片截取

**从一个切片截取出另一个切片，修改新切片的值会影响原来的切片内容吗?**

在截取完之后，如果新切片没有触发扩容，则修改切片元素会影响原切片，如果触发了扩容则不会。

## slice作为函数参数传递

go里面一切都是值类型

**当slice作为函数参数****值传递,函数形参是slice结构体,是值类型，**是对传入切片的值拷贝**

但是**结构体字段的数组是指针类型**,因此两者**共用同一个底层数组**,形参修改底层数组也会影响

传入的切片

**如果传入的是slice指针**,那么形参是指针,能够影响原切片字段

# Map

## 底层结构

map的就是一个hmap的结构。Go Map的底层实现是一个哈希表。它在运行时表现为一个**指向****`hmap`****结构体的指针**，`hmap`中记录了**桶数组指针****`buckets`**、**溢出桶指针**以及**元素个数等字段**。每个桶是一个**`bmap`****结构体**，**能存储8个键值对和8个****`tophash`**，并有指向下一个溢出桶的指针`overflow`。为了内存紧凑，`bmap`中采用的是先存8个键再存8个值的存储方式。

**桶数组指针指向[]bmap,每个bmap存储8个kv**

**当bmap满了后，会生成溢出桶连在当前桶的后面**

```Go
// A header for a Go map.
type hmap struct {
   count     int // map中元素个数
   flags     uint8 // 状态标志位，标记map的一些状态
   B         uint8  // 桶数以2为底的对数，即B=log_2(len(buckets))，比如B=3，那么桶数为2^3=8
   noverflow uint16 //溢出桶数量近似值
   hash0     uint32 // 哈希种子

   buckets    unsafe.Pointer // 指向buckets数组的指针
   oldbuckets unsafe.Pointer // 是一个指向buckets数组的指针，在扩容时，oldbuckets 指向老的buckets数组(大小为新buckets数组的一半)，非扩容时，oldbuckets 为空
   nevacuate  uintptr        // 表示扩容进度的一个计数器，小于该值的桶已经完成迁移

   extra *mapextra // 指向mapextra 结构的指针，mapextra 存储map中的溢出桶
}
```

## map遍历顺序

Go语言里Map的遍历是**完全随机的**，并没有固定的顺序。map每次遍历,都会**从一个随机值序号的桶开始**

## map实现顺序读取

将map的key收集到slice中，并对slice排序，然后遍历slice并对key取value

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

## 发送数据

向channel发送数据的整个过程都会在**mutex**保护下进行，保证并发安全。会经历几个关键步骤：

1. 首先是**检查是否有等待的接收者**。如果`recvq`队列不为空，说明有goroutine在等待接收数据，这时会直接把**数据传递给等待的接收者**，**跳过缓冲区**，这是最高效的路径。**同时会唤醒对应的goroutine继续执行**。
    
2. 如果**没有等待接收者**，对于有缓冲 channel 就**尝试写入缓冲区**。检查 `qcount < dataqsiz`，有空位则将数据复制到 `buf[sendx]`，然后更新 `sendx` 与 `qcount`（无缓冲 channel 的 `dataqsiz` 为 0，直接进入下一步阻塞）。
    
3. 当**无缓冲区或缓冲区已满时需要阻塞等待**。创建一个 `sudog` 结构体**包装当前 goroutine 和要发送的数据**，加入到 `sendq` 等待队列中，然后调用 `gopark` 让当前 goroutine 进入阻塞状态，让出执行权给其他 goroutine。
    

被唤醒后继续执行。当有接收者从 channel 读取数据后，会从 `sendq` 中唤醒一个等待的发送者，被唤醒的 goroutine 会完成数据发送并继续执行。

向已关闭的 channel 发送数据会直接触发 `panic`。

## 读取数据

从channel读取数据也有几个关键步骤：

1. 首先**检查是否有等待的发送者**。如果`sendq`队列不为空，说明有goroutine在等待发送数据。对于无缓冲channel，会直接从发送者那里接收数据；对于有缓冲channel，会先从缓冲区取数据，然后把等待发送者的数据放入缓冲区，这样保持FIFO顺序。
    
2. 如果**没有等待发送者**，**尝试从缓冲区读取**。检查`qcount > 0`，如果缓冲区有数据，就从`buf[recvx]`位置取出数据，然后更新`recvx`索引和`qcount`计数。这是缓冲区有数据时的正常路径。
    

**缓冲区为空时需要阻塞等待**。创建`sudog`结构体包装当前goroutine，加入到`recvq`等待队列，调用`gopark`进入阻塞状态。当有发送者写入数据时会被唤醒继续执行。

从已关闭channel读取有特殊处理。如果channel已关闭且缓冲区为空，会返回零值和false标志；如果缓冲区还有数据，可以正常读取直到清空。这就是为什么`v, ok := <-ch`中的ok能判断channel状态的原因。

## 读已关闭的ch

从一个有缓冲的 channel 里读数据，当 channel 被关闭，依然能读出有效值。只有当返回的 ok 为 false 时，读出的数据才是无效的。

## channel内存泄漏

Channel引起内存泄漏最常见的是**引起goroutine泄漏**从而导致的**间接内存泄漏**，当goroutine阻塞在channel操作上永远无法退出时，**goroutine本身和它引用的所有变量都无法被GC回收**。比如一个goroutine在等待接收数据，但发送者已经退出了，这个接收者就会永远阻塞下去。或者select语句使用不当，在没有default分支的select中，如果所有case都无法执行，goroutine会永远阻塞。出现内存泄漏

## channel 关闭

- **运行时触发 `panic`**：重复关闭已关闭的 channel、关闭 `nil` channel、向已关闭的 channel 发送数据。
- **编译期直接报错**：关闭只读 channel（`<-chan T`），在编译阶段即被拒绝，无法通过编译。

## Select

select是Go语言专门为**channel操作**设计的**多路复用控制结构**，类似于网络编程中的select系统调用。

核心作用是**同时监听多个channel操作**。当有多个channel都可能有数据收发时，select能够**选择其中一个可执行的case**进行操作，而**不是按顺序逐个尝试**。比如**同时监听数据输入、超时信号、取消信号**等。

## select执行机制

**Case 的执行时机指的是channel不阻塞(有ch读或写),如果case的channel都阻塞，那么select也就阻塞，直到有case匹配上,然后select执行完毕**

select的执行机制是**随机选择**。Go会从**多个case之间随机选择**一个进行匹配，这避免了饥饿问题。如果没有case能执行就会执行default，如果没有default，**当前goroutine会阻塞等待,直到有case匹配**

**case data := <-ch(nil) ,读nil ch会使case失效,select不会去匹配**

让case失效进而实现select阻塞可以减少cpu空转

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