# Antigravity 插件与自定义启动参数

> 适用于 AI URL Router `0.2.1-beta.21` 及之后的版本。

从「总览 → 桌面软件 → 启动 Antigravity」启动时，AI URL Router 会给 Antigravity：

- `--proxy-server=http://127.0.0.1:17899` 及代理环境变量（住宅链路）；
- **默认** `--remote-debugging-port=0`：只在本机回环开一个随机调试端口，并把端口写到
  `%APPDATA%\Antigravity\DevToolsActivePort`。通过 CDP 注入界面的插件（例如
  **Obsidian Prism**）靠它挂载，所以从本应用启动时不需要改快捷方式，Prism 可以直接工作。

用 VS Code 扩展市场装进 Antigravity 的普通扩展（语言包、LSP、主题等）跟随 Antigravity
进程，**不需要**下面这份配置。只有需要**额外命令行开关或环境变量**的插件才需要自定义。

## UI 入口

「总览 → 桌面软件 → 启动 Antigravity」下方有一行 **Antigravity 插件扩展（CDP 调试端口）**：

- 开关默认开启：启动 Antigravity 会带 `--remote-debugging-port=0`（带插件扩展启动，Obsidian Prism 直接用）；
- 关掉开关：启动时不带该参数（等价于 `noCdp: true`，Prism 等 CDP 插件会失效）；
- **插件扩展说明**：打开这份文档；
- **编辑扩展配置**：打开 `data\antigravity-launch.json`（没有会自动创建模板），填 `extraArgs` / `extraEnv` 保存即可。

如果系统环境变量里设了 `ANTIGRAVITY_NO_CDP=1`，它会强制关闭 CDP：开关显示「已关闭（环境变量）」且无法打开；去掉该环境变量后由开关控制。


## 自定义：`data\antigravity-launch.json`

在安装目录的 `data\` 下新建 `antigravity-launch.json`（和 `local.json` 同一个目录）：

```json
{
  "extraArgs": ["--flag-name", "--another=value"],
  "extraEnv": { "MY_PLUGIN_ENV": "1" },
  "noCdp": false
}
```

三个字段都可以省略；没有这个文件时使用默认值。

| 字段 | 类型 | 说明 |
|---|---|---|
| `extraArgs` | 字符串数组 | 追加到 Antigravity 命令行的参数（最多 32 个，每个 ≤ 2048 字符）。应用内置的 `--proxy-server=...`、`--remote-debugging-port=0` 会先加上，你的参数排在其后。 |
| `extraEnv` | 对象（值为字符串） | 追加给 Antigravity 及其子进程的环境变量（最多 32 个，值 ≤ 4096 字符）。 |
| `noCdp` | `true` / `false` | `true` = 不传 `--remote-debugging-port=0`（与 UI 的 Antigravity 插件扩展开关对应）。也可以设环境变量 `ANTIGRAVITY_NO_CDP=1` 后启动本应用，效果相同。关掉后 Obsidian Prism 等依赖 CDP 的插件会失效。 |

### 例子

其他插件要求加一个开关和环境变量：

```json
{
  "extraArgs": ["--some-plugin-switch=value"],
  "extraEnv": { "SOME_PLUGIN_ENV": "1" }
}
```

想保留默认的 Obsidian Prism 兼容（默认行为），不用建这个文件。

想关掉调试端口（同时 Prism 等 CDP 插件会失效），可以二选一：

```json
{ "noCdp": true }
```

或者在启动本应用之前设置环境变量 `ANTIGRAVITY_NO_CDP=1`。

### 不能覆盖的代理设置

为了保住 fail-closed 的住宅链路，下面这些会被**忽略**（应用日志里会有 `antigravity-launch` 警告）：

- 参数：`--proxy-server`、`--proxy-pac-url`、`--proxy-bypass-list`、`--no-proxy-server`、`--proxy-auto-detect`、`--proxy-config-dir`
- 环境变量：`HTTP_PROXY` / `HTTPS_PROXY` / `ALL_PROXY` / `NO_PROXY`（含小写）、`ANTIGRAVITY_PROXY`、`NODE_USE_ENV_PROXY`、`ANTIGRAVITY_NO_CDP`

代理地址只由 AI URL Router 写。不要用这个文件去改代理设置。

## 与版本更新兼容

- 配置文件在 `data\` 里。更新包（补丁 / 完整包）**不含也不改 `data\`**，升级不会覆盖你的
  `antigravity-launch.json`，不需要在每次更新后重新填写。
- 内置参数以后可能会增加，但都会排在 `extraArgs` **之前**；你自己的列表不会被删改。
- 字段 `extraArgs` / `extraEnv` / `noCdp` 保持兼容。写坏了（JSON 语法错、类型不对）也不会让
  Antigravity 起不来：应用会忽略那一项并在日志里记一条 `antigravity-launch:` 警告，其余照常。

## 怎么确认生效

1. 完全退出 Antigravity，再从「总览 → 桌面软件 → 启动 Antigravity」启动。
2. 看 `data\logs\ai-url-router.log`：会出现
   `launched Antigravity directly on port 17899 ... +N 自定义参数`；设了 `noCdp` 会带 `(CDP off)`。
   配置有问题会有 `antigravity-launch:` 开头的警告。
3. 也可以在任务管理器的「命令行」列确认 Antigravity.exe 的参数，或看
   `%APPDATA%\Antigravity\DevToolsActivePort` 是否存在（存在说明 CDP 端口已开启）。

> 安全提示：只添加你信任的插件给的参数。这个文件等同于以你的用户权限给 Antigravity 加启动参数。
