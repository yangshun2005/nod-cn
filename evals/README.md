# Nod 能力评估

针对真实的 Nod 测试框架运行真实任务，使用真实模型、模拟应用和仿冒网站，并报告 Nod 的正确率。Pi 的 `web_search` 和 `fetch_content` 工具在服务器上运行，仍可访问公共网络。评估会调用在线模型并产生费用；单元测试从不运行它们。

阅读 [能力评估](../docs/src/content/docs/contribute/evals.mdx) 了解评分方式、CI 工作流、判定规则、场景列表，以及如何编写和校准场景。

```sh
pnpm run eval:capability doctor --fix   # check Docker, images, database and keys
pnpm run eval:capability run --tier pr --repeat 1
pnpm run eval:capability help
```