# Actions-OpenWrt

基于 GitHub Actions 的 OpenWrt 固件自动编译项目，支持手动触发编译，完全自定义。默认源码为 [ImmortalWrt](https://github.com/immortalwrt/immortalwrt)（天灵官方），用户也可自行指定其他仓库地址。

## 快速开始

### 1. Fork 本仓库

点击右上角 Fork，将仓库复制到你的 GitHub 账号下。

### 2. 准备 .config 文件

替换仓库根目录的 `.config` 为你自己设备的配置文件。获取方式：

- **方式一**（推荐）：在本地 Linux 环境执行 `make menuconfig` 生成
- **方式二**：从已有的 OpenWrt 固件备份 `/proc/config.gz` 提取 复制到仓库根目录，推送即可。

### 3. 手动触发编译

1. 进入仓库 **Actions** 页面
2. 选择 **编译 OpenWrt 固件**
3. 点击 **Run workflow**，填写参数：

| 参数 | 说明 | 默认值 |
|------|------|--------|
| 源码仓库 | 源码仓库地址（支持任意 OpenWrt 衍生版） | `https://github.com/immortalwrt/immortalwrt.git` |
| 分支 | 源码分支 | `master` |
| LAN IP | 固件 LAN 口 IP | `192.168.1.1` |
| 用户名 | 登录用户名 | `root` |
| 密码 | 登录密码 | `password` |

4. 点击绿色 **Run workflow** 按钮开始编译

### 4. 下载固件

编译完成后（约 2-3 小时），固件自动发布到 **Releases** 页面，进入即可下载。

## 编译流程

```
手动触发 → 拉取指定分支源码 → 应用 .config → 注入 LAN IP/用户名/密码 → 编译 → Release 发布
```

## 自定义脚本说明

`custom.sh` 在编译阶段自动执行，负责：

- 设置 LAN 口 IP 地址
- 设置 root / 自定义用户密码（SHA-512 加密）
- 支持创建非 root 用户
- 默认时区设为 `Asia/Shanghai`

你可以按需修改 `custom.sh` 添加更多自定义设置。

## 权限配置

本项目**无需手动创建任何 Token**。Release 发布使用的是 GitHub Actions 内置的 `GITHUB_TOKEN`，工作流中已显式声明 `contents: write` 权限。

但需要确认仓库的 Actions 权限设置为「读写」：

1. 进入仓库 **Settings** → **Actions** → **General**
2. 在 **Workflow permissions** 中选择 **Read and write permissions**
3. 点击 **Save**

> 如果选择的是 Fork 仓库，默认权限可能为只读，需要手动改为读写。

## 注意事项

- 首次编译需下载大量源码包，耗时较长，请耐心等待
- 建议使用自己的 `.config` 替换示例文件，示例默认为 x86/64 目标
- 首次登录后请务必修改密码
- GitHub Actions 每月有免费额度限制，免费账户 2000 分钟/月