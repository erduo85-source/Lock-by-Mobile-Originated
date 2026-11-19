# 账号中心与上行短信验证原型

浏览器端：[打开原型](https://erduo85-source.github.io/Lock-by-Mobile-Originated/?page=security&home=1)；包内端：[WebView](https://erduo85-source.github.io/Lock-by-Mobile-Originated/webview.html?home=1)。

## 演示步骤

1. 打开浏览器原型，进入安全管理，点击游戏冻结的“管理”。
2. 用手机扫描二维码，进入同站的短信中转页（不要求同Wi-Fi）。
3. 点击“打开短信”，尝试预填接收号码15253509728和随机6位数字。
4. 核对后自行点击发送，再回电脑点“我已发送”继续模拟冻结。

二维码演示有效期10分钟，过期后在电脑上刷新。中转页不会自动唤起或发送短信，只在点击按钮后调用SMS链接。微信若拦截，请通过微信菜单在系统浏览器打开；预填失败可复制号码和内容。iOS预填与各扫码工具兼容性需要真机验证。

右上角可模拟验证成功、未收到短信或过期。本站是静态原型，没有短信回执服务，“我已发送”不代表真实验证成功；冻结状态也仅保存在演示浏览器中。固定测试号码由原型所有者提供，页面不采集短信或发送记录。

## 文件

- index.html：浏览器完整原型，资源内嵌。
- webview.html：游戏内WebView原型，资源内嵌。
- sms-send.html：手机中转页。
- .nojekyll：以静态文件直接发布。

GitHub Pages配置为main分支的根目录。二维码路径相对于当前目录生成，支持仓库子路径。

## 第三方代码

二维码生成器：qrcode-generator 1.4.4，Copyright (c) Kazuhiko Arase，MIT许可证，原始版权头保留于HTML脚本；完整许可见THIRD-PARTY-NOTICES.txt。
