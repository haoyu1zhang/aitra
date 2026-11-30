# 发布前检查清单

## 构建

- [ ] `npm ci`
- [ ] `npm run compile` 没有类型错误
- [ ] `npm test` 全部通过
- [ ] `npm run build`，在 `chrome://extensions` 加载 `.output/chrome-mv3`
- [ ] `package.json` 里的 `version` 已更新（manifest 版本号从这里来）
- [ ] `npm run zip`，上传 `.output/aitra-<version>-chrome.zip`

## 手动验收

- [ ] 新安装后默认是 Chrome 内置翻译：在网页上随便点一下就开始后台下载模型，之后用快捷键也能直接出译文；设置页“下载模型”可用
- [ ] 关闭“自动下载模型”后，点击网页不会触发下载
- [ ] 浏览器不支持内置翻译时，卡片提示并能跳转设置页；切到 AI 接口但没配置时同样有提示
- [ ] 配置 DeepSeek 后在普通网页上能完成划词翻译
- [ ] 选中英文出现浮动按钮，点击后显示中文译文卡片
- [ ] `Alt+T` 和右键“翻译选中内容”都能触发
- [ ] 点卡片外部、按 Esc 都能关闭卡片
- [ ] 滚动页面时卡片跟随选区，选区滚出屏幕后卡片关闭
- [ ] 在设置页切换服务后，下一次翻译立即使用新服务
- [ ] 同一段文本第二次翻译，卡片上显示“缓存”
- [ ] 填错 Key、断网时，卡片显示可读的错误提示和“重试”按钮
- [ ] 在 input、textarea、contenteditable 里选中文本不出现按钮
- [ ] 设置页“测试连接”对 DeepSeek / DeepL 都能返回结果
- [ ] 自定义接口第一次保存时弹出域名授权，拒绝后有提示
- [ ] 控制台里没有打印选中的文本或 API Key

## Chrome 应用商店

商店要填的文字、截图和宣传图都在 [`store/`](../store/README.md)，按后台页面顺序整理好了。

- [ ] 确认没有远程代码、没有 `eval`：`grep -rn "eval(\|new Function" .output/chrome-mv3` 应当为空
- [ ] 界面有改动时重新截图，保持截图和当前版本一致
- [ ] 隐私政策（`PRIVACY.md`）和实际行为一致
