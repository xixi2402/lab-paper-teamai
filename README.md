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
| `docs/` | 期刊 A（中文、GB/T 7714）与期刊 B（英文临床、Vancouver）的要求与自检清单 |
| `workflows/` | 一键投稿门禁 `pre-submit` |
| `culture.md` | 组内共识 |
| `learnings/` | 组员沉淀的经验（由 `teamai contribute` 写入） |

## 一键投稿自检

`pull` 之后，AI 工具里会多一个 `/workflow-pre-submit`。直接对它说：

```text
/workflow-pre-submit 检查 manuscript/abstract.md 投期刊 A
```

默认参数是 `journal-a` + `manuscript/abstract.md`，所以直接运行也会跑。
换期刊或换稿子时传参：

```text
/workflow-pre-submit journal=journal-b manuscript=manuscript/main.md
```

工作流会先读对应期刊的 `docs/<期刊>/` 和 `rules/`，再逐项检查，最后给出「可投 / 需修改后投 / 不可投」的结论和阻塞项。
每次运行都有记录，可以在 `teamai workflow` 或 Dashboard 里回看。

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
