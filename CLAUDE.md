# Knowledge Tree

这是我的课程知识树网站：每门课一个 Markdown 文件在 `courses/`，推送到 `main` 后 GitHub Actions 会自动部署到 GitHub Pages。

## 当我说「整理笔记 / 把 XX 放进知识树」

1. 读我给的材料（讲义 PDF、笔记、截图……）。课程资料一般在 `~/Desktop/<课程代码>/`，比如 `~/Desktop/CSC263/`。
2. 按 `FORMAT.md` 的格式写进 `courses/<课程代码小写>.md`：
   - 文件不存在就新建；已经存在就**在原有内容上合并**（加新的周 / 章，或补充已有主题），不要删掉我之前的内容。
   - 需要的图片放进 `images/`，文件名加课程前缀。
   - 写作要求见 `FORMAT.md`：不要漏知识点；写成简洁的笔记，不是聊天回答；keyword 用英文；看图能帮助理解的（函数曲线、BST 等数据结构、模型结构）一定要配图，但不要每个点都放图。
3. 查漏：对照材料逐页再过一遍，补上漏掉的知识点。
4. 本地检查：`python3 -m http.server 8311` 后打开 http://localhost:8311 ，确认新内容能展开、公式能显示。
5. `git add`、commit（信息写清楚加了哪门课哪些内容）、`git push`。
6. 告诉我加了什么，以及网站地址（见 README）。

不要改 `index.html`，除非我明确要求改网站本身。
