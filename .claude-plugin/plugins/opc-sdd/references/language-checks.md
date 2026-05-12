# JS / TS 通用代码检查（opc-sdd 版）

> 本文件是 `/cr` Phase 4 逐文件审查时读取的语言级检查项，覆盖 JS / TS
> 通用质量规则。框架相关规则见 `frontend-check.md`。

## 目录

- [类型安全](#类型安全)
- [null / undefined 处理](#null--undefined-处理)
- [异步 / Promise](#异步--promise)
- [不可变性](#不可变性)

---

## 类型安全

### 准则

1. **禁止 `any`**：显式标注 `any` 会绕过类型系统。外部数据源（JSON / 第三方库无类型）应用 `unknown` 起步，在消费点通过类型守卫或 zod / valibot 等 runtime 校验收窄。
2. **`unknown` 必须收窄后使用**：`unknown` 值不能直接访问属性或当参数传递，必须通过 `typeof` / `instanceof` / 自定义 type guard 收窄成具体类型。
3. **泛型必须带边界**：不受约束的泛型等同于 `any`。写泛型时优先用 `extends` 限制接受类型（`<T extends object>`、`<K extends keyof T>` 等）。
4. **避免 `as` 硬断言**：`as` 绕过类型检查，特别是 `as any` / `as unknown as X` 的双重断言是强代码异味。优先用 type guard 或 discriminated union。
5. **枚举优先字符串联合类型**：TS `enum` 有运行时开销 + 不支持 tree-shaking；`type Status = 'active' | 'done'` 性能更好、类型信息更精确。
6. **函数返回类型显式标注**：导出函数必须标注返回类型，避免类型推断被实现细节"反向绑架"。

### 示例

```typescript
// 问题代码 - any 绕过类型系统 + as 硬断言
function parseResponse(data: any): User {
  return data.user as User
}

// 正确写法 - unknown 起步，type guard 收窄
function isUser(v: unknown): v is User {
  return (
    typeof v === 'object' &&
    v !== null &&
    'id' in v &&
    typeof (v as { id: unknown }).id === 'string' &&
    'name' in v &&
    typeof (v as { name: unknown }).name === 'string'
  )
}

function parseResponse(data: unknown): User {
  if (typeof data !== 'object' || data === null || !('user' in data)) {
    throw new Error('invalid response shape')
  }
  const user = (data as { user: unknown }).user
  if (!isUser(user)) {
    throw new Error('invalid user shape')
  }
  return user
}

// 更好的做法 - 用 zod / valibot 做 runtime schema 校验
// const UserSchema = z.object({ id: z.string(), name: z.string() })
// const user = UserSchema.parse(data.user)  // 失败自动抛错
```

---

## null / undefined 处理

### 准则

1. **`??` 和 `||` 语义不同**：`||` 对所有 falsy 值（`0` / `''` / `false` / `NaN`）生效，`??` 只对 `null` / `undefined` 生效。数值和字符串默认值必须用 `??`，避免 `0` / `''` 被错误替换。
2. **可选链 `?.` 仅用于"可能不存在"场景**：如果值按业务契约必须存在，`?.` 会静默吞掉 bug。对必有字段应显式断言或抛错，让类型错误早期暴露。
3. **禁止非空断言 `!`**：`foo!.bar` 绕过类型检查，如果 `foo` 运行时确实为 null 就崩溃。用 type guard 或抛错代替。
4. **`undefined` 和 `null` 含义不同，不要混用**：项目内应统一选一种表示"无值"（通常选 `undefined`，让 `JSON.stringify` / 函数默认参数工作），避免同一字段既可能是 `undefined` 又可能是 `null`。
5. **空值早返回**：函数开头用 guard clause 处理空值，主体逻辑就能假设值非空。
6. **数组 `.find()` 返回 `T | undefined`**：消费侧必须显式处理 `undefined` 分支。

### 示例

```typescript
// 问题代码 - || 误伤合法的 0 / ''
function renderBadge(count: number | undefined) {
  const displayCount = count || 10  // count=0 时变成 10！
  return <span>{displayCount}</span>
}

// 正确写法 - ?? 只替换 null/undefined
function renderBadge(count: number | undefined) {
  const displayCount = count ?? 10  // count=0 时保留 0
  return <span>{displayCount}</span>
}

// 问题代码 - 非空断言掩盖 bug
function getFirstId(items: Item[]): string {
  return items.find(i => i.active)!.id
  // 如果没有 active 项，运行时崩溃
}

// 正确写法 - 显式处理 undefined
function getFirstId(items: Item[]): string | null {
  const active = items.find(i => i.active)
  if (!active) return null
  return active.id
}

// 或抛错让调用方处理
function getFirstIdOrThrow(items: Item[]): string {
  const active = items.find(i => i.active)
  if (!active) {
    throw new Error('no active item')
  }
  return active.id
}
```

---

## 异步 / Promise

### 准则

1. **Promise 必须有错误处理**：每个 `Promise` 链必须有 `.catch()`，或包在 `try/catch` 的 `async` 函数里。未处理的 rejection 在 Node.js 新版本会导致进程崩溃，浏览器里会被吞掉。
2. **`async` 函数返回值必须被消费或 await**：`async function foo() {}` 然后 `foo()`（丢弃返回值）等于未处理的 Promise。ESLint 的 `@typescript-eslint/no-floating-promises` 会检测。
3. **顺序 vs 并发**：循环里 `await` 会串行执行。无依赖的并发任务应用 `Promise.all` / `Promise.allSettled`。`Promise.all` 任一 reject 会整体 reject；需要"全部跑完"用 `allSettled`。
4. **控制并发数**：`Promise.all(urls.map(fetch))` 在 `urls.length > 100` 时会打爆服务端。用 `p-limit` / 手写信号量控制并发。
5. **async / await 不要混用 `.then()`**：一个函数内选定风格，不要半 await 半 then 造成控制流混乱。
6. **避免在同步上下文返回 Promise 又不 await**：React 事件回调、setTimeout 回调等签名是同步的，内部 `await` 会导致错误无法冒泡。要 await 必须用 IIFE 包裹并单独 catch。
7. **超时控制**：长任务必须有超时（`AbortSignal.timeout(ms)` 或 `Promise.race`），避免无限等待。

### 示例

```typescript
// 问题代码 - 循环内串行 await
async function fetchAll(ids: string[]) {
  const results = []
  for (const id of ids) {
    results.push(await fetchItem(id))  // 每个都要等前一个完成
  }
  return results
}

// 正确写法 - 并发 + 处理部分失败
async function fetchAll(ids: string[]) {
  const settled = await Promise.allSettled(ids.map(id => fetchItem(id)))
  const successes: Item[] = []
  const failures: { id: string; reason: unknown }[] = []
  settled.forEach((r, i) => {
    if (r.status === 'fulfilled') {
      successes.push(r.value)
    } else {
      failures.push({ id: ids[i], reason: r.reason })
    }
  })
  if (failures.length > 0) {
    logger.warn('partial fetch failure', failures)
  }
  return successes
}

// 问题代码 - 事件回调里 await，错误无法冒泡
button.addEventListener('click', async () => {
  await saveData()  // saveData reject 时 unhandledrejection
})

// 正确写法 - 显式 catch
button.addEventListener('click', () => {
  saveData().catch(err => {
    showErrorToast(err.message)
    logger.error('save failed', err)
  })
})

// 问题代码 - 大量并发打爆服务端
async function fetchAll(urls: string[]) {
  return Promise.all(urls.map(u => fetch(u)))  // urls=10000 时灾难
}

// 正确写法 - 限制并发
import pLimit from 'p-limit'
async function fetchAll(urls: string[]) {
  const limit = pLimit(8)
  return Promise.all(urls.map(u => limit(() => fetch(u))))
}
```

---

## 不可变性

### 准则

1. **不修改入参**：函数不应修改传入的对象 / 数组。需要返回修改后的结果时，返回新值（`{...obj, a: 1}` / `[...arr, item]`）。修改入参会造成调用方难以追踪的副作用。
2. **React state / Redux state 必须不可变更新**：直接 `state.foo = 1` 然后 `setState(state)` 不会触发重渲染（引用未变）。必须 `setState({...state, foo: 1})` 或用 Immer（`useImmer` / `createSlice`）。
3. **`const` 不等于不可变**：`const obj = {}; obj.a = 1` 合法。真正不可变用 `Object.freeze()`（浅冻结）或 `as const` + 不暴露修改 API。
4. **`Object.freeze` 适用场景**：静态配置常量 / 避免全局污染 / 单元测试 fixture。不适合深层嵌套对象（`freeze` 是浅的，深冻结需递归或用 `ts-toolbelt` 的 `DeepReadonly`）。
5. **数组方法的可变 vs 不可变**：`.sort()` / `.reverse()` / `.splice()` / `.push()` / `.shift()` 修改原数组；`.map()` / `.filter()` / `.slice()` / `.concat()` / `.toSorted()` 返回新数组。在不可变场景下避免前者。
6. **`readonly` 修饰符**：TS 中 `readonly T[]` / `ReadonlyArray<T>` / `Readonly<T>` 在类型层面阻止修改，比 `Object.freeze` 成本低（零运行时开销）。

### 示例

```typescript
// 问题代码 - 修改入参
function sortById(items: Item[]): Item[] {
  items.sort((a, b) => a.id - b.id)  // 修改了调用方的数组！
  return items
}

// 正确写法 - 返回新数组
function sortById(items: ReadonlyArray<Item>): Item[] {
  return [...items].sort((a, b) => a.id - b.id)
}

// 或用 ES2023 的 toSorted
function sortById(items: ReadonlyArray<Item>): Item[] {
  return items.toSorted((a, b) => a.id - b.id)
}

// 问题代码 - React state 直接修改
const [user, setUser] = useState({ name: 'Alice', age: 30 })
const incrementAge = () => {
  user.age += 1    // 引用未变，不会重渲染
  setUser(user)
}

// 正确写法 - 创建新对象
const incrementAge = () => {
  setUser(prev => ({ ...prev, age: prev.age + 1 }))
}

// 问题代码 - Object.freeze 浅冻结陷阱
const config = Object.freeze({
  server: { url: 'https://api.example.com' },
})
config.server.url = 'https://evil.com'  // 合法！只冻结了顶层
// config.server 本身未冻结

// 正确写法 - TS readonly + as const
const config = {
  server: { url: 'https://api.example.com' },
} as const
// config.server.url = 'xxx'  // TS 编译报错：Cannot assign to 'url' because it is a read-only property
```
