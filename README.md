# 手工活咨询

网站由 GitHub Pages 发布：

- 首页：https://shougongjober.github.io/-/
- 二维码管理后台：https://shougongjober.github.io/-/admin.html

## 更新二维码

1. 在 GitHub 为 `shougongjober/-` 创建 Fine-grained Personal Access Token。
2. 只授予此仓库的 Contents：Read and write 权限。
3. 打开二维码管理后台，输入 Token 并验证。
4. 选择新二维码并保存。后台会将图片缩放至最长边不超过 2048 像素并转换为 WebP，再提交到 `consultation-code-v2.webp`；GitHub Pages 部署完成后，访客会看到更新后的二维码。如文件在保存期间被其他更新修改，后台会刷新文件版本并自动重试。

Token 仅保存在当前浏览器的 session storage，不会写入仓库。完成操作后可在后台退出登录。
