# Aitra Privacy Policy

Last updated: 2026-11-30

[中文版本](#aitra-隐私说明)

Aitra is a browser extension that runs locally. It has no server of its own and no account system.

## What data it handles

- **The text you select on a web page.** It is read only when you click the translate button, press the shortcut or use the context menu, and only to translate it.
- **Settings and API keys.** Stored in the browser's `chrome.storage.local`, on this device only. They are not synced to other devices.
- **Translation cache.** Source text and its translation are stored on this device, up to 500 entries. You can clear them on the settings page.

## Where data is sent

- With the default Chrome built-in translation, the text is translated on your device by the browser's own model and is not sent to any server. (The first time a language pair is used, Chrome downloads the translation model from Google. The browser does this itself and the download does not include your selected text.)
- With any other translation service, the selected text and the matching API key are sent to the one service you chose in the settings:
  - DeepSeek: `api.deepseek.com`
  - OpenAI: `api.openai.com`
  - DeepL: `api.deepl.com` or `api-free.deepl.com`
  - Custom endpoint: the address you entered
- How those services store and use data is governed by their own privacy policies.

## What it does not do

- It does not collect browsing history or read page content you have not selected.
- It has no analytics, tracking or third-party scripts.
- It does not sell or transfer any data.
- It does not load remote code.

## Deleting data

Click "Clear cache" on the settings page to delete all cached translations. Uninstalling the extension deletes all settings, API keys and cache.

## Contact

Questions about this policy: open an issue at https://github.com/haoyu1zhang/aitra/issues

---

# Aitra 隐私说明

最后更新：2026-11-30

Aitra 是一个在本地运行的浏览器扩展，没有自己的服务器，也没有账号系统。

## 会处理哪些数据

- **你选中的网页文本**：只在你点击翻译按钮、按快捷键或使用右键菜单时读取，用来发起翻译。
- **设置和 API Key**：保存在浏览器的 `chrome.storage.local` 里，只在本机，不会同步到其他设备。
- **翻译缓存**：原文对应的译文保存在本机，最多 500 条，可以在设置页清理。

## 数据会发到哪里

- 使用默认的 Chrome 内置翻译时，文本在本机由浏览器自带的模型翻译，不会发送到任何服务器。（Chrome 第一次使用某对语言时会从 Google 下载翻译模型，这一步由浏览器完成，不包含你选中的文本。）
- 使用其他翻译服务时，选中的文本和对应的 API Key 会发送给你在设置里选择的那一个服务：
  - DeepSeek：`api.deepseek.com`
  - OpenAI：`api.openai.com`
  - DeepL：`api.deepl.com` 或 `api-free.deepl.com`
  - 自定义接口：你自己填写的地址
- 这些服务如何存储和使用数据，请查看它们各自的隐私政策。

## 不会做的事

- 不收集浏览记录，不读取你没有选中的页面内容。
- 没有统计、埋点或任何第三方分析脚本。
- 不出售、不转让任何数据。
- 不加载远程代码。

## 删除数据

在设置页点击“清理缓存”可以删除所有翻译缓存；卸载扩展会删除全部设置、API Key 和缓存。

## 联系方式

对本说明有疑问，可以在 https://github.com/haoyu1zhang/aitra/issues 提 issue。
