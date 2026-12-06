# Knowledge Tree

我的课程知识树：每个主题都可以展开，多个主题可以同时打开对照着看。

网站：https://jasonzhang060911.github.io/knowledge-tree/

## 加笔记

- **Claude Code**：直接说「帮我整理 CSC263 的笔记」，它会按 `FORMAT.md` 写好 `courses/csc263.md`、提交并推送，网站约 1 分钟后更新。
- **其他 chat（网页版 ChatGPT / Claude 等）**：把 `FORMAT.md` 的内容和讲义一起发给它，让它「按这个格式输出一个完整的 Markdown 文件」。
  然后在 GitHub 网页上进入 `courses/` → **Add file → Create new file**，文件名写 `课程代码.md`，粘贴后 Commit。

## 本地预览

```bash
python3 -m http.server 8311
```

然后打开 http://localhost:8311
