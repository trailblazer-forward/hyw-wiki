# HYW-Wiki

欢迎来到 H（互助）Y（研讨）W（维基）-Wiki。这里主要分享我们在学习高中知识时候的感悟与理解。

# 部署

1. 使用包管理器安装 graphviz、uv 软件包。
2. 使用 `uv sync`。
3. 使用 `uv run properdocs serve` 预览网页或使用 `uv run properdocs build` 构建网页。

Ubuntu/Debian:

```bash
$ sudo apt update && sudo apt install -y graphviz uv && uv sync && uv run properdocs serve
```

Arch Linux:

```bash
$ sudo pacman -Syu && sudo pacman -S graphviz uv && uv sync && uv run properdocs serve
```
