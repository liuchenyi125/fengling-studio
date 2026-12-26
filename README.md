# 风聆Studio（风铃Studio / 風鈴Studio · Fengling Studio）官网与下载说明

**[风聆Studio官网（gnmusic.cn）](https://gnmusic.cn/)**

风聆Studio 是给 Suno 用户用的电脑端上传与歌词工具，有 Mac 版和 Windows 版。常有人写成「风铃Studio」或繁体「風鈴Studio」，正确写法是「风聆Studio」，简称「风聆」。这个仓库放的是风聆Studio 的公开说明文档：安装、激活、常见问题的索引。软件本身不在这里开源，安装包请只从官网下载。

> 风聆Studio 是独立的第三方工具，与 Suno 官方没有隶属或授权关系。请只处理你有权使用的内容。

[繁體中文介紹](https://gnmusic.cn/zh-hant/) · [English overview](https://gnmusic.cn/en/)

## 下载

| 平台 | 版本 | 下载 |
|---|---|---|
| Mac · Apple 芯片（M1/M2/M3/M4 及以后） | v3.0.3 · DMG | [官网下载页](https://gnmusic.cn/download/) |
| Mac · Intel 芯片 | v3.0.3 · DMG | [官网下载页](https://gnmusic.cn/download/) |
| Windows 10 / 11（64 位） | v5.0.3 · EXE | [官网下载页](https://gnmusic.cn/download/) |

### 怎样核对风聆Studio 安装包？

1. 从上表打开官网，按系统和芯片选安装包。当前安装包由 `dl.gnmusic.cn` 提供。若从旧教程或网盘拿到了文件，先别运行。
2. 打开[风聆Studio 下载页的安装包核对表](https://gnmusic.cn/download/#verify)，展开「怎样核对风聆Studio安装包？」。先看版本和芯片，再对照文件大小和 SHA-256。不要拿旧版本与新版的校验值比较。
3. Mac 用户可以在「终端」输入 `shasum -a 256`，留一个空格，把 DMG 拖进去后按回车。Windows 用户可以在 PowerShell 输入 `Get-FileHash -Algorithm SHA256 -LiteralPath`，留一个空格，接上带引号的 EXE 完整路径后按回车。
4. 将结果中的 64 位十六进制字符与核对表逐位比较，字母大小写不影响结果。如果不一致，停止安装，回到官网下载对应版本。

[官网和安装包核对方法](https://gnmusic.cn/help/fengling-official-site/) · [Mac 更新记录](https://gnmusic.cn/updates/)

## 安装（Mac）

1. **查芯片**：苹果菜单 →「关于本机」，看「芯片」或「处理器」一行。显示 Apple M 系列选 Apple 芯片版，显示 Intel 选 Intel 芯片版。
2. **下载**：在 [官网下载页](https://gnmusic.cn/download/) 下载对应的 DMG，等文件完整下完再打开。
3. **安装**：双击 DMG 里的「风聆Studio」，点「自动安装并打开风聆Studio」。不需要把图标拖进「应用程序」。要求 macOS 11 及以上。
4. **激活**：首次打开输入卡密（也就是激活码），看到激活成功和有效期后再继续。
5. **连接 Suno**：按软件提示登录自己的账号。如果 Mac 版提示安装 Chrome 扩展，先看[登录助手安装说明](https://gnmusic.cn/extension/#install)。浏览器已经登录，客户端还在等待时，按[连接排查步骤](https://gnmusic.cn/extension/#troubleshooting)核对当前浏览器和客户端。

完整步骤和截图见 [安装与使用指南](https://gnmusic.cn/guide/)，也可以看 [视频教程](https://gnmusic.cn/tutorial/)。

## 安装（Windows）

1. **下载**：在 [官网下载页](https://gnmusic.cn/download/) 下载 Windows 版 EXE，适用于 Windows 10、Windows 11（64 位），请勿在 Mac 上安装。
2. **安装**：双击运行，只为当前用户安装，不需要管理员权限。如遇系统拦截，先停止安装，核对文件来源和校验值。仍有疑问时请联系原获取渠道。
3. **从旧版升级**：打开新版后点「继承旧版卡密」即可沿用原来的卡密，点「导入旧版上传历史」可以带回上传记录。

## 常见问题

**安装和激活**
- [风聆Studio官网是哪个、安装包怎么核对](https://gnmusic.cn/help/fengling-official-site/)
- [Mac 提示「无法打开」「已损坏」怎么办](https://gnmusic.cn/help/fengling-mac-cannot-open/)
- [卡密（激活码）激活失败怎么办](https://gnmusic.cn/help/fengling-activation-failed/)
- [按出错阶段排查](https://gnmusic.cn/troubleshooting/)

**Suno 上传**
- [Suno 助手是什么：上传助手、登录助手、歌词助手各管什么](https://gnmusic.cn/help/suno-assistant/)
- [Suno 上传音频失败、上传不上去](https://gnmusic.cn/help/suno-upload-failed/)
- [提示与现有的艺术作品相匹配](https://gnmusic.cn/help/suno-audio-matches-existing-work/)
- [上传音频的时长和格式限制](https://gnmusic.cn/help/suno-upload-audio-limits/)
- [Suno 上传工具、上传器、上传助手是什么，和网页上传差在哪](https://gnmusic.cn/help/suno-uploader/)
- [上传音频做伴奏：能不能只编曲、不改旋律](https://gnmusic.cn/help/suno-upload-as-accompaniment/)

**歌词与版权**
- [Suno 歌词格式怎么写（结构标签）](https://gnmusic.cn/help/suno-lyrics-format/)
- [中文歌发音不准、多音字唱错](https://gnmusic.cn/help/suno-chinese-pronunciation/)
- [提示歌词包含版权内容](https://gnmusic.cn/help/suno-lyrics-copyright/)
- [Suno 可以商用吗、版权归谁](https://gnmusic.cn/help/suno-commercial-use/)
- [Suno 歌词怎么转拼音](https://gnmusic.cn/help/suno-lyrics-pinyin/)
- [Suno 可以改歌词保留曲吗](https://gnmusic.cn/help/suno-edit-lyrics/)

**Suno 入门**
- [Suno 官网哪个是真的、官方入口在哪](https://gnmusic.cn/help/suno-official-site/)
- [Suno 免费版和付费版有什么区别](https://gnmusic.cn/help/suno-free-vs-paid/)
- [Suno 怎么用自己的声音唱歌（Voices）](https://gnmusic.cn/help/suno-voices/)
- [Suno 怎么指定男声还是女声（Vocal Gender）](https://gnmusic.cn/help/suno-vocal-gender/)
- [Suno 怎么去掉不想要的乐器（Exclude 排除）](https://gnmusic.cn/help/suno-exclude/)
- [Suno v6、v6-wild、v6-mini 有什么区别，Max Mode 是什么](https://gnmusic.cn/help/suno-v6-models/)
- [Suno 积分怎么算、什么时候刷新](https://gnmusic.cn/help/suno-credits/)
- [Suno 一首歌最长能生成多久，Extend 续写怎么加长](https://gnmusic.cn/help/suno-extend/)

全部文章见 [帮助中心](https://gnmusic.cn/help/)，更多问答见 [FAQ](https://gnmusic.cn/faq/)。

## 不要混淆

- 风聆Studio 和 FL Studio（编曲软件）不是同一个产品。
- 风聆Studio 和漫步者「风聆」助听器不是同一个产品。
- 「风铃Studio」「風鈴Studio」是常见的错写，指的就是风聆Studio，官网同样是 gnmusic.cn。
- 风聆Studio 只有 Mac 版和 Windows 版电脑客户端，没有手机版，也没有在线网页版。
- 风聆Studio 没有官方的破解版、激活工具、序列号或激活密钥，激活只用卡密；来路不明的安装包请不要装。

## 联系

- 官网：[https://gnmusic.cn/](https://gnmusic.cn/)
- 关于我们：[gnmusic.cn/about](https://gnmusic.cn/about/)
- 隐私政策：[gnmusic.cn/privacy](https://gnmusic.cn/privacy/)

运营方：上海波拉东文化传媒有限公司

---

## English

**Fengling Studio** is a desktop tool for Suno users (macOS and Windows) for uploading audio and working with lyrics. This repository only holds public documentation. Use the [official download page](https://gnmusic.cn/download/) to select your operating system and chip. Before opening the installer, compare its size and SHA-256 hash with the [published values for that build](https://gnmusic.cn/download/#verify).

Fengling Studio is an independent third-party tool and is not affiliated with or endorsed by Suno.
