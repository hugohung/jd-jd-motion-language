# 京东微信域界面动效语言

一个参数化的动效语言 skill，用于把动效设计意图转译为京东微信域产品中的具体参数。

## 定位

- 上层输入：来自 `jd-motion-principles` 等 12 法则基础 skill 的场景性格和情绪方向。
- 本层作用：输出京东品牌下的坐标系、运动模式、时长、缓动曲线和编排规则。
- 下层输出：供 Lottie / CSS / Motion / GSAP 等执行 skill 渲染实现。

## 覆盖范围

- 坐标系：X / Y / Z 三轴
- 运动类型：微观（micro）与宏观（macro）
- 运动模式：轴运动、容器转换、淡入淡出
- 场景分类：平台场景（platform）与互动场景（campaign）
- 时长表与缓动表
- 编排规则

## 目录结构

```
jd-jd-motion-language/
├── SKILL.md                      # 核心入口
├── README.md                     # 本文件
├── LICENSE                       # MIT
├── examples/                     # 案例（待补充）
│   └── .gitkeep
└── references/                   # 详细参数表
    ├── timing-table.md
    ├── easing-table.md
    ├── axis-mapping.md
    ├── composition-rules.md
    └── framework-mapping.md
```

## 使用方式

1. 先用基础 skill 判断场景性格和情绪。
2. 调用本 skill，输入场景、元素类型、运动意图。
3. 本 skill 输出结构化的动效参数。
4. 执行 skill 根据参数生成最终动效。
5. 基础 skill 再审查生成结果是否违反反模式。

## 后续计划

- 补充 `examples/` 下的 DSL 案例。
- 根据实际落地反馈细化平台/互动边界。
