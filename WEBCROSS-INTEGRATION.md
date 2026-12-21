# WebCross 整合修改记录

本文记录 `webcross-0.3.0rc4` 分支相对 `dsh-v0.3.0-rc.4` 保留的整合调整。发行验收由 WebCross 宿主工程执行。

## 整合目标与职责

DSH 后端运行在 WebCross User 主进程管理的 Electron 工具进程中，客户端挂载到工作台现有渲染进程。会话、模型调用和交互复用 DSH。宿主生命周期、IPC、凭据加密、界面裁剪和主题映射由 WebCross 的 `packages/harness` 承担。`abcp-dsh` 保持独立的 WebCross 浏览器插件。

## 源码调整与原因

### 宿主管理启动与退出

[profile-boot.ts](apps/cli/src/profile-boot.ts) 为 `runProfile` 增加可选的 `host` 参数，接收宿主提供的 `home`、`cwd`、`requestExit` 和 `prepare`。配置档仍通过现有启动流程装载；宿主可在配置档条目挂载前注入服务，WebCross 用它注入加密凭据适配。

独立应用会自行管理进程信号、全局代理、致命错误和退出；这些行为进入共享进程后会影响 WebCross。因此嵌入模式不安装这些进程级处理，将退出请求交给宿主，关闭配置档时仅释放 DSH 所持资源。未提供 `host` 的启动路径保留原有处理。

嵌入模式还使用 `PluginPackages` 已有的 Node 默认包查找方式，不启用进程级模块解析拦截。原因是原解析机制未能匹配当前 WebCross 定制 Electron 的运行时指纹；该限制不表示 DSH 只能使用官方 Electron，也与浏览器反指纹功能无关。宿主须提前准备可解析的固定插件集；WebCross 配置档关闭运行时插件安装和热重载。具体原生扩展的兼容性仍需单独验证。

### 内嵌发行包的插件与脚本运行器

WebCross 通过安装清单解析内嵌配置的插件，包含会话预设动态挂载的插件。WebCross 在 Harness 工具进程中提供 `DSH_NODE_EXECUTABLE`，供 [Windows 沙箱](packages/sandbox/sandbox-local/src/index.ts)、[进程组](packages/subprocess/subprocess-local/src/runner-launch.ts)、[原生选目录](packages/host/directory-picker-native/src/win32-dialog-host.ts) 和[终端环境](packages/shell/shell-env/src/index.ts)使用。未指定该路径时，相关脚本使用当前执行文件。WebCross 构建时会将宿主的文档定位说明复制到随包技能目录。

### 数据目录由配置档提供

[app-boot/src/index.ts](packages/boot/app-boot/src/index.ts) 中的 `dshHomePath` 和 `dshPath` 优先使用配置档的 `home`，未提供配置档时使用原默认目录。`dshPath` 调用方显式传入 `dshHome` 时保留该目录。两种解析方式都无需修改全局环境变量；插件配置可以使用宿主指定的数据空间。

WebCross 为嵌入配置档提供独立的数据目录和工作目录，避免与独立安装的 DSH 默认目录混用。插件自有的目录配置仍由 WebCross 配置档负责。

### 客户端启动与全局样式分离

[embedded.ts](packages/client/web/src/embedded.ts) 新增 `./embedded` 导入入口，复用 `AppWebEntry` 和 `applyIndexInjections`，不自动导入独立应用的基础样式。[boot.ts](packages/client/web/src/boot.ts) 不再承担全局样式导入；[默认入口](packages/client/web/src/index.ts) 继续导入 `base.css`，保留独立应用的样式行为。[包导出](packages/client/web/package.json) 与[构建入口](packages/client/web/tsdown.config.ts) 同步包含新增入口。

原因是独立应用的基础样式会作用于 `html`、`body`、字体及窗口拖动区域，直接导入会影响 WebCross 整个工作台。嵌入入口共享客户端启动、失败处理和释放机制；文档样式、传输接线和页面组合由宿主负责。该入口并不自动将全部 DSH 样式隔离到局部容器。

