B 站具有许多号码，本文旨厘清他们的关系和作用。

## 视频相关

- AV 号：视频的纯数字的号码，如：av1234567。
- BV 号：由数字和字母组成，如：BV1ZL411V7Hk。

**AV 号和 BV 号在本质上并没有区别。**

AV 号和 BV 号完全能够无损转换。他们只是形式上的不同。

可以在 `commonMain` Module 的 `sdl.moe.yabapi.util.encoding` 包下找到 `BiliVideoIdConvert.kt` 文件。里面定义了这两种号码的转换方法。