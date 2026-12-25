# 隐私与权限 / Privacy and permissions

kuiro调音台使用安卓系统音效处理播放输出。设备配置、偏好、收藏和预设默认保存在本机。用户可自行导出文件，请妥善保管。应用不向更新服务器提交音频、歌曲名称、设置、设备配置或使用记录。

- 频谱、波形和音乐可视化可选。安卓会显示录音权限，应用通过 Visualizer 读取系统允许的播放混音，只在内存中分析，不开启麦克风采音，不保存或上传声音。离开可视化页后暂停采样。
- 前台服务和通知用于保持及显示音效状态，开机恢复可选。通知访问可用于识别播放器，属于系统范围较广的授权，可在系统设置撤销。实验性定向处理需要额外的系统诊断权限，默认不可用。
- 默认每天首次打开会向 GitHub 请求公开版本信息（含预发布版）。可在「设置 → 关于与更新」关闭或手动检查。日期仅用于本机控制检查频率。下载由用户发起，GitHub 及下载服务会接收 IP 地址和请求头等正常网络信息。详情参见 [GitHub 隐私声明](https://docs.github.com/en/site-policy/privacy-policies/github-general-privacy-statement)。
- 更新包保存在应用缓存，检查文件摘要、包名、版本和签名后交给系统安装。允许此来源安装的授权可撤销。浏览器打开外部项目、资料及问题反馈页面时，适用相应网站规则。请勿在公开问题中附带私人备份。

## English

Settings, device profiles, favorites and presets stay on the device unless exported by the user. The update client does not submit audio, song titles, preferences, profiles or listening history.

- Optional Android Visualizer analysis uses permitted output mixes in memory. Android labels the permission as audio recording. The app does not capture microphone input or store or upload audio. Capture stops when leaving the visualizer.
- The foreground service and notifications report active processing. Boot recovery is optional. Notification access for player detection is a broad system permission and can be revoked. Experimental session targeting requires privileged diagnostics access.
- The first launch each day checks public GitHub release metadata including pre-releases by default. Disable it or check manually in 设置 → 关于与更新. The date stays local. Downloads require user action. GitHub and asset servers receive normal network metadata including IP and headers. See [GitHub privacy](https://docs.github.com/en/site-policy/privacy-policies/github-general-privacy-statement).
- Downloads are cached and checked for digest, package, version and signer. Android controls installation. Installation access can be revoked. External sites apply their own policies. Keep private backups out of public issues.