[插件加载器](vendor/loader/src/config/tree.ts) 仅在存在 Node.js 的 `process` 且平台为 Windows 时转换盘符路径。WebCross 渲染进程缺少 `process` 时仍可调用模块导入器。此项适配在 Cordis 提供等效处理后可移除。

### 允许自定义面板挂载右侧栏与保留面板会话切换

[navigation.ts](packages/client/ui-workspace/src/client/navigation.ts) 为 `openSession` 增加可选的 `{ panel?: 'reveal' | 'preserve' }` 选项，透出底层已有的 `replaceMain` 面板保留能力，默认保持 `'reveal'` 不变。`uiWorkspace` 接口与其实现同步支持该参数。

[index.ts](packages/client/ui-sidebar-right/src/client/index.ts) 增加 `sidebarRight/panel-visible` 事件定义并在 `apply` 中通过 `ctx.bail` 触发该钩子，将原本仅在 `activePanelId === null`（会话主面板）时允许右侧栏在屏的判定泛化；同时在 `rightbar` 插槽注入中透出 `isPanelVisible`。[RightbarRoot.tsx](packages/client/ui-sidebar-right/src/client/shell/RightbarRoot.tsx) 接收并在 `usePanelInfo` 中使用该判定。

原因是 WebCross 的任务面板（`webcross-dsh`）等非会话面板需要原地查看会话产生的任务文件与截图预览，若使用原 `openSession` 会强制切回会话视图。通过开放面板保留选项和声明式事件钩子，外部插件只需监听该事件即可认领右侧栏挂载资格，无需在 DSH 核心源码中硬编码外部面板标识，同时完全保留原有会话面板的默认行为和向后兼容性。

### 本地媒体文件路由支持宿主资源解析钩子

[workspace-path/src/index.ts](packages/util/workspace-path/src/index.ts) 中的 `fileMediaUrl` 优先使用 `__DSH_TRANSPORT__.resolveAsset` 返回的 `//app/api/file?` 协议地址，其余情况按 `base` 解析。[render.tsx](packages/client/ui-primitives/src/client/markdown/render.tsx) 中的 `vocabularyImageUrl` 接受宿主协议下的 `//app/api/(file|plugin-market/detail-file|plugin-manager/detail-file)?` 媒体路由。

原因是独立 DSH 应用的 `document.baseURI` 直接对应提供 `/api/file` 服务的源站或 `dsh-app://app/`，而嵌入 WebCross 工作台时，渲染进程文档基址在开发态为 Vite 开发服务器（`http://localhost:5174/`，未挂载 DSH 的 `/api/file` 路由，会触发 SPA HTML 回退导致图片解码失败），在打包态为 `file://` 本地文件协议（会被 `fileMediaUrl` 直接拒绝）。通过复用宿主在挂载时已注入的 `__DSH_TRANSPORT__.resolveAsset` 钩子将本地文件媒体路由映射到 `webcross-harness://app/api/file?...`，即可经由 Electron 已注册的协议处理器转发至 DSH 后端 `SessionMediaReferences`，在不硬编码宿主协议名称的前提下同时打通开发态与打包态的会话消息及文档预览本地图片加载。

### MCP 工具请求转发宿主元数据

[tools.ts](packages/mcp/mcp-client/src/tools.ts) 在上游 `send` 函数内按 `execution.agent` 作用域触发 `mcp/request-metadata` 事件。事件接收 MCP 服务名和本次工具执行信息。每次发送都使用监听器返回的元数据，空结果省略请求中的 `_meta` 字段。会话失效后若上游重连并重试，新的发送函数也会触发该事件。模型工具参数保持原样。

