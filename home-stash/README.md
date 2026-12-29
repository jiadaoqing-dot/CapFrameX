# 猫收着

家中物品收纳本。纯静态网页，没有依赖、账号或服务器；数据和照片存在本机的 IndexedDB。与本仓库的 CapFrameX 无关，只是放在同一个分支里。

- `js/logic.js` 规则：单价、分享文字拆解、用完日期推算、备份检查（无界面，可单独测试）
- `js/db.js` 存储，`js/app.js` 界面，`js/demo.js` 示例，`js/art.js` 手绘线稿（由 `tools/art` 生成）
- 改动后运行 `python3 tools/build.py`，更新离线文件清单 `sw.js`
- 测试：`node --test tests/logic.test.js`，`node tests/e2e.js`（需要 Playwright）
- 本地打开：`python3 -m http.server`。离线使用需要 https 或 localhost
- 打包 APK：把整个文件夹作为 Capacitor 的 `webDir`。导出、系统通知、桌面图标切换要换成原生插件

标题字体：小赖字体，SIL OFL 1.1（`fonts/LICENSE-OFL.txt`）。示例照片是为本 app 渲染的，不含任何品牌。
