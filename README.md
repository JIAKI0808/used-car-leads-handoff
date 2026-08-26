# 二手车线索管理 HTML 还原稿

这是从 Figma 节点还原出的移动端高保真静态原型，用于前端开发交接和视觉对齐。

## 快速预览

直接用浏览器打开：

```text
index.html
```

页面按移动端 `375 x 812` 视口还原，建议使用 Chrome DevTools 的移动设备模式查看。

## 设计来源

- Figma 文件：`D-二手车相关26年7月后更新`
- Figma 节点：`node-id=2-2`
- 原始链接：https://www.figma.com/design/OXnD3ASBFPZ1Jpskrm12DR/D-%E4%BA%8C%E6%89%8B%E8%BD%A6%E7%9B%B8%E5%85%B326%E5%B9%B47%E6%9C%88%E5%90%8E%E6%9B%B4%E6%96%B0?node-id=2-2

## 目录结构

```text
.
├── index.html
├── assets/
│   ├── *.svg
│   └── png/
├── screenshots/
│   ├── figma-reference-list.png
│   ├── html-preview-list-full.png
│   ├── html-preview-detail.png
│   ├── html-preview-add.png
│   ├── html-preview-assessor-picker.png
│   ├── html-preview-advisor-picker.png
│   └── html-preview-car-cascader.png
└── interaction-spec.md
```

## 已还原范围

- 工作台顶部导航、状态栏、渠道 Tab。
- 线索列表卡片，包括意向等级、跟进状态、临期/超期提示、电话、详情入口。
- 状态筛选：全部、待跟进、跟进中、暂败、成功收车。
- 线索详情页，包括线索信息、意向等级说明、跟进记录时间线、空记录状态。
- 新增线索页，包括必填校验、人员选择、车型四级联动、意向等级选择、备注字数统计。
- 弹层状态：驻店评估师、推荐销售顾问、品牌车型、客户意向等级。

## 技术说明

- 当前交付是纯 HTML/CSS/JS，无构建依赖。
- CSS 和 JS 内联在 `index.html` 中，方便前端一次性查看还原细节。
- 图片和图标都使用本地 `assets/` 目录，不依赖外部 CDN。
- 当前数据为演示数据，前端接入业务接口时需要替换为真实字段。

## 前端接入建议

建议不要直接把 `index.html` 当生产代码使用，而是作为视觉和交互参考拆成业务组件：

```text
LeadList
LeadCard
LeadDetail
AddLeadForm
PersonPicker
CarCascader
IntentLevelPicker
StatusFilterTabs
```

如果是小程序实现，需要重点复用这里的尺寸、间距、颜色、状态规则和弹层结构，把 DOM 事件替换成小程序事件与页面路由。

## 交接检查

- 使用 `screenshots/figma-reference-list.png` 和 `screenshots/html-preview-list-full.png` 对比列表页。
- 使用 `screenshots/html-preview-detail.png` 对比详情页。
- 使用 `screenshots/html-preview-add.png` 对比新增页。
- 使用弹层截图核对选择器样式和选中态。

