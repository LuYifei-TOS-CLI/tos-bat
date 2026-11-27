# bat for TerraMaster TOS

使用 `bat` 在终端查看带行号和语法高亮的文本。上游开发者为 The bat developers，TOS 包由 Lu Yifei 维护。

## 安装与使用

适用于 TOS 7。下载与 TNAS 架构对应的 Deb（`amd64` 对应 x86_64，`arm64` 对应 aarch64）及 SHA256SUMS。核对摘要后，在应用中心手动安装。 [TOS 包 Releases](https://github.com/LuYifei-TOS-CLI/tos-bat/releases)

将路径替换为要检查的日志或文本文件。示例只显示第 1 至 80 行。

```sh
bat --paging=never --line-range 1:80 backup.log
```

## 隐私与来源

命令读取当前用户有权限访问的文件，并在终端输出内容。通过用户配置可设置主题和分页程序。

可以通过应用中心卸载命令。TOS 安装包使用上游发布的 Linux 可执行文件，按 soarpkgs 版本清单校验 SHA-256，并随包提供许可证。 [上游项目](https://github.com/sharkdp/bat) · [二进制发行](https://github.com/sharkdp/bat/releases/tag/v0.26.1)
