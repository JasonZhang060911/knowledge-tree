# Knowledge Tree

我的课程知识树：每个主题都可以展开，多个主题可以同时打开对照着看。

网站：https://jasonzhang060911.github.io/knowledge-tree/

## 加笔记

- **Claude Code**：直接说「帮我整理 CSC263 的笔记」，它会按 `FORMAT.md` 写好 `courses/csc263.md`、提交并推送，网站约 1 分钟后更新。
- **其他 chat（网页版 ChatGPT / Claude 等）**：把 `FORMAT.md` 的内容和讲义一起发给它，让它「按这个格式输出一个完整的 Markdown 文件」。
  然后在 GitHub 网页上进入 `courses/` → **Add file → Create new file**，文件名写 `课程代码.md`，粘贴后 Commit。

## 笔记要求

完整格式见 [FORMAT.md](FORMAT.md)，最重要的是：

- **不要漏知识点**：讲义里每个定义、公式、算法步骤、例题、注意事项都要写进来，写完对照材料逐页检查。
- **写成笔记，不是聊天**：简洁的复习笔记风格，不要「好的」「下面我来解释」这类对话语气。
- **Keyword 用英文**：术语、概念名、标题都用英文，解释可以用中文。
- **图**：看图能帮助理解的就一定要加（如 sigmoid 曲线、BST 结构和操作），但不是每个点都配图；纯定义、公式推导这类不放。

## 本地预览

```bash
python3 -m http.server 8311
```

然后打开 http://localhost:8311
