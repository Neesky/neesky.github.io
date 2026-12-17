# Fang Li · 学术主页

这是可直接交给 GitHub Pages 的纯静态站点。双击 `index.html` 可离线预览正文，论文、代码和项目外链需要联网。修改 `index.html` 更新内容，修改 `style.css` 更新样式；无需安装依赖或执行构建。

页面布局参考 [Jinrong Zhang 的学术主页](https://zhangjinrong731.github.io/)，包括顶部导航、个人侧栏和双栏论文条目。侧栏头像裁自本人简历；论文配图裁自对应论文，点击可打开大图。

## 发布到 GitHub Pages

1. 在 `Neesky` 账号创建或打开名为 `neesky.github.io` 的仓库。若希望使用另一个账号，仓库名要改成该账号的 `<用户名>.github.io`。
2. 将此目录的 `index.html`、`style.css`、`images/`、`.nojekyll` 和 `README.md` 放到仓库 `main` 分支根目录。确保连同隐藏文件 `.nojekyll` 一并上传。
3. 在 **Settings → Pages → Build and deployment** 选择 **Deploy from a branch**，将来源设为 `main`、`/(root)` 后保存。
4. 部署完成后，打开 `https://neesky.github.io/`。已有单独的项目站点（例如 `/VoxStruct3D/`）仍按各自仓库的 Pages 配置发布。

## 内容维护

- `RACE` 的 ICLR 录用和 `Energy-Guided Flow Matching` 的 CVPR 录用按本人提供的更新记录；目前未写会议年份。正式论文集上线后，可以给会议标签加年份并替换论文链接。
- `TRCoRSurg` 使用 CVF 正式论文链接。`MIAR` 的 ICME Oral 及奖项来自本人简历。
- 主页使用已公开的北航学术邮箱。原始简历、手机号和未公开稿件不包含在站点中。
- 在 `Selected Publications` 添加论文时，可复制一个 `<article class="paper">`，为其指定唯一的 `id`，并填入会议信息、作者、简介和链接。

论文配图：RACE（图 2）、Energy-Guided Flow Matching（图 2）、TRCoRSurg（图 2）、iFAN（图 2）、LiWi（图 1，ADD 流程）、VoxStruct3D（图 1）和 MIAR（图 1）。论文出处见对应条目的 Paper 链接。
