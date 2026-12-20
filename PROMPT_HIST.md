# Prompt History

## 2026-12-20

- 改成默认英文网页，增加中英文切换按钮
  - 将 `index.html` 改为英文版（默认页），中文版移至 `zh.html`
  - 两页侧边栏加入 EN / 中文 胶囊式切换按钮，并标注 hreflang
  - `en.html` 改为跳转到 `index.html`，保留旧链接

- update remote repo
  - `git push origin master` 将提交 32d87f7 推送到 GitHub Pages 远端仓库

## 2026-12-21

- 右上角增加一个 email 图标 to contact me with requirement form
  - 确认收件邮箱 quanpute@gmail.com，采用 mailto 草稿方案（静态站点无需后端）
  - `index.html` / `zh.html` 右上角固定圆形邮件图标，点击打开需求表单弹窗
  - 表单字段：称呼、回复邮箱、需求类型、需求描述；提交后打开邮件客户端并预填主题与正文
  - 支持点击遮罩 / × / Esc 关闭；含直达邮箱的兜底链接与中英文文案
