# React 性能优化实践

## 组件渲染优化

### React.memo

```jsx
const ExpensiveList = React.memo(({ items }) => {
  return items.map(item => <ListItem key={item.id} {...item} />);
});
```

`memo` 对 props 做浅比较，避免父组件更新导致子组件无意义重渲染。**适用场景**：纯展示组件、列表项组件。

### useMemo / useCallback

```jsx
const sorted = useMemo(() => items.sort(compare), [items, compare]);
const handleClick = useCallback((id) => dispatch({ type: 'SELECT', id }), [dispatch]);
```

**原则**：只在真正需要稳定引用（如传递给 memo 子组件）或计算开销明显时使用，不要无差别包裹。

## 列表虚拟化

长列表（> 100 项）使用虚拟滚动只渲染可视区域：

- **react-window** — 轻量（2KB），覆盖多数场景
- **react-virtuoso** — 支持动态高度，免测量

## 代码分割

```jsx
const Editor = React.lazy(() => import('./Editor'));
```

结合 `Suspense` + `React.lazy`，将非首屏组件按路由或交互时机延迟加载。

## 关键指标

| 指标 | 目标值 |
|------|--------|
| FCP | < 1.8s |
| LCP | < 2.5s |
| TBT | < 200ms |

> 优化方向：减少 bundle 体积、图片懒加载、关键 CSS 内联、合理使用缓存策略。
