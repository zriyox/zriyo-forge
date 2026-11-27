# zriyo-forge

> 停止维护。这是我 2026 年初的学习项目，代码留作参考，不再更新，也不处理 issue 和 PR。

用自然语言描述需求，生成一个能跑的 Vue 3 项目。后端是 Java 21 + Spring Boot 3.5 + LangChain4j，前端在 [zriyo-code-web](https://github.com/zriyox/zriyo-code-web)。

## 做了什么

- 先规划目录骨架，再按依赖顺序逐个生成文件
- 生成后自动构建；构建报错或浏览器控制台报错，交回给模型修复，有重试上限
- 给模型的工具：读文件、写文件、列目录、执行命令
- 流式输出可断线续传，生成任务在后台跑，不依赖前端连接
- 每次生成存一个版本，可以回滚

## 现在去哪

这里面的思路后来用在了 [agent-supervisor-mcp](https://github.com/zriyox/agent-supervisor-mcp) 上：让 Claude Code 并行派多个编码 agent，验收通过才能合入。

## License

MIT
