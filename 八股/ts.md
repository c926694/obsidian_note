# 事件循环（Event Loop）

JavaScript 在单个主线程上执行代码，既要运行脚本又要驱动浏览器页面渲染。事件循环负责在“同步执行 → 高优先级异步收尾 → 页面渲染 → 下一批异步回调”之间建立确定顺序，保证异步操作不会阻塞主线程。

## 为什么需要区分宏任务与微任务

- **微任务（Microtask）**：用于承载当前代码逻辑需要立即闭环的异步后续动作（如 `Promise.then/catch/finally`、`queueMicrotask`、`MutationObserver`、`async/await` 后续代码、Node 中的 `process.nextTick`）。必须在当前同步代码结束之后、浏览器渲染与下一个宏任务开始之前**一次性全部清空**，确保状态一致性。
- **宏任务（Macrotask）**：用于承载独立的调度单元（如 `<script>` 整体脚本、`setTimeout`、`setInterval`、`setImmediate`、I/O 回调、`MessageChannel`）。每轮事件循环只取出一个宏任务执行，把渲染机会穿插在宏任务之间，避免队列中大量任务连续执行导致界面卡顿。
- **UI 渲染**：属于事件循环在清空微任务队列之后触发的独立渲染阶段，不属于宏任务队列。如果在微任务中不断递归产生新微任务，事件循环会一直停留在清空微任务阶段，导致渲染被无限期推迟。

## 单轮执行流程

```mermaid
flowchart LR
    A["取出 1 个宏任务执行"] --> B["执行同步代码直至 Call Stack 为空"]
    B --> C["循环清空全部微任务（含期间新产生的微任务）"]
    C --> D["浏览器检查并执行 UI 渲染"]
    D --> A
```

1. 从宏任务队列取出一个任务执行（首次执行的是 `<script>` 整体脚本）。
2. 执行过程中遇到的同步代码立即在 Call Stack 中运行，产生的微任务依次进入微任务队列，产生的宏任务进入宏任务队列。
3. 当前宏任务同步代码执行完毕、Call Stack 清空后，立即执行微任务队列中的全部任务（Node 环境中 `process.nextTick` 优先于 `Promise.then`）。
4. 微任务队列清空后，浏览器在达到刷新时机时执行样式计算、布局与绘制。
5. 进入下一轮循环，取出下一个宏任务。

## 关键执行规则

- 每个宏任务结束后都会彻底清空微任务队列，微任务在执行顺序上优先于后续宏任务。
- `async` 函数中，`await` 之前的代码按同步逻辑立即执行；`await` 会暂停当前函数，把 `await` 之后的剩余代码注册为一个微任务，即使 `await` 右侧是普通值（如 `await 1`）同样会包装为已兑现的 `Promise` 并进入微任务队列。

## 示例

```js
console.log('1'); // 同步

setTimeout(() => console.log('2'), 0); // 宏任务

Promise.resolve().then(() => console.log('3')); // 微任务

console.log('4'); // 同步
// 输出顺序：1 4 3 2
```

执行顺序推导：先同步打印 `1`、`4`；Call Stack 清空后立即清空微任务队列打印 `3`；最后在下一轮事件循环取出 `setTimeout` 宏任务打印 `2`。

### `async/await` 示例

```js
async function foo() {
  console.log('A'); // 同步执行
  await Promise.resolve();
  console.log('B'); // await 之后，注册为微任务
}

console.log('1');

setTimeout(() => console.log('2'), 0); // 宏任务

foo();

Promise.resolve().then(() => console.log('3')); // 微任务

console.log('4');

// 输出顺序：1 A 4 B 3 2
```

执行顺序推导：
1. 同步打印 `1`，注册 `setTimeout` 宏任务。
2. 调用 `foo()`，同步打印 `A`，遇到 `await Promise.resolve()` 时直接复用该已兑现 Promise，将后续的 `console.log('B')` 放入微任务队列并立即交回控制权。
3. 执行 `Promise.resolve().then(...)`，将 `console.log('3')` 放入微任务队列（排在 `B` 之后）。
4. 同步打印 `4`，当前宏任务结束。
5. 按先进先出清空微任务队列，依次打印 `B`、`3`。
6. 进入下一轮事件循环，执行 `setTimeout` 宏任务打印 `2`。