该扩展点允许宿主或插件按 Agent 为 MCP 请求附加传输元数据，而不把这些字段混入模型参数。具体元数据字段及提供方由宿主侧管理；DSH 的 MCP 客户端负责触发扩展点并转发结果。此处记录源码接口能力，不表示 WebCross 侧的元数据提供方或真实 MCP 运行验收已经完成。

### 内嵌模式可关闭 Git 快照

[工作区变更插件](packages/deliverables/workspace-changes/src/index.ts) 提供 `gitSnapshots` 选项，默认值为 `true`。打开快照时，单次 Git 命令的默认超时沿用上游的 3 秒。WebCross 在 `packages/harness/profiles/defaults.patch.yml` 中设置 `gitSnapshots: false`，使内嵌模式跳过 Git 查找、开发工具探测和快照子进程。

关闭后，「变更文件」卡片仍展示写入、编辑和应用补丁等文件工具产生的变更及差异。仅由终端命令或外部程序产生的变更不会被收录。构建 WebCross 内嵌助手时，使用包含该选项的 DSH 构建产物。

### 插件可提前结束任务输出等待

[任务工具](packages/jobs/tool-jobs/src/index.ts) 在 `job_output` 等待期间收到当前步骤的输入时，先处理用户引导。其他输入可由 `jobs/release-wait` 事件的监听器决定是否结束等待。监听器接收 Agent 和任务标识，返回非空原因时结束等待并在结果中显示原因，后台任务继续运行，输入留在队列中。未注册监听器时，其他输入继续等待任务完成或超时。

WebCross 可在宿主插件中监听该事件，按 Agent 和任务标识识别需要及时处理的进度通知。宿主侧负责产生通知和决定是否释放等待。

## 取舍与后续维护

没有复制会话组件或完整嵌入独立应用外壳：复制会增加后续同步成本，完整外壳则不满足工作台的精简需求。当前复用 DSH 插件、配置档、插槽和客户端生命周期，仅补充宿主启动和样式入口。

没有为当前定制 Electron 扩展原解析器的运行时指纹适配：当前目标是装载预先准备的插件集，Node 默认查找足以满足该目标。若以后开放运行时插件管理，需要重新验证插件安装、解析、重载和释放流程。

WebCross 专属布局、主题、传输与运行环境开关继续留在 WebCross 仓库。后续同步上游时，重点检查宿主启动参数、数据路径服务和客户端导出是否仍可复用，避免将专属行为扩散到会话核心。

## 验证范围

[resolved-profile-boot.spec.ts](apps/cli/tests/resolved-profile-boot.spec.ts) 保持上游原有内容，覆盖共享配置档启动、运行时解析和关闭；不在 DSH 原有单元测试中增加 WebCross 嵌入场景。整合验证由 WebCross 仓库的 Harness 运行时测试及开发环境检查承担。

此前开发验证已在定制 Electron 44.9.3 / Node 24.22.0 中完成配置档启动和空会话渲染；工作台资源协议注册顺序的修复位于 WebCross 仓库。真实模型任务、人工接管、完整应用启动组合和跨平台发行仍不属于已完成验收。文档与单元测试的清理不改变功能源码，也不重新声明这些运行验证通过。

### 内嵌侧栏展开状态

[侧栏服务](packages/client/ui-sidebar-right/src/client/service.ts) 增加只读的 `expansion`，通过[客户端入口](packages/client/ui-sidebar-right/src/client/index.ts) 导出 `SidebarRightExpansion` 类型。数据为 `{ sessionId, expanded }`，无当前已挂载会话时为 `undefined`；会话切换、存储提交和卸载时同步更新，后台会话和浮窗变化不会单独触发通知。

WebCross 的 `packages/harness/src/client/layout.mjs` 订阅该状态，调用侧栏公开方法实现文件预览与实时监控互斥。独立 DSH 继续使用上游的标签关闭和内容打开行为。工作流引用使用原生输入触发器注册和候选字段。WebCross 页面由独立插件的本机宿主接口唤起。
