# 领卖助手 V3.1.3 · GitHub 明文账号授权版

## 安装
1. 解压 ZIP，打开 Chrome 的 `chrome://extensions/`。
2. 开启开发者模式，选择“加载已解压的扩展程序”，选中包含 `manifest.json` 的文件夹。
3. 如果此前安装过旧版解压扩展，先备份原文件夹，再用新版文件覆盖原文件夹并在扩展管理页点击“重新加载”。不要先卸载旧扩展，以免丢失本地店铺配置。
4. 打开插件，使用 GitHub `accounts.json` 中启用的账号密码登录。商品页或 Seller 页面已打开时，刷新页面以加载插件控件。
5. 工作台左下角可退出登录。登录最长 12 小时；关闭浏览器后会话结束。

## 在 GitHub 直接管理账号
仓库：https://github.com/szj666i/Account-Password
配置文件：https://github.com/szj666i/Account-Password/edit/main/accounts.json

直接在 GitHub 编辑 `accounts.json`，不需要本地账号管理器，不需要生成哈希。格式如下：

```json
{
  "version": 1,
  "accounts": [
    { "username": "admin", "password": "在这里填写明文密码", "enabled": true },
    { "username": "operator01", "password": "另一个明文密码", "enabled": true },
    { "username": "olduser", "password": "停用账号也保留记录", "enabled": false }
  ]
}
```

规则：
- `username` 必须唯一，长度不超过 100 个字符。
- `password` 为明文，长度 8–256 个字符，不允许换行。
- `enabled` 为 `true` 时允许登录，设为 `false` 即停用。
- 修改完成后点击 GitHub 的 **Commit changes**。
- 插件约每分钟重新读取配置。账号停用或密码更改后，已登录会话会在下一次成功校验时失效；GitHub 缓存或网络延迟可能使生效稍有延后。

## 重要安全说明
- 当前仓库如果保持 Public，任何人都能查看、复制 `accounts.json` 中的明文账号密码，并可能登录插件。若账号只供内部人员使用，应先在 GitHub 仓库 Settings → General → Change repository visibility 中将仓库改为 **Private**，并确保实际使用插件的浏览器账号具有访问权限。注意：Private 仓库不能通过当前匿名 `raw.githubusercontent.com` 读取方式工作；届时需要改为安全的服务端授权接口或其他经过授权的读取方案。
- 不要把其他网站、邮箱或平台的密码复用到这里。发现密码泄露后应立即修改。
- 插件只在扩展后台读取 GitHub 配置；本地会话存储只保留账号名、配置指纹和过期时间，不保存明文密码。
- 这是浏览器端授权门禁，不是不可破解的服务端 DRM。能控制浏览器配置文件或修改扩展源码的人仍可能绕过本地限制。若用于商业授权分发，应改用独立后端鉴权。
- 退出登录无法撤回已经发出的 Ozon 请求；待执行任务保留，并在重新登录后继续。
