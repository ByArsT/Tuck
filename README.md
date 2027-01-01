<picture>
  <source media="(prefers-reduced-motion: reduce)" srcset="./Welcome.png">
  <img src="./Tuck.webp" width="100%" alt="Tuck · 用颜色和封面，一眼认出你的文件夹">
</picture>

<p align="center">
  <strong>把旅行照、报告首页和手记标题，放到 Mac 文件夹上。</strong><br>
  选好封面，关掉 Tuck。下一次打开访达，熟悉的画面还在。
</p>
<p align="center">
  <a href="https://github.com/ByArsT/Tuck/releases/download/v0.4.2/Tuck-0.4.2-arm64.dmg"><img width="226" height="50" src="./Download.png" alt="下载 Tuck 0.4.2 安装包"></a>
</p>
<p align="center">
  Apple 芯片 · macOS 14 及以上 · 简体中文 · 7.35 MB<br>
  <a href="./README.en.md">English</a>　·　<a href="https://github.com/ByArsT/Tuck/releases/tag/v0.4.2">版本与校验值</a>　·　<a href="./PRIVACY.md">隐私</a>　·　<a href="https://github.com/ByArsT/Tuck/issues">反馈</a>
</p>

> **安装前请留意**　这是公开预览版，采用本机临时签名，尚未使用 Developer ID 签名或经 Apple 公证。macOS 可能阻止打开。请只从本项目的 [Releases](https://github.com/ByArsT/Tuck/releases) 下载，核对 SHA-256，并保留系统安全保护。

## 每个文件夹，都有自己的封面

把四个文件夹一起拖进 Tuck，选「从文件夹」，再点「读取」。街景照片会露出一角，报告会显示 PDF 首页，手记和提纲会显示各自的标题。下面四枚图标来自示例文件夹，已通过 macOS 系统接口写入并读回。

![照片、PDF、Markdown 和 Word 示例](./Covers.png)

想留一点隐私，可以只选山岚、文稿、录音或素色内页，再关掉「显示文件夹名」。单纯拖入文件夹时，Tuck 不会自动读取里面的文稿。

## 给一组项目挑同一种材质

磨砂玻璃能透出内页的颜色，牛皮纸和亚麻留着细小的纹理，亚克力有一道亮光，皮革沿着边缘压出缝线。选好颜色、渐变或符号后，按 **⌘S** 存成个人样式，下次按 **⌘L** 就能继续用。

![五种材质，从左至右依次为磨砂、牛皮纸、亚麻、亚克力和皮革](./Materials.png)

## 从预览到访达

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./Dark.png">
  <img src="./Light.png" width="100%" alt="Tuck 编辑器 · 从四个文件夹取材，预览用牛皮纸包裹的报告封面">
</picture>

1. 打开 [DMG 安装包](https://github.com/ByArsT/Tuck/releases/download/v0.4.2/Tuck-0.4.2-arm64.dmg)，将小猫图标拖到「应用程序」文件夹，复制完成后推出安装盘。
2. 打开 Tuck，拖入文件夹，或按 **⌘O** 多选。可以先试颜色，也可以用 **⌘K** 选择封面来源。预览下方能逐个检查结果。
3. 确认按钮上的数量，点「应用图标」或按 **⌘↩**。只想留一张透明 PNG，可以按 **⌘E** 导出 1024 × 1024 图像。

| 想做什么 | 在 Tuck 里怎么做 |
| --- | --- |
| 刚才的换色不合适 | **⌘Z** 撤销本次打开期间上一次成功的图标操作，整批一起撤销 |
| 想找回以前的图标 | 重新选中文件夹，按 **⌘R** 从本机备份还原 |
| 文件夹里的照片或文稿换了 | 选择「从文件夹 → 重新读取」，预览后再次应用 |
| 再看一遍小猫和纸飞机 | 点编辑器左上区域的问号，或选菜单「Tuck → 欢迎使用 Tuck」 |

### 本地处理，按需运行

Tuck 用 Swift、SwiftUI 和 AppKit 构建，无需账户，退出后没有常驻进程。封面是静态图片。文件夹经同步或分享时，其封面也可能被其他人看到。更多细节见[隐私与本地数据](./PRIVACY.md)。

**0.4.2 取消了连续换色时 0.9 秒的固定等待。** 在同一台 Mac 上，单个文件夹换色的处理时间中位数从 1.01 秒降到约 0.10 秒。访达显示新图标仍可能超过一秒，期间可能短暂看到默认的蓝色文件夹。详见[更新记录与性能实测](./CHANGELOG.md)。

---

本仓库提供应用安装包、说明和预览素材。Swift 源码未公开。请从 Releases 下载以 `.dmg` 结尾的安装包。

[使用许可](./LICENSE)　·　[设计参考与致谢](./THIRD_PARTY_NOTICES.md)　·　[报告问题](https://github.com/ByArsT/Tuck/issues)
