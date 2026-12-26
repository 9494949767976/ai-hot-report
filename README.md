\# AI 热点日报（AI交付练习项目）



\## 项目简介

一个单文件 HTML 的 AI 热点日报生成与展示工具。通过 DeepSeek 生成严格 JSON 数据，粘贴后自动渲染 5 条热点卡片。



\## 迭代过程

\- v1：纯静态标题 HTML

\- v2：静态 5 条示例卡片

\- v3：支持粘贴 JSON 自动渲染 + 异常报错 + 防 XSS 转义

\- v4：localStorage 保存日报，刷新不丢数据 + 恢复示例



\## 我验证过的测试

\- 正常测试：DeepSeek 返回 JSON 后成功渲染 5 条真实热点

\- 异常测试：粘贴非 JSON 指令文本，页面提示 JSON 解析失败，不白屏

\- 安全测试：title 中注入 `< img onerror=alert(1)>` 仅按文本显示，不弹窗



\## 可复用 Prompt 模板

要求 AI 输出严格 JSON 数组，包含 title / summary / url，不要解释和 Markdown 代码块。

