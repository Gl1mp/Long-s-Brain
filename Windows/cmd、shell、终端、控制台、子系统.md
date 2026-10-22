## 名词解释
### shell
shell是命令解释器，以下是一些常见的命令解释器：

|Shell|平台|一句话|
|---|---|---|
|bash|Linux/macOS|最通用，脚本首选|
|zsh|macOS/Linux|交互体验最好，插件多|
|sh / dash|Unix/Linux|最基础，系统脚本用|
|fish|跨平台|对新手最友好|
|cmd|Windows|老牌，兼容 DOS|
|PowerShell|Windows|现代，面向对象|
|Nu Shell|跨平台|最新潮，数据化管道|
这上面列举的shell其实就是命令本身，cmd.exe我们常说成cmd。
### 命令提示符
命令提示符**（Command Prompt）**是指Windows系统中的程序cmd.exe，是一种shell（命令解释器），也就是躲在后面真正干活的人。
### 终端
**终端（terminal）**：早期是物理设备，一台带键盘和屏幕的机器，连到主机上。后来变成软件模拟，叫“终端模拟器”，负责接收你的输入、显示 shell 的输出。更多历史参见[[../终端的历史|终端的历史]]。
### 控制台
**控制台（console）**：早期指主机旁边那台“主终端”，通常只有管理员能用。后来在 Windows 里，微软把“给程序用的标准输入输出窗口”这套机制叫 Console。
### 子系统
我们在Windows下运行一个应用的时候，常常会遇到一个问题：这个应用会不会弹出一个黑黑的窗口。**子系统**在 Windows 里指的是：**这个 exe 期望被系统怎么加载、怎么跑、有没有控制台窗口**。它写在 PE 文件头里，是链接时决定的，在运行时无法被修改。当我们在编译一个程序的时候，链接器需要知道我们是否需要控制台，取决于我们选择的是什么子系统。
## 子系统的两种参数
- `/SUBSYSTEM:CONSOLE` → 控制台子系统
    - 系统加载时自动分配一个控制台（conhost 黑框）
    - `main` 是入口
    - `cout`、`printf` 有地方输出
    - 典型：你写的 C++ 控制台程序
- `/SUBSYSTEM:WINDOWS` → Windows 子系统（GUI）
    - 系统**不**自动配控制台，不弹黑框
    - `WinMain` 是入口
    - 你自己创建窗口（Win32、MFC、WPF 那种）
    - 典型：记事本、画图这种窗口程序
## Windows中的Console
- 微软把这套东西命名为 **Console**（控制台）
- 提供窗口的进程叫 **conhost.exe**（Console Host，控制台宿主）
- 相关 API 叫 **Console API**（`AllocConsole`、`WriteConsole`）
- 链接器选项叫 `/SUBSYSTEM:CONSOLE`
## 当打开Windows中的cmd时发生的事
当我们提及cmd的时候，其实有两种意思：
1. cmd.exe：他是一种**shell**，负责解释命令
2. cmd窗口：也就是我们看到的黑乎乎的窗口，真名是**终端**
当我们在Win + R中输入cmd的时候，打开了cmd.exe和终端。
## 所以，黑乎乎窗口是咋打开的
其实这一切都是conhost.exe，他负责提供这个黑乎乎的窗口。假如说我们打开了cmd.exe，他是一个控制台程序，然后他就会去找conhost.exe让他帮我们开一下终端，并将cmd.exe作为shell。那么如果是我们的程序呢？当我们双击自己exe程序后，系统读 PE 头，发现子系统是 CONSOLE，那么系统启动 conhost.exe，分配控制台。接下来就会弹出黑框，与前者不同的是，背后是我们的exe程序而非shell。
##  新的终端：Windows Terminal
在 Windows Terminal 普及后，如果你把默认终端设成 Windows Terminal，那么：
- 双击 cmd.exe
- 系统不再启动 conhost 的窗口
- 而是让 **Windows Terminal** 接管，把 cmd 的输出显示在 WT 的标签页里
这时弹窗者从 conhost 变成了 Windows Terminal。但 cmd 仍然是那个 shell，没变。