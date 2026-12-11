# HTML 打包机（HTML转EXE）

把 HTML5 游戏（index.html + css + js 三件套，或整个目录）打包成**独立可运行的 Electron 桌面程序**。
图形界面 + 命令行两种用法，零 Node / 零 npm / 零 Python 依赖。

## 思路

```
你的 HTML 目录  --压缩-->  game.zip  --塞进-->  resources\app\
                                                ├─ main.js      启动器（本工具内嵌的模板生成）
                                                ├─ game.zip     游戏本体
                                                └─ package.json
Electron 运行库（Chromium 外壳） --整目录复制-->  产物目录
electron 主程序  --改名-->  <游戏名>.exe   --rcedit-->  换图标 + 写版本信息
```

首次运行 `<游戏名>.exe` 时：

1. 把 `resources\app\game.zip` 解压到 `%LOCALAPPDATA%\<游戏名>\www`
2. 开一个无菜单的 Chromium 窗口，用 **`file://`** 直接加载 `www\<入口>`

默认就是这种**纯本地文件模式**，不监听任何端口、不碰网络。为了让 `file://` 下的
`fetch()` / `XMLHttpRequest` 仍能读同目录的文件，启动器把渲染进程的 `webSecurity` 关了
（本地单机游戏无所谓，反正没有远程内容）。

如果你打包时勾了「走本地服务器」，才会改成起一个**只监听 127.0.0.1** 的 HTTP 服务、
用 `http://127.0.0.1:<随机端口>/<入口>` 加载，并保持 Chromium 默认的安全策略。
什么时候需要它：项目里有 Web Worker、`type="module"` 脚本，或者你不想关同源策略时。

## Electron 模板从哪来

打包需要一个**完整的 Electron 发行版目录**（不是 npm 包，是解压后能直接跑的那种）：

- 官方 zip：`electron-vXX.X.X-win32-x64.zip`，解压出来就有 `electron.exe` + `locales\` + `resources\`
- 本机缓存里就有：`%LOCALAPPDATA%\electron\Cache\<hash>\electron-vXX.X.X-win32-x64.zip`
  （装过 electron-builder 的机器都会有）。解压到一个空目录，模板路径指过去即可。
- 已经给你放好了：`HTML5游戏打包机\Electron43`（Electron 43.3.0，347MB），默认就指向它
- 想要 exe 图标的话，把 `rcedit-x64.exe` 放在**打包机同目录**或模板的
  `resources\app\embedded\toolchain\node_modules\rcedit\bin\` 下，没有就跳过打图标、不影响运行

### 搬家 / 便携

**整个文件夹可以随便挪**（改名、换盘、拷到别的机器都行）：

- 模板查找顺序：打包机自己目录的子文件夹 → 自己目录 → 桌面的子文件夹
- 配置里存的是相对路径（`.\Electron43`），用的时候才展开成绝对路径，所以不受工作目录影响
- 建议摆法：把 Electron 目录放在打包机旁边，例如

  ```
  HTML转EXE\
  ├─ HTMLtoEXE.exe
  ├─ html_main.js
  ├─ rcedit-x64.exe        （可选，打图标用）
  └─ Electron43\           （Electron 发行版）
  ```

## 用法（图形）

1. 双击 `HTMLtoEXE.exe`
2. **Electron 模板**：指向一份完整的 Electron 发行版目录。默认自动读上次用的（首次会扫桌面），
   本机已备好 `Electron43`。判定标准：根目录有 ≥50MB 的 exe + `locales\` + `resources\`；
   缺哪样，报错会直接写出来。
3. **输出目录**：默认留空，必须自己选一个；每个项目会在它下面建一个同名子目录
4. 【添加目录】选 HTML 项目文件夹（一个目录 = 一个游戏，可加多个批量打）；【添加 html】选 html 文件则自动取其所在目录
5. **入口**：留空即可，自动探测目录里的 `.html`（不要求叫 `index.html`）。
   规则：层级越浅越优先 → 同层按常见名字加权（`index` > `main` > `game` > `start` > `play` > `home` >
   `default` > `首页` / `开始` / `游戏` > 其它）→ 再取体积大的。多个候选时日志会写明选了哪个；
   想指定就填相对路径（可以是子目录，如 `dist/game.html`）。**目录里一个 html 都没有会直接判失败**，
   不会打出一个必然白屏的产物。
6. **加载方式**（二选一）：
   - **本地文件协议 `file://`**（默认）：不开任何端口，纯本地读取。启动器会关掉渲染进程的同源策略，
     所以 `fetch` / `XMLHttpRequest` 照样能读同目录文件。
   - **本地服务器 `127.0.0.1`**：起一个只监听本机的随机端口 HTTP 服务再加载，保持 Chromium 默认安全策略。
     需要 Web Worker、`<script type="module">`，或不想关同源策略时选这个。
