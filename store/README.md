# 商店上架材料

Chrome 应用商店和 Edge 加载项商店需要填写的内容都在这里，按后台的页面顺序排列。英文部分直接复制粘贴即可，审核人员看的是英文。

```
store/
  descriptions/<语言>.txt         详细描述，8 种语言，纯文本
  screenshots/en/1-5.png         1280×800，英文界面（默认语言用）
  screenshots/zh_CN/1-5.png      1280×800，中文界面
  store-icon-128.png             商店图标
  promo-small-440x280.png        小型宣传图（必填）
  promo-marquee-1400x560.png     顶部大图（可选）
```

## 上传

上传 `npm run zip` 生成的 `.output/aitra-<version>-chrome.zip`。

## 商品详情（Store listing）

| 字段 | 填什么 |
| --- | --- |
| 名称 | 自动读取 manifest：`Aitra` |
| 摘要 | 自动读取 `_locales/*/messages.json` 里的 `extDescription`，每种语言都在 132 字符以内 |
| 详细描述 | 在页面顶部切换语言，分别粘贴 `descriptions/` 里对应的文件。en、zh_CN、es、fr、it、de、ja、ko 各一份 |
| 类别 | Productivity → Tools |
| 语言 | English（默认） |
| 商店图标 | `store-icon-128.png`：128×128，图案 96×96，四周各留 16px 透明边，符合商店图标规范 |
| 截图 | 默认（English）上传 `screenshots/en/` 的 5 张；切换到“中文（中国）”上传 `screenshots/zh_CN/` 的 5 张。其他语言没有单独上传截图时会显示英文那组 |
| 小型宣传图 | `promo-small-440x280.png`（不能按语言区分） |
| 顶部大图 | `promo-marquee-1400x560.png`（可选） |
| 官方网址 | 不填 |
| 首页网址 | `https://github.com/haoyu1zhang/aitra` |
| 支持网址 | `https://github.com/haoyu1zhang/aitra/issues` |

截图内容：1 译文卡片，2 选中文字后的浮动按钮，3 默认的 Chrome 内置翻译设置，4 AI 接口管理，5 工具栏弹窗。截图里的译文是真实界面渲染的，接口返回内容是本地模拟的，所以耗时数字只是示意。

## 隐私权（Privacy practices）

### 单一用途说明

```
Aitra translates text that the user selects on a web page and shows the translation next to the selection.
```

### 权限理由

**storage**
```
Stores the user's settings, the API keys they enter for their chosen translation service, and a local cache of recent translations. Nothing is synced or sent to us.
```

**contextMenus**
```
Adds a "Translate selection" item to the right-click menu so the user can translate selected text without using the floating button.
```

**主机权限（Host permissions，包括内容脚本的 `<all_urls>` 和四个接口域名）**
```
The content script runs on all pages because the user can select text on any page; it shows the translate button and the translation card there, and reads the selection only when the user asks for a translation. It does not read or collect anything else from the page.

api.deepseek.com, api.openai.com, api.deepl.com and api-free.deepl.com are the translation APIs the user can choose in the settings. The background service worker calls only the one the user selected, using the user's own API key.

Optional host permissions (https://*/* and http://*/*) are never requested at install. They are requested one origin at a time, only when the user adds a custom OpenAI-compatible endpoint, so the extension can reach that endpoint.
```

### 远程代码

选 **No, I am not using remote code**。理由可留空，或填：
```
All JavaScript is bundled in the package. The extension makes API requests that return JSON or text only, and never loads or evaluates code from the network.
```

### 数据使用

勾选：

- **Website content**：用户选中的文字会发送给用户自己选择的翻译服务（使用 Chrome 内置翻译时不会离开本机）。
- **Authentication information**：用户填写的 API Key 会随请求发送给对应的服务。这一项严格来说可以不勾，因为 Key 是用户自己的、只发给用户选的服务，但勾上更稳妥，不容易被认定为漏报。

其他类别都不勾。

然后勾选下面三项声明：

- I do not sell or transfer user data to third parties, outside of the approved use cases
- I do not use or transfer user data for purposes that are unrelated to my item's single purpose
- I do not use or transfer user data to determine creditworthiness or for lending purposes

### 隐私权政策网址

```
https://github.com/haoyu1zhang/aitra/blob/main/PRIVACY.md
```

## 给审核人员的说明（Test instructions）

```
No account or API key is needed to test. The default service is Chrome's built-in Translator API (desktop Chrome 138+). Open any web page, click once anywhere so Chrome can start downloading the language model, then select a sentence and click the small button next to it, or press Alt+T. The translation appears in a card next to the selection.

The AI API and DeepL options require the user's own API key and are optional.
```

## 分发（Distribution）

- 付费：免费
- 公开范围：Public
- 地区：所有地区

## 账号准备

- Chrome 开发者账号需要一次性支付 5 美元注册费，并开启两步验证（发布前强制要求）。
- 在开发者账号设置里填写并验证联系邮箱，否则无法提交。
- 首次提交审核一般需要几天；扩展在所有网页运行内容脚本，审核可能更久一些。

## Edge 加载项商店

在 Partner Center 注册（免费），流程和 Chrome 基本相同：

- 上传同一个 zip。
- 描述直接用 `descriptions/` 里的内容，Edge 要求至少 250 个字符，都满足。
- 截图同样用 1280×800 的这几张；小型宣传图可选。
- 隐私政策网址同上。
- “Notes for certification” 粘贴上面的审核说明，把 “desktop Chrome 138+” 改成 “Microsoft Edge 148+”。
