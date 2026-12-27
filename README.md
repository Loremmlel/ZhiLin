# ZhiLin

用 Godot 4.8 stable 打开根目录的 `project.godot`。当前使用 Forward Plus，尚未设置主场景。

## 换电脑

每台电脑安装 Git、Git LFS 和相同版本的 Godot。以下命令使用 GitHub SSH。把克隆和检出分开，可以避开本机 Git for Windows 2.45.1 在克隆时拦截 LFS `post-checkout` 钩子的问题。

```sh
git lfs install
git clone --no-checkout git@github.com:Loremmlel/ZhiLin.git
cd ZhiLin
git checkout master
git lfs ls-files
```

已有仓库可跳过克隆，在工作区干净时执行 `git pull --ff-only`。如果先克隆后安装 LFS，再执行 `git lfs pull`。确认素材前显示 `*` 后再打开工程，`-` 表示本地只有指针。

换机前保存并关闭编辑器，检查 `git status`，提交改动并运行 `git push`。另一台电脑开工前先拉取。两边都改过同一个二进制文件时，保留两份再决定用哪份。

## 文件归属

- 普通 Git 保存工程、脚本、文本场景与资源、SVG、`.import` 导入设置和 `.uid`。移动资源时用 Godot 的文件系统面板，并一并提交关联改动。
- Git LFS 保存位图、绘图源文件、音视频、字体、模型等二进制素材。具体扩展名见 [.gitattributes](.gitattributes)。新格式首次提交前用 `git check-attr filter -- 文件路径` 检查，输出 `filter: lfs` 表示已匹配。
- `图片资料/谷歌地球/` 保存卫星图原件。便携版编辑器可放在 `Godot/`，该目录只同步阻止资源扫描的 `.gdignore`。本机导入缓存 `.godot/` 和导出目录 `build/`、`exports/` 不提交。
