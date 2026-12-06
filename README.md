# PeakGo Android 调试包（自动覆盖分支）

这个分支只做一件事：给手机上的 PeakGo 自更新提供 `manifest.txt` 和 `peakgo-debug.apk`。

由 `android/tools/publish-update.sh` 覆盖写入，不要手改。

手机侧为什么不用 Releases：部分网络下 `github.com` 的 443 不可达，而
`raw.githubusercontent.com` 可达，所以走原始文件直链。

```
https://raw.githubusercontent.com/cygnusyang/peakgo-release/android-updates/android/manifest.txt
https://raw.githubusercontent.com/cygnusyang/peakgo-release/android-updates/android/peakgo-debug.apk
```

本包为 debug 签名，仅供本机迭代，不作对外分发。
