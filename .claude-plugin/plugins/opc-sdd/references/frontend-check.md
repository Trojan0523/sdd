# 前端代码审查规范

> 本文件是 `/cr` 运行时读取的前端规范清单，覆盖 React / Next.js / 可访问性 / 国际化等通用规范。
>
> 用户项目自己的 `docs/tech-rule/` 可在此之上叠加——`/cr` Phase 5 会同时读两者。

## 目录

- [9 项必查项](#9-项必查项)
- [React/Next.js 规范](#reactnextjs-规范)
- [可访问性（a11y）](#可访问性a11y)
- [国际化（i18n）](#国际化i18n)
- [错误边界](#错误边界)
- [易误判知识点](#易误判知识点)
- [常见问题模式](#常见问题模式)

---

## 9 项必查项

### 1. 网络请求处理

**检查目标**：所有网络请求必须处理四种状态。

| 状态 | 要求 | 说明 |
|------|------|------|
| Loading | 必须有加载态 | 请求发起到响应期间的 UI 反馈 |
| Error | 必须有错误处理 | 网络异常、服务端错误的用户提示 |
| Empty | 必须有空态处理 | 数据为空时的占位展示 |
| Timeout | 建议有超时处理 | 长时间未响应的兜底逻辑 |

**检查方法**：查看每个 API 调用点，确认是否同时覆盖了 loading/error/empty 三个必要状态。

### 2. 订阅 / 监听清理

**检查目标**：所有异步资源（订阅、监听器、Timer）必须在组件卸载或依赖变化时正确清理。

| 检查项 | 说明 |
|--------|------|
| `addEventListener` 配对 `removeEventListener` | DOM / window 事件监听必须清理 |
| RxJS `subscribe()` 配对 `unsubscribe()` | 或使用 `takeUntil` / `take(1)` |
| `setTimeout` / `setInterval` 配对 `clearTimeout` / `clearInterval` | Timer 必须清理 |
| 注册必须配对取消 | 通知监听、Timer、订阅、递归调用等——有注册就必须有取消注册 |

### 3. 文档质量

**检查目标**：公共 API、复杂逻辑、业务规则必须有文档说明。

| 检查项 | 说明 |
|--------|------|
| 导出函数 / 组件 | 必须有 JSDoc 或注释说明用途和参数 |
| 复杂业务逻辑 | 关键算法或业务规则需注释解释 "为什么" |
| TODO / FIXME | 必须标注负责人和计划修复时间 |

### 4. 代码卫生

**检查目标**：代码整洁、无冗余。

| 检查项 | 说明 |
|--------|------|
| 未使用的 import | 清理无用导入 |
| 未使用的变量 / 函数 | 清理死代码 |
| `console.log` / `debugger` | 禁止提交调试语句 |
| 注释掉的代码 | 删除，用 git 管理历史 |
| 废弃代码 | 不再使用的函数 / 组件必须删除 |
| 单文件行数 | 单文件不超过 400 行，超出应拆分 |
| 禁止强解包 | 可选值禁止使用 `!` 非空断言，应用 `?.` 或类型守卫 |
| 拼写错误 | 变量名、注释中的拼写错误 |

### 5. 性能优化

**检查目标**：避免不必要的渲染和计算。

| 检查项 | 说明 |
|--------|------|
| `useMemo` | 昂贵计算应缓存结果 |
| `useCallback` | 传递给子组件的回调函数应稳定引用 |
| `React.memo` | 频繁渲染的纯展示组件应使用 memo |
| 虚拟列表 | 大数据量列表应使用虚拟滚动 |
| 图片优化 | 使用 lazy loading、合适的尺寸和格式 |
| 大数据 / 复杂计算 | 高内存占用或高 CPU 操作需评估，考虑 Web Worker 或分片 |

### 6. 安全与风格

**检查目标**：前端安全防护与代码风格一致性。

| 检查项 | 说明 |
|--------|------|
| XSS 防护 | 避免 `dangerouslySetInnerHTML`，用户输入必须转义 |
| 敏感信息 | 禁止在前端代码中硬编码 API Key、密钥等 |
| HTTPS | 所有外部请求必须使用 HTTPS |
| 代码风格 | 遵循项目 ESLint / Prettier 配置 |
| 命名规范 | 组件 PascalCase，函数 camelCase，常量 UPPER_SNAKE_CASE |

> 安全详细规则见 `security-checks.md`。

### 7. 组件设计

**检查目标**：组件职责单一、可复用。

| 检查项 | 说明 |
|--------|------|
| 单一职责 | 每个组件只做一件事 |
| Props 接口清晰 | 明确的 Props 类型定义，避免过多 props |
| 状态归属合理 | 共享状态提升到合适层级，只被一处使用的 state 不要提升 |
| 组件粒度 | 单文件超过 400 行必须拆分 |
| 可测试性 | 逻辑与 UI 分离，便于单元测试 |

### 8. 异步安全

**检查目标**：Promise 和异步操作的健壮性。

| 检查项 | 说明 |
|--------|------|
| Promise catch | 所有 Promise 链必须有 `.catch()` 或 try/catch |
| `async/await` 错误处理 | `async` 函数中必须有 try/catch |
| 竞态条件 | 快速连续请求的处理（`AbortController` / 忽略过期响应） |
| 组件卸载后更新 | 避免在已卸载组件上调用 `setState` |

### 9. TypeScript 类型安全

**检查目标**：充分利用 TypeScript 类型系统。

| 检查项 | 说明 |
|--------|------|
| 禁止 `any` | 使用具体类型替代 `any`，必要时用 `unknown` |
| 类型断言 | 减少 `as` 断言，优先使用类型守卫 |
| 可选属性 | 正确处理 `undefined` 情况 |
| 泛型约束 | 泛型应有合理的 `extends` 约束 |
| 枚举 vs 联合类型 | 优先使用字符串联合类型而非 enum |

---

## React/Next.js 规范

### 稳定的 Key

```tsx
// 问题代码 - 使用数组 index 作为 key
{items.map((item, index) => (
  <ListItem key={index} data={item} />
))}

// 正确写法 - 使用唯一且稳定的标识符
{items.map((item) => (
  <ListItem key={item.id} data={item} />
))}
```

**何时可以用 index**：列表是静态的、不会重排序、不会插入 / 删除项。

### useEffect 副作用管理

```tsx
// 问题代码 - 缺少依赖项
useEffect(() => {
  fetchData(userId)
}, [])  // userId 变化时不会重新请求

// 正确写法
useEffect(() => {
  fetchData(userId)
}, [userId])

// 问题代码 - 缺少清理函数
useEffect(() => {
  const timer = setInterval(poll, 5000)
  // 没有清理！组件卸载后 timer 继续运行
}, [])

// 正确写法
useEffect(() => {
  const timer = setInterval(poll, 5000)
  return () => clearInterval(timer)
}, [])
```

### 合理的 Memoization

```tsx
// 问题代码 - 每次渲染都创建新的对象/函数
function ParentComponent({ data }) {
  const config = { theme: 'dark', lang: 'zh' }  // 每次渲染新对象
  const handleClick = () => { ... }              // 每次渲染新函数
  return <ChildComponent config={config} onClick={handleClick} />
}

// 正确写法
function ParentComponent({ data }) {
  const config = useMemo(() => ({ theme: 'dark', lang: 'zh' }), [])
  const handleClick = useCallback(() => { ... }, [])
  return <ChildComponent config={config} onClick={handleClick} />
}
```

**注意**：不是所有地方都需要 memo，只在以下场景使用：

- 传递给 `React.memo` 包裹的子组件
- 作为其他 Hook 的依赖项
- 计算开销较大的值

### 条件渲染陷阱

```tsx
// 问题代码 - 0 会被渲染为文本
{count && <Badge count={count} />}
// 当 count 为 0 时，页面显示 "0"

// 正确写法
{count > 0 && <Badge count={count} />}
// 或
{count ? <Badge count={count} /> : null}
```

### Next.js 特定规范

| 检查项 | 说明 |
|--------|------|
| `'use client'` / `'use server'` 边界 | Server Component 中禁止使用 hooks / 浏览器 API |
| `Image` 组件替代 `<img>` | Next.js 项目必须使用 `next/image` 做图片优化 |
| `Link` 组件替代 `<a>` | 站内跳转必须使用 `next/link` |
| 环境变量命名 | 客户端可见变量必须以 `NEXT_PUBLIC_` 前缀 |
| `fetch` cache 行为 | 明确指定 `cache` / `next.revalidate`，不依赖默认行为 |

---

## 可访问性（a11y）

**检查目标**：交互元素对键盘、屏幕阅读器、触摸辅助工具可用。

| 检查项 | 说明 |
|--------|------|
| 语义化 HTML | 使用 `<button>` / `<nav>` / `<main>` 而非 `<div onClick>` |
| `alt` 属性 | `<img>` 必须有 `alt`；装饰性图片可用 `alt=""` |
| 表单 label | `<input>` 必须关联 `<label>` 或 `aria-label` |
| 可聚焦性 | 自定义交互组件必须支持 `tabIndex` 和键盘操作（Enter / Space） |
| 颜色对比度 | 正文文字对比度 ≥ 4.5:1，大号文字 ≥ 3:1 |
| ARIA 属性 | `role` / `aria-*` 属性使用正确，不滥用 |
| 聚焦管理 | 模态打开后聚焦首个可交互元素，关闭后返回触发元素 |

```tsx
// 问题代码
<div onClick={handleClick}>Submit</div>

// 正确写法
<button type="button" onClick={handleClick}>Submit</button>

// 问题代码 - 图标按钮无可访问名
<button onClick={onClose}>
  <CloseIcon />
</button>

// 正确写法
<button onClick={onClose} aria-label="关闭弹窗">
  <CloseIcon />
</button>
```

---

## 国际化（i18n）

**检查目标**：用户可见的文案走 i18n 流程，不硬编码。

| 检查项 | 说明 |
|--------|------|
| 用户可见文案必经 i18n | 按钮文字、提示、错误信息等必须走 `t('key')` 或等价函数 |
| 日期 / 数字格式 | 使用 `Intl.DateTimeFormat` / `Intl.NumberFormat` 按 locale 格式化 |
| 复数形式 | 用 ICU MessageFormat 处理复数，不拼字符串 |
| 长文本截断 | UI 设计考虑多语言长度差异（德语 / 俄语常比中文长 30-50%） |
| RTL 布局 | 如支持阿拉伯语 / 希伯来语，用 CSS logical properties（`margin-inline-start` 等） |

```tsx
// 问题代码
<button>确认删除</button>
<span>{`已选择 ${count} 项`}</span>

// 正确写法
<button>{t('confirm_delete')}</button>
<span>{t('selected_count', { count })}</span>
// i18n 资源中定义：
// "selected_count": "{count, plural, one {# item selected} other {# items selected}}"
```

---

## 错误边界

**检查目标**：组件树有错误兜底，避免白屏。

| 检查项 | 说明 |
|--------|------|
| 顶层错误边界 | App 根组件必须包 `ErrorBoundary`，渲染降级 UI |
| 关键区域独立边界 | 支付 / 登录等关键流程单独包边界，避免一处崩溃导致全站不可用 |
| 错误上报 | `ErrorBoundary` 的 `componentDidCatch` 必须上报监控（Sentry 等） |
| async 错误不被 ErrorBoundary 捕获 | `async` / 事件回调中的错误需手动 try/catch + 上报 |
| 降级 UI 可恢复 | 降级态提供"重试"按钮或刷新引导，不是死胡同 |

```tsx
// 推荐结构
<ErrorBoundary fallback={<AppErrorFallback />}>
  <Suspense fallback={<Loading />}>
    <AppRoutes />
  </Suspense>
</ErrorBoundary>
```

---

## 易误判知识点

审查时容易误报的技术细节，下结论前务必核实：

| 知识点 | 正确行为 | 常见误判 |
|--------|----------|----------|
| `useEffect` cleanup 顺序 | cleanup 先于新 effect 执行 | 误以为 cleanup 在新 effect 之后 |
| `useRef` 在 cleanup 中 | cleanup 时 `ref.current` 仍是当前 effect 设置的值（新 effect 还未执行） | 误以为 ref 已被新 effect 覆盖 |
| `?.` 防御性写法 | `obj?.prop` 已处理 undefined，不是 bug | 误报"未处理 null/undefined" |
| `?? ''` / `|| 0` 兜底 | 开发者有意为之的默认值 | 误报"类型不安全" |
| `React.StrictMode` 双调用 | 开发模式下故意双调用 effect 以暴露副作用，非 bug | 误报"effect 被调用两次" |
| RxJS `throttleTime` 默认 | `{ leading: true, trailing: false }` | 误以为 trailing 也会触发 |
| Server Component 不能用 hooks | `'use client'` 标记才能用 `useState` / `useEffect` 等 | 误报 Server Component 中的 hooks "缺失" |

---

## 常见问题模式

### 订阅 / 监听泄漏

```typescript
// 问题代码
useEffect(() => {
  window.addEventListener('resize', onResize)
}, [])

// 正确写法
useEffect(() => {
  window.addEventListener('resize', onResize)
  return () => window.removeEventListener('resize', onResize)
}, [])
```

### 网络请求缺少错误处理

```typescript
// 问题代码
const fetchUser = async () => {
  const res = await api.getUser(id)
  setUser(res.data)
}

// 正确写法
const fetchUser = async () => {
  try {
    setLoading(true)
    const res = await api.getUser(id)
    setUser(res.data)
    if (!res.data) {
      setEmpty(true)
    }
  } catch (error) {
    setError(error.message)
  } finally {
    setLoading(false)
  }
}
```

### Timer 未清理

```typescript
// 问题代码
useEffect(() => {
  const timer = setTimeout(() => {
    doSomething()
  }, 3000)
  // 缺少清理
}, [])

// 正确写法
useEffect(() => {
  const timer = setTimeout(() => {
    doSomething()
  }, 3000)
  return () => clearTimeout(timer)
}, [])
```

### TypeScript any 滥用

```typescript
// 问题代码
const handleResponse = (data: any) => {
  return data.result.items.map((item: any) => item.name)
}

// 正确写法
interface ApiResponse {
  result: {
    items: Array<{ name: string }>
  }
}
const handleResponse = (data: ApiResponse) => {
  return data.result.items.map(item => item.name)
}
```

### 竞态条件

```typescript
// 问题代码 - 快速切换 userId 时结果可能错乱
useEffect(() => {
  fetchUser(userId).then(setUser)
}, [userId])

// 正确写法 - 使用 AbortController
useEffect(() => {
  const controller = new AbortController()
  fetchUser(userId, { signal: controller.signal })
    .then(setUser)
    .catch(err => {
      if (err.name !== 'AbortError') setError(err)
    })
  return () => controller.abort()
}, [userId])
```
