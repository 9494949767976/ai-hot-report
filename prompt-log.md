\# Prompt 与踩坑记录



1\. 踩坑：把“生成指令 Prompt”直接粘进了“JSON 数据框”，导致 Unexpected token '请' 报错。

&#x20;  解决：区分“给 AI 的指令”和“AI 返回的 JSON 结果”，只粘贴 `\[ ... ]` 部分。

2\. 安全：渲染前必须做 HTML 转义，链接限制 http/https 或 #。

3\. 体验：加入 localStorage，刷新页面不丢失已更新日报。

