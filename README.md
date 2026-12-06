# 门窗管理系统

面向门窗定制门店的 Windows 桌面应用。把报价、开单、采购、出入库、收付款和售后放在同一个本地账套中，从订单看到后续待办、库存记录和资金流水。日常业务可离线办理，联网 AI 由超级管理员按需启用。

## 下载与开始使用

| Windows x64 安装包 | 第一次使用 |
| --- | --- |
| [v1.0.53 纯净版](https://github.com/YZzy2006/WindowSystemApp/releases/download/v1.0.53/WindowSystemApp-1.0.53-x64-clean.msi) | 适合正式经营。首次设置管理员并创建空白账套。 |
| [v1.0.53 演示版](https://github.com/YZzy2006/WindowSystemApp/releases/download/v1.0.53/WindowSystemApp-1.0.53-x64-demo.msi) | 适合试用和教学。首次设置管理员后可在独立演示账套里体验虚构订单、客户、库存和收付款。 |

[最新发行与 SHA-256 校验](https://github.com/YZzy2006/WindowSystemApp/releases/latest) · [版本更新记录](CHANGELOG.md)

1. 运行下载的 MSI。安装包内置 Eclipse Temurin Java 17。电脑缺少 WebView2 时，安装程序可能需要联网安装该组件。
2. 首次启动按提示设置管理员，登录时阅读并确认使用条款。正式经营前，在「系统与数据 → 系统设置」核对当前账套，再配置商品、计价公式和打印模板。
3. 覆盖升级或更换安装版本前，在「系统与数据 → 数据备份」导出 ZIP，并从系统托盘退出应用。安装后在「系统设置」核对当前账套。切换账套后，按应用提示退出并重开。
4. 两个公开安装包的 AI 服务配置初始为空。使用联网问答、识图或生成草稿前，超级管理员可在「AI 服务配置」添加自己的服务商、模型和密钥。

## 从操作入口到业务结果

以下截图来自 **v1.0.53 演示版**，画面中的业务数据均为虚构样例。

### 登录与门店工作台

桌面登录可选记住用户名和三天登录凭据。进入工作台后，把鼠标移到「一张图办事」的展区即可展开常用操作，也可用方向键进入菜单。侧边栏和顶部导航可在办理事项时快速切换页面。

![桌面登录页与可交互的 3D 场景](docs/screenshots/v1.0.53/login.webp)

![门店工作台展开销售展区的快捷操作](docs/screenshots/v1.0.53/workbench.webp)

### 询价、销售、计价和打印

- 从客户询价进入预算，按门窗宽高、数量、商品单位和绑定公式计算，核对后可转正式销售单。
- 在「销售与预算」查看单据状态、应收、实收和未收，进入详情继续复尺、排安装、验收、收款或售后。
- 单据可预览后再打印。模板支持调整版面、明细列宽和格式。

![销售与预算列表的汇总金额、状态与回款进度](docs/screenshots/v1.0.53/sales.webp)

![打印设置中的单据版面预览](docs/screenshots/v1.0.53/print.webp)

### 采购、库存和交付

采购单按原明细与实际收货数量做分批入库，可查到货进度和待到明细。供应商报价导入支持列映射、商品别名和提交前核对。库存可追查出入库、采购退货和销售退货。「门店事项」集中处理复尺、安装、验收、收款、售后以及未办完的核对草稿。

![采购订单列表与到货进度](docs/screenshots/v1.0.53/purchase.webp)

![门店事项中的待办与继续办理入口](docs/screenshots/v1.0.53/tasks.webp)

### 经营看板与资金对账

经营看板按本月、上月、季度、全年或自定义日期汇总，支持查看指标构成，并进入订单、客户排行、商品排行和应收账龄。收付款支持按单定位原始流水，导入流水后可在「门店事项 → 到账核对」保存待处理草稿并继续核对。

![本年经营看板与销售趋势](docs/screenshots/v1.0.53/dashboard.webp)

![资金与对账页面、汇总和流水筛选](docs/screenshots/v1.0.53/finance.webp)

### 全局检索与 AI 经营助手

- 用业务页面的「AI 搜索」查当前账套。输入单号或关键词，也可用本机支持的自然语言条件，打开匹配单据并继续筛选，常用查询可收藏。
- 「AI 经营助手」提供查单、起草、复尺、回款和供应商报价的办理入口。生成的单据草稿由操作人员核对，再到业务页面入账。
- 在线识图、联网问答及模型生成按所配置服务商的能力启用。在发送关联单据或图片前可核对内容与范围。

![本地检索命中演示销售单并可打开原单](docs/screenshots/v1.0.53/search.webp)

![AI 经营助手的任务入口和查单界面](docs/screenshots/v1.0.53/assistant.webp)

### 账套、账号和外观

管理员可管理账号和权限、查看操作日志，并备份、恢复或切换本地账套。工作区支持调整字号、浅色和深色，「风格管理」可预览和应用六套预置风格，也可导入或导出 `.mwstyle` 文件。

![风格库、当前外观与主题预览入口](docs/screenshots/v1.0.53/styles.webp)

## 源码与开发

上面的功能和截图对应 v1.0.53 Windows 安装包。仓库公开源码与 GitHub 的源码归档以各自提交为准。

- 桌面端使用 Tauri 2 和 WebView2，安装包包含后端 JAR 和 Java 运行时。
- 前端使用 Vue 3、Element Plus 和 ECharts。生产构建写入 `src/main/resources/static/`，由后端同源提供。
- 后端使用 Java 17、Spring Boot 和 MyBatis-Plus。桌面版使用本地 H2 账套。

### 从公开源码运行

准备 JDK 17、Maven、Node.js 和 npm。构建 MSI 还需 Rust、MSVC 和 Tauri 的 Windows 构建依赖。Node.js 版本按对应公开分支的锁文件选择。

~~~powershell
Copy-Item src/main/resources/application-local.example.yml src/main/resources/application-local.yml
mvn spring-boot:run
~~~

另开终端启动前端开发服务。Vite 会将 API 请求转发到本机后端。

~~~powershell
npm --prefix frontend install
npm --prefix frontend run dev
~~~

在对应公开源码目录执行 `.\build-msi.bat` 可构建该提交的 MSI，输出位于 `src-tauri/target/release/bundle/msi/`。

项目采用 [MIT 许可证](LICENSE)。安装包随附 Java 运行时许可证，对应的 [Temurin 17.0.21+9 源码](https://github.com/YZzy2006/WindowSystemApp/releases/download/v1.0.6/OpenJDK17U-jdk-sources_17.0.21_9.tar.gz) 可单独下载。
