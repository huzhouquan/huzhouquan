# 胡周全

苏州大学 · 软件工程本科在读

我做 AI 应用和开发工具，喜欢从一个能复现的问题开始。查资料时，怎样回到支持答案的原文？检查代码时，怎样区分新增问题和移动过的旧代码？下面是我的实现和验证记录。

## 两个独立开发的工具

### [Myself · AI 知识库问答](https://github.com/huzhouquan/Myself)

上传多份文档后可以连续提问、生成摘要，点击引用可回到 PDF 对应段落。我负责从文档入库、混合检索到原文对照界面的开发。检索依据不足时，系统会换用同义词重查，仍找不到依据则提示补充材料。

[检索设计](https://github.com/huzhouquan/Myself/blob/main/docs/RAG-DESIGN.md) · [PDF 阅读器实现](https://github.com/huzhouquan/Myself/blob/main/apps/web/src/components/chat/PdfSourceViewer.vue)

### [aigit · Git 提交检查与 AI 代码审查](https://github.com/huzhouquan/CLI_git_ai)

在本地检查暂存区中的 TypeScript 变更，也可以在合并请求中查看审查意见。我用语法树对比改动前后的函数，减少移动和重新排版引起的误报。教程提供无需模型密钥的练习，报告分别列出开源提交和构造样本的结果。

[新手教程](https://github.com/huzhouquan/CLI_git_ai/blob/main/docs/getting-started.md) · [回放方法与结果](https://github.com/huzhouquan/CLI_git_ai/blob/main/docs/history.md)

## 系统软件与团队协作

| 项目 | 我的工作 | 演示与验证 |
| --- | --- | --- |
| [算邻 · 多终端任务调度](https://github.com/luyu3471-pixel/suanlin/tree/engineering/roadmap) | 团队项目。我负责工作台、协调服务和执行端开发，参与节点掉线后的接管验证。 | [三分钟演示](https://github.com/luyu3471-pixel/suanlin/blob/engineering/roadmap/reports/p2/demo.mp4) · [同机容器故障复现](https://github.com/luyu3471-pixel/suanlin/blob/engineering/roadmap/reports/p2/README.md) |
| [毫厘之间 · 大幅图纸校审](https://github.com/huzhouquan/haoli-zhijian) | 负责图块调度与差异筛选，支持在有限内存下逐项复核图纸改动。 | [三版校园图样例](https://github.com/huzhouquan/haoli-zhijian/blob/master/examples/README.md) · [调度实验](https://github.com/huzhouquan/haoli-zhijian/blob/master/docs/p5-experiment.md) |

## 视觉与交互应用

| 项目 | 我的工作 | 实现与验证 |
| --- | --- | --- |
| [舒展 · 动作指导与训练记录](https://github.com/huzhouquan/PoseProject_github) | 独立开发摄像头训练页面、姿态反馈和记录查询。训练时提示偏差，结束后按日期和动作查看有效时长。 | [训练界面](https://github.com/huzhouquan/PoseProject_github/blob/master/Stretch_Github/src/components/vision/CameraStage.vue) · [统计面板](https://github.com/huzhouquan/PoseProject_github/blob/master/Stretch_Github/src/components/modals/DashboardModal.vue) |
| [姑苏寻纹 · 木版年画互动工坊](https://github.com/huzhouquan/gusu-xunwen) | 主导五道工序的交互开发，负责 SVG 画布操作、撤销重做、进度保存与恢复。 | [花鸟样稿的编辑、存档与导出验证](https://github.com/huzhouquan/gusu-xunwen/blob/main/evidence/测试报告/2026-10-23-移除位置构图/报告.md) |
