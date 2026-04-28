# CSS Grid 布局完全指南

## 基础概念

Grid 是二维布局系统，同时控制**行**与**列**。

```css
.container {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  grid-template-rows: auto;
  gap: 16px;
}
```

## 常用模式

### auto-fill 自适应卡片

```css
.grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(280px, 1fr));
  gap: 20px;
}
```

无需媒体查询即可实现响应式卡片网格。

### 圣杯布局

```css
.layout {
  display: grid;
  grid-template-columns: 260px 1fr;
  grid-template-rows: 56px 1fr auto;
  grid-template-areas:
    "header  header"
    "sidebar main"
    "footer  footer";
  min-height: 100vh;
}
```

### 居中简写

```css
.center {
  display: grid;
  place-items: center;
}
```

## Grid vs Flexbox

| 场景 | 选择 |
|------|------|
| 一维排列（行或列） | Flexbox |
| 二维布局（行和列） | Grid |
| 内容优先撑开 | Flexbox |
| 布局优先固定 | Grid |
