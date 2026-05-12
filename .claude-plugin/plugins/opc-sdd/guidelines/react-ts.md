# React / TypeScript 通用编码指南

本指南是 `/sdd:exec` Phase 0.5 加载的默认前端编码规范，适用于大多数 React + TypeScript 项目。

**优先级**：用户项目 `docs/tech-rule/` 的条目 > 本文件。本文件只列社区通用准则。

## 一、组件设计

### 1.1 单一职责
- 一个组件只做一件事：要么负责展示、要么负责取数据，不要一个组件既 fetch 又 render 又分发状态
- 组件接受的 props > 7 个是设计信号，拆分或合并
- 组件内部 `useState` + `useEffect` 合计 > 5 个是设计信号，抽 hook

### 1.2 状态归属
- 状态放在**恰好包含所有使用者的最近公共父节点**，不要放全局
- 全局状态（Context / Redux / Zustand）只用于：跨路由共享、真正跨组件树的数据（用户身份 / 主题 / 购物车等）
- 组件内部临时 UI 状态（展开/收起、输入中的表单）不得提升到全局

### 1.3 Props vs State
- 来自父组件的数据永远通过 props；不要 `useState(props.value)` 再 `useEffect` 同步
- 需要"衍生值"时直接在渲染时计算，不 `useMemo` 也没关系（除非计算成本高于 render 成本）

## 二、Hooks

### 2.1 依赖诚实
- `useEffect` / `useCallback` / `useMemo` 的依赖数组必须诚实列出所有用到的外部变量
- 关闭 `react-hooks/exhaustive-deps` 是反模式；若明知需要"忽略依赖"，用 ref 绕开而不是关 lint

### 2.2 不用 Hook 伪装"生命周期"
- `useEffect(() => {...}, [])` 不是 `componentDidMount`；React 18 严格模式会跑两次
- 需要"只跑一次"的副作用（如 event listener 注册）必须写 cleanup 函数

### 2.3 stale closure
- `setInterval` / `setTimeout` / 订阅回调里读取的 state 是注册时刻的快照
- 处理方式：用 ref 存最新值，或在依赖变化时重建订阅

## 三、类型安全

### 3.1 禁用 any
- 源码中不允许出现显式 `any`
- 收到 unknown 数据（`JSON.parse` / API 响应）用 `unknown` + 类型守卫收窄
- 第三方库类型不完整时，写 `.d.ts` 声明，不要 `as any` 绕过

### 3.2 导出公共类型
- 组件的 `Props` 类型必须导出（供调用方类型级组合）
- hook 的返回值类型必须导出

### 3.3 类型断言最小化
- `as Foo` 是"相信我"式逃生舱，每次使用都必须注释为什么断言是安全的
- 禁用双重断言 `as unknown as Foo`，它意味着类型系统已经告诉你有问题

## 四、性能

### 4.1 memo 不是默认
- `React.memo` / `useMemo` / `useCallback` 都有比较成本，默认不加
- 加的前提：(a) profiler 证明有重渲染瓶颈，(b) 依赖数组稳定可比

### 4.2 列表 key
- 列表 `key` 必须是数据本身的稳定 ID，不允许用 `index`（除非列表永不重排/插入）
- key 冲突会导致状态错位，是最难查的 bug 之一

### 4.3 不必要的 Context 订阅
- Context 值变化会重渲染所有消费者
- 频繁变化的值（鼠标位置、滚动偏移）不应放 Context

## 五、副作用与数据流

### 5.1 副作用隔离
- 网络请求、订阅、DOM 操作只在 `useEffect` / 事件处理器里发生
- render 函数必须是纯函数（同样的 props + state 输出同样的 JSX）

### 5.2 cleanup 必写
- `useEffect` 里注册的 listener / interval / subscription 必须在 cleanup 函数里注销
- `fetch` 请求要么用 AbortController，要么用组件卸载 flag 丢弃结果

### 5.3 错误边界
- 每个路由级组件外包一层 ErrorBoundary
- API 请求错误必须 UI 层有降级（空态 / 重试按钮），不允许静默

## 六、常见陷阱

### 6.1 setState 串联
- `setCount(count + 1); setCount(count + 1)` 只会 +1，不是 +2
- 连续更新依赖前一次结果时必须用函数式：`setCount(c => c + 1)`

### 6.2 Effect 依赖漏写
- lint 报依赖缺失时，默认应该补全依赖，而不是关规则
- 确实需要"只读初始值"时，用 ref 或把逻辑移到事件处理器

### 6.3 Props 结构不稳定
- 每次 render 都新建的对象/数组/函数作为 props 传给 memo 子组件，等于关闭了 memo
- 稳定化：提升到外层、用 `useMemo` / `useCallback` 缓存

### 6.4 Context 并非万能
- 跨组件树深层传递数据用 Context 合理
- 但 Context 不是"全局 store"；真正的应用状态用 Redux/Zustand 等

## 七、验收清单

迭代完成前自检：

- [ ] 组件 props / hook 返回类型已导出
- [ ] 所有 `useEffect` 的依赖数组通过 `exhaustive-deps` 检查
- [ ] 列表 `key` 是稳定 ID
- [ ] 所有 cleanup 函数已写
- [ ] 无显式 `any`（`grep -rn ': any' src/`）
- [ ] 无 `as any`（必要断言带注释）
