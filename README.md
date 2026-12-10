# 课题组论文规范（TeamAI 团队仓库）

这个仓库不存论文正文，也不存实验数据。它存的是**课题组用 AI 写论文时的工作方式**：
写作规范、投稿自检流程、图表要求、审稿回应模板，以及组里踩过的坑。

## 成员怎么接入

在你自己写论文的目录里执行一次：

```bash
npm i -g teamai-cli@latest
teamai init https://github.com/xixi2402/lab-paper-teamai
teamai pull
teamai doctor
```

之后每次打开 AI 工具，团队规范自动同步。

## 仓库里有什么

| 目录 | 内容 |
|---|---|
| `rules/` | 始终生效的硬约束：写作、引用、图表、数据与诚信 |
| `skills/` | 按需加载的流程：投稿自检、文献综述、出图、审稿回应 |
| `agents/` | 模拟审稿人 |
| `docs/` | 目标期刊的要求与自检清单 |
| `culture.md` | 组内共识 |
| `learnings/` | 组员沉淀的经验（由 `teamai contribute` 写入） |

## 怎么改规范

不要直接改主干。新建分支、提交、开 PR：

```bash
git checkout -b rules/tighten-abstract
# 修改文件
git add -A && git commit -m "rules: 摘要上限改为 200 字"
git push -u origin rules/tighten-abstract
```

或用 `teamai push`，它会自动开分支和 PR。

## 注意

- 这是**公开仓库**：任何人都能看到内容，所以只放规范与模板。
- 不要把未发表数据、论文正文、受试者信息、审稿材料放进来；这些留在本地或私有存储。
- 示例与引用不要包含未公开的实验结果。
- 本仓库只放规范与模板，不放论文正文和原始数据。
