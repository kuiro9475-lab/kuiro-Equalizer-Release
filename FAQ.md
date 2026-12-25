# 常见问题 / FAQ

### 为什么 v8.0.0 查不到新版？ / Why does v8 miss updates?

旧版只查正式版。先导出设置，打开 [发布列表](https://github.com/kuiro9475-lab/kuiro-Equalizer-Release/releases)，手动下载 v9.0.0 或更高预发布 APK，保留原应用覆盖安装。后续默认包含预发布。遇到限流请稍后重试或手动下载。

Export settings and install a v9 or later pre-release APK over v8 from Releases. Keep the existing app. Older checks only see stable releases. New checks include pre-releases. Retry later or use Releases if rate limited.

### 推杆能动，为什么听不出变化？ / Why is there no audible change?

确认 EQ 已开并拥有控制权，检查当前模式、输出和播放器。用低音量对比平直和小幅衰减。仍无变化时请反馈设备组合，避免继续加大增益。

Check EQ, effect control, mode, output and player. Compare flat with a modest cut at low volume. Report the setup if nothing changes. Avoid increasing gain.

### 有频谱就代表音效生效吗？ / Does a spectrum prove EQ works?

频谱显示系统允许读取的输出。它无法证明每个频段的实际响应。缺少权限或播放路径不支持时可能无法采样。

The spectrum shows permitted output data. It cannot verify individual band response. Permissions and routing can block capture.

### 如何撤回调节？ / How do I undo a change?

先关闭 EQ，再检查设备配置及平直预设。删除或覆盖前的部分设置可在回退副本中找到。重要配置请另行导出。

Turn EQ off, then check the profile and flat preset. Recovery copies cover some overwrites and deletions. Export important settings separately.