7. 其它选项：
   - 精简 locales（默认开，只留 zh-CN / en-US，省约 46MB）
   - 启动即全屏 / 带窗口边框 / 允许 F12 调试
8. 【开始打包】→ 进度条 + 日志

## 用法（命令行）

```
HTMLtoEXE.exe --cli <项目目录> <输出目录> [模板目录] [入口] [宽x高] [图标] [开关]
```

入口留空则自动探测 `*.html`；模板目录留空则用默认探测结果。
开关：`--server`（改用 127.0.0.1 本地服务器，默认是纯文件模式） `--no-trim` `--full` `--no-frame` `--no-dev`

例（最简，全部走默认）：

```
HTMLtoEXE.exe --cli "D:\games\我的游戏" "D:\out"
```

例（指定模板、尺寸、图标）：

```
HTMLtoEXE.exe --cli "D:\games\我的游戏" "D:\out" "C:\Users\你\Desktop\HTML5游戏打包机\Electron43" "" 1280x720 icon.ico
```

## 产物说明

- 体积约 **320MB**（精简 locales）～ **368MB**（全量）。这是"独立运行"的代价：Chromium 整个打进去了。
  想要几十 KB 的轻量方案，就别带运行库，直接调用系统 Edge/Chrome 的 `--app` 模式。
- 游戏文件在 exe 里面（`resources\app\game.zip`），**解压后落在 `%LOCALAPPDATA%\<游戏名>\www`**。
  改完 zip 重新打包，因为 stamp 变了会自动重新解压；想手动换素材，直接改 www 里的文件也行。
- 存档、localStorage、IndexedDB 都在 `%LOCALAPPDATA%\<游戏名>` 下，卸载删这个目录即可干净。
- 双击第二次会聚焦已有窗口（单实例锁），不会开出两个游戏。
- 窗口标题用打包时给的名字，不会被页面 `<title>` 顶掉；F11 全屏、F12 调试（若允许）。

## 注意

- 换图标用 `rcedit`（模板目录里自带，找不到会跳过并在日志里提示）。改 exe 会让 Electron
  原有的数字签名失效——不影响运行，但 SmartScreen 可能提示"未知发布者"。
- 目标机不需要装 Node / .NET / 浏览器，但要 64 位 Windows 10/11（Electron 新版不支持 Win7）。
- 本工具自身是 csc 编译的 WinForms 程序，重编译：

```
csc /target:winexe /out:HTMLtoEXE.exe /win32icon:app.ico /resource:app.ico,app.ico /resource:html_main.js,html_main.js /r:System.dll /r:System.Drawing.dll /r:System.Windows.Forms.dll /r:System.IO.Compression.dll /r:System.IO.Compression.FileSystem.dll HtmlPack.cs
```

  源码存成 UTF-8 **带 BOM**，否则中文界面会变乱码。

## 文件

| 文件            | 说明                      |
| ------------- | ----------------------- |
| HTMLtoEXE.exe | 打包机本体（已内嵌 html_main.js） |
| HtmlPack.cs   | 打包机源码（GUI + 命令行 + 打包核心） |
| html_main.js  | 生成给每个游戏的 Electron 启动器模板 |
| app.ico       | 打包机自己的图标                |

## 排错

- **双击产物秒退、没有任何窗口和报错**：99% 是环境变量 `ELECTRON_RUN_AS_NODE=1` 在作怪（某些终端、
  IDE、脚本工具会把它带进环境）。这时 Electron 会把自己当成纯 Node 跑，直接退出。
  验证方法：`html2exe.exe --version` 若输出的是 Node 版本号（如 `v24.20.0`）而不是 Electron 版本，
  就是这个原因。`set ELECTRON_RUN_AS_NODE=` 或换个资源管理器窗口双击即可。
- **窗口尺寸是逻辑像素（DIP）**，不是物理像素。填 `1280x720` 在 200% 缩放的屏上实际是 2560x1440 物理像素。
- **游戏白屏 / 资源加载失败**：纯文件模式下 `fetch`/XHR 已经能读本地文件（启动器关掉了同源策略），
  但 **Web Worker 和 `<script type="module">`** 在 `file://` 下仍可能被拦。勾上「走本地服务器」重打即可。
- **想换素材**：直接改 `%LOCALAPPDATA%\<游戏名>\www\` 里的文件即可生效（除非重新打包，
  那时 stamp 变了会自动重新解压覆盖）。

## 许可

MIT。
<img width="2208" height="1280" alt="1c9a34c8deda7ebe2c58dff7cbc553af" src="https://github.com/user-attachments/assets/45bd2fe9-e7ea-4ad6-adbd-1f85ddc3d71e" />
<img width="2214" height="1280" alt="4ce884debb1b70b93225fd4e96d3025e" src="https://github.com/user-attachments/assets/2efdd3ac-2e84-48fc-97ee-0a0fcb8ce2ed" />
