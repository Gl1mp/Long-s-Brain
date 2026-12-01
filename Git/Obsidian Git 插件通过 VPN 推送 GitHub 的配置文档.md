## 一、问题现象

Obsidian 中安装了 Git 插件，系统 VPN 已开启，浏览器能正常访问 GitHub，但在 Obsidian 里执行 `Git: Push` 时无法上传到 GitHub。
## 二、原因分析
Obsidian Git 插件本身**不处理网络**，它只是一个“遥控器”，负责触发 `commit`、`push`、`pull` 等动作，真正执行网络连接的是系统里安装的 **Git 程序**。
问题出在：**Git 命令行默认不读取系统 VPN 的代理设置**，它走的是“裸”网络。所以即使 VPN 开着、浏览器能上 GitHub，`git push` 依然可能连不上。
因此，网络层面的问题必须在 **Git 这一层**解决，插件里并没有填写代理地址的选项，也不需要在插件里设置。
## 三、解决方案
### 方案一：给 Git 单独设置代理（推荐，最直接）
**步骤 1：确认 VPN 的本地代理端口**
- **Windows**：设置 → 网络和 Internet → 代理，查看地址和端口（常见如 `127.0.0.1:7890`）
- **macOS**：系统设置 → 网络 → 代理，查看端口
**步骤 2：在终端中为 Git 配置代理**
打开终端（CMD / PowerShell / Terminal），执行以下命令，把 `7890` 换成你实际的端口号：
```bash
git config --global http.proxy http://127.0.0.1:7890
git config --global https.proxy http://127.0.0.1:7890
```
**步骤 3：在 Obsidian 中重新执行 `Git: Push`**
配置完成后，Obsidian Git 插件下次推送时会自动沿用 Git 已设好的代理，无需再动插件。
**如果之前设置过代理但失效了**，先清除再重新设置：
```bash
git config --global --unset http.proxy
git config --global --unset https.proxy
```
> **注意**：有些 VPN 软件会自动向 Git 写入代理配置，如果设置后过一阵又不行了，可能需要关闭 VPN 的「自动配置命令行工具代理」选项。
### 方案二：改用 SSH 协议（更稳定，绕过 HTTPS 代理问题）
GitHub 支持通过 **443 端口**走 SSH，这个端口和 HTTPS 一样，不容易被网络环境干扰。
**步骤 1：测试 443 端口 SSH 是否可用**
```bash
ssh -T -p 443 git@ssh.github.com
```
看到包含你用户名的成功提示即表示可用。
**步骤 2：配置 SSH 配置文件**
找到 `~/.ssh/config`（Windows 在 `C:\Users\你的用户名\.ssh\config`），没有就新建，写入：
```
Host github.com
Hostname ssh.github.com
Port 443
```
**步骤 3：把仓库的远程地址改为 SSH 格式**
进入笔记库文件夹，在终端执行：
```bash
git remote set-url origin git@github.com:你的用户名/你的仓库名.git
```
这样 Git 就会走 443 端口的 SSH，不再受 HTTPS 代理配置的困扰。
### 方案三：检查 HTTPS 认证方式
如果继续用 HTTPS，注意 GitHub 早已不支持密码推送。在 Obsidian Git 插件提示输入密码时，需要填入 **Personal Access Token**，而不是 GitHub 登录密码。在 GitHub 的 Settings → Developer settings → Personal access tokens 中生成，勾选 `repo` 权限即可。
## 四、为什么方案一有效
1. **Git 命令行默认不走系统 VPN**：系统 VPN 通常只接管浏览器等应用的流量，Git 不会自动读取系统代理设置。
2. **手动告诉 Git 代理在哪里**：`git config --global http.proxy ...` 明确告诉 Git 所有 HTTPS 请求先发给本机端口，VPN 在该端口监听并帮 Git 转发，Git 的流量就“搭上”了 VPN 的通道。
3. **Obsidian Git 插件只是调用 Git**：插件执行 `push` 时调用的就是系统里那个已配好代理的 Git，所以终端配置一次，插件自动生效。
简单说：**VPN 开了，但 Git 不知道；手动把 Git 指到了 VPN 门口，它就进去了。**
## 五、方案选择建议

| 场景 | 推荐方案 |
|------|----------|
| 想最快解决 | 方案一（给 Git 设代理） |
| VPN 经常切换节点、代理端口变动 | 方案二（SSH 443 端口，一劳永逸） |
| 推送时提示认证失败 | 方案三（使用 Personal Access Token） |
