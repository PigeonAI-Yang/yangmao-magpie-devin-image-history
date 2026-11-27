# 羊毛团 · Magpie Devin 图片缓存

适用于通过 Magpie 在本机使用 Devin SWE‑2 的 Windows 用户。长对话里的历史图可以存进本地缓存，当前批次和最新两张图继续随请求发送，从而减少反复上传大图。项目由[羊毛团](https://ymtuan.live/)维护，基于 [magpie-community 的 Devin 插件](https://github.com/magpie-community/plugins/tree/main/packages/devin)，保留 MIT 许可和原作者署名。

缓存满时，插件先检查能否安全清理。它优先清理七天以前、且当前请求没有引用的缓存副本。空间仍不够时，能放进 Devin 请求的旧图继续发送。超过 10 MiB 转发上限时，放不进缓存的旧图用文字提示替代，当前图继续按原图发送。

## 安装

1. 下载并解压 [GitHub 发布版](https://github.com/PigeonAI-Yang/yangmao-magpie-devin-image-history/releases/latest)，保存到长期存放插件的目录。在 PowerShell 中进入解压后的目录。
2. 编辑目录里的 image-history.json。把 enabled 改成 true，把 cache_dir 填成当前电脑上 Magpie 和聊天客户端都能访问的绝对路径，例如 D:/MagpieCache/devin-image-history。默认配置为 1 GiB。缓存路径会出现在发给模型的图片引用里。
3. 用 Magpie 安装当前目录。如果 Devin 已由另一个插件提供，在 Magpie 的插件设置里选择这个插件提供 Devin，再确认原有账号可用。

~~~powershell
magpie plugin add (Get-Location).Path
magpie plugin list
~~~

缓存中的原图可以通过对话里的路径按需打开。清理只作用于这个插件的缓存目录。仅在聊天客户端与 Magpie 共用这台电脑、能读取同一缓存路径时启用。

## 验证

~~~powershell
node --test image-history.test.mjs
~~~

## 羊毛团开源项目

[项目总览与源码入口](https://github.com/PigeonAI-Yang/yangmao-skill/blob/main/OPEN-SOURCE.md) · [羊毛团官网](https://ymtuan.live/)

- 内容工具与 Skills：[免费 AI 额度 Skill](https://github.com/PigeonAI-Yang/yangmao-skill) · [X 长文写作 Skill](https://github.com/PigeonAI-Yang/x-article-creator) · [发布助手](https://github.com/PigeonAI-Yang/yangmao-publisher)
- Magpie 插件：[Codex 图片瘦身](https://github.com/PigeonAI-Yang/yangmao-magpie-image-slim) · **Devin 图片缓存**
