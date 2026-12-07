# break-axis

ECharts 折线图的**断轴（broken axis）**计算库：把「异常峰值把正常数据压成一条直线」的轴自动切成多段，正常区间和异常区间各自保留可读的纵轴比例。

纯 TypeScript，无运行时依赖，不绑定图表实例——输入数据数组，输出断点区间。

## 解决什么问题

成本 / 监控类数据常有极端离群值。以「日成本」为例：某天因故障产生 10× 峰值，线性轴下其余 300 天的曲线被压成贴底直线，看不出任何波动。

断轴的做法是把纵轴切成若干段，每段用自己的量程，把离群段单独隔离出去。难点不在「切一刀」，而在**切多少段、切在哪、每段留多宽**——切少了离群值仍会挤压，切多了轴变得难以阅读。

## 核心设计

### 1. IQR 离群检测

先用四分位距定正常值边界：

```
b_upper = Q3 + 1.5 × IQR
b_lower = Q1 − 1.5 × IQR
```

落在 `[b_lower, b_upper]` 之外的值视为离群点。`IQRBreakAxisResult.debug` 会一并返回 `Q1 / Q3 / IQR / b_upper / b_lower / normalCount / outlierCount`，便于排查为什么某段被判为异常。

### 2. 纯函数管道

断点区间依次流经一组 `BreakProcessor`，每个 processor 只做一件事：

| Processor | 职责 |
|---|---|
| `combineRawBreaks` | 合并相邻 / 重叠的原始断区间 |
| `roundAndValidate` | 把断点取整到可读刻度，并校验区间合法性 |
| `createMinWidthFilterProcessor` | 过滤掉过窄的区间（视觉上不足一个刻度间距） |

处理器通过 `createComputeFunctions()` 注入依赖，自身不持有状态，因此可以单独测试、单独替换。

### 3. 收敛反馈循环

`processBreaksWithFeedback` 最多迭代 `maxIters`（默认 5）轮：

```
计算断点 → 生成签名 → 签名与上一轮相同？
                      ├─ 是 → 收敛，返回
                      └─ 否 → 进入下一轮
```

签名由 `breaksSignature()` 对区间序列生成。**只有签名稳定才返回**，避免「处理器之间来回震荡」导致断点抖动。这也是 `roundAndValidate` 的取整方向需要单独修过一次的原因——取整方向不一致时，区间会在两个状态间反复跳，永远不收敛。

## 用法

```ts
import { calculateBreakAxis, calculateIQRBreakAxis, useBreakAxis } from './src/composables/useBreakAxis'

// 只要 IQR 判定结果（拿到正常 / 离群边界）
const iqr = calculateIQRBreakAxis(data)

// 要完整断轴方案（走完管道 + 收敛循环）
const result = calculateBreakAxis(data, options)
// result.breaksUpper / result.breaksLower  → 断点区间
// result.debug                             → 调试信息

// Vue 3 composable 封装
const { ... } = useBreakAxis()
```

## 类型

`src/types/breakAxis.ts`：

- `BreakInterval` — `{ start, end }`
- `IQRBreakAxisResult` — IQR 计算结果 + debug
- `BreakDebug` — 扩展调试信息（含正常值实际 `normalMin / normalMax`）
- `BreakMetadata` — 只含原始数据，不含中间量

## 背景

从内部云成本管理平台的趋势图组件中抽离。原始实现是内联在图表组件里的一次性逻辑，这里重构成纯函数管道 + 依赖注入的独立版本。

因为公司代码不能直接开源，仓库以脱敏快照形式推送，看不到完整迭代历史；`roundAndValidate` 的取整方向修复是其中一个独立的 fix commit。

## 状态

个人项目，未发布到 npm，暂无 issue / PR 受理计划。代码可直接阅读与复用。
