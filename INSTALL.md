# 安装指南

## Mac

### Apple Silicon Mac

适用于 M1 / M2 / M3 / M4 芯片。

1. 下载 `1xhs-mac-arm64.dmg`。
2. 打开 dmg 文件。
3. 将 `1xhs.app` 拖到 `Applications`。
4. 从“应用程序”里打开 1xhs。

### Intel Mac

适用于 Intel 芯片。

1. 下载 `1xhs-mac-x64.dmg`。
2. 打开 dmg 文件。
3. 将 `1xhs.app` 拖到 `Applications`。
4. 从“应用程序”里打开 1xhs。

### 如果系统提示“已损坏”或“无法打开”

当前版本如未完成 Developer ID 签名和公证，macOS 可能会拦截首次打开。请确认安装包来源可信后，在终端执行：

```bash
xattr -dr com.apple.quarantine /Applications/1xhs.app
```

然后重新打开应用。

## Windows

1. 下载 `1xhs-win-x64.zip`。
2. 解压到一个固定目录，例如 `D:\Apps\1xhs`。
3. 双击 `1xhs.exe` 启动。
4. 如被安全软件拦截，请确认来源后选择允许。

## 首次使用

1. 输入激活码和邮箱。
2. 进入“新手引导”。
3. 添加一个小红书账号。
4. 在独立 Chrome 环境里完成小红书登录。
5. 创建任务，选择账号和运营策略。
6. 启动任务，结束后查看历史报告。

