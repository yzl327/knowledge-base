# TypeScript 工具类型速查

## 内置工具类型

### Partial<T>
将所有属性变为可选。
```ts
type Partial<T> = { [P in keyof T]?: T[P] };
```

### Required<T>
将所有属性变为必填。
```ts
type Required<T> = { [P in keyof T]-?: T[P] };
```

### Pick<T, K>
从 T 中选取指定属性。
```ts
type Pick<T, K extends keyof T> = { [P in K]: T[P] };
```

### Omit<T, K>
从 T 中排除指定属性。
```ts
type Omit<T, K extends keyof any> = Pick<T, Exclude<keyof T, K>>;
```

### Record<K, V>
构造键类型为 K、值类型为 V 的对象。
```ts
type Record<K extends keyof any, V> = { [P in K]: V };
```

## 常见自定义工具类型

```ts
// 深度 Partial
type DeepPartial<T> = { [P in keyof T]?: DeepPartial<T[P]> };

// 提取函数返回值
type Return<T> = T extends (...args: any[]) => infer R ? R : never;

// 排除 null/undefined
type NonNullable<T> = T extends null | undefined ? never : T;
```
