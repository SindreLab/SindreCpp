# CopperSpice 接入与基础设施精简专项评估

状态：待评估（本专项仅冻结任务，不批准依赖替换或公共 API 变更）。

## 目标与边界

以减少重复实现、简化用户调用、控制依赖及商业部署成本为目标，逐项比较 CopperSpice 与现有 General/GUI 等能力；不以引入全部模块或删除全部现有库为目标。先做独立实验，再由用户确认最终选型。现行主分支 C++17 契约不在本计划提交中修改；实验以 C++20 为基线，并与单独的语言标准升级工作协调。VSG、RmlUi、ImGui 的正式选型和迁移不在本专项直接实施范围。

参考上游 [CopperSpice](https://github.com/copperspice/copperspice)、[构建配置](https://github.com/copperspice/copperspice/blob/master/CMakeLists.txt)、[CsCore](https://github.com/copperspice/copperspice/blob/master/src/core/CMakeLists.txt)、[QString8](https://www.copperspice.com/docs/cs_api/class_qstring8.html)。初始候选版本 2.1.0；实验开始时核对正式 tag、校验和、依赖版本与许可证，不使用浮动 master 作为交付依赖。

## 模块评估矩阵

| 优先级 | 模块 | 对照现有能力 / 评估点 |
| --- | --- | --- |
| P0 | CsCore / QString8 | 与当前 String、StringView、CsString 及自有 UTF-8 实现对照；Python str 常用行为、UTF-8/16/32、Unicode 大小写、规范化、分割、替换、迭代、格式化、路径、错误语义 |
| P0 | CsCore 基础设施 | QFile/QDir/QFileSystemWatcher、QProcess、QDateTime、QCommandLineParser、QSettings、QVariant、QThreadPool、QTimer；逐项确认实际收益、事件循环依赖、取消/超时语义 |
| P0 | 构建与分发 | CsCore 独立链接、无 GUI 配置、CsXml 及工具是否必需、SDK/运行时体积、Windows clang-cl /MT 与 DLL ABI、Linux Clang、C++20、严格无异常模式、LGPL 商业分发 |
| P1 | CsNetwork | HTTP GET/POST、上传下载、TLS、重试、取消、超时、并发、代理、SSE 如有需求；与现有网络实现实测 |
| P1 | CsSql | SQLite 基础 CRUD、事务、并发、参数绑定，其他数据库驱动按实际需求 |
| P1 | CsGui | 窗口、布局、表格、停靠、现代主题及 VSG/RmlUi/ImGui 共存可能性；真实截图及交互验证 |
| P2 | CsMultimedia | 相机、音视频设备与采集/播放；后端及平台兼容性，不能假设满足工业相机需求 |
| P2 | CsSvg、CsXml、CsXmlPatterns | 图标、XML 导入导出及查询需求 |
| P2 | CsVulkan、CsOpenGL | 与 VSG、现有 GUI 的职责冲突、窗口和上下文互操作；避免重复渲染引擎 |
| P3 | CsWebKit | 暂不引入，评估维护、安全更新和实际需求后再决定 |
| P1 | 独立生态库 | CsString、CsSignal、CsLibGuarded、CsPointer、CsCrypto、CsPaint；逐项核对成熟度、许可证和重叠能力，不默认引入 |

## 替换原则

- 保持公共头文件、target、命名及 Result/Error 边界；不泄漏第三方对象和异常，确保字符串视图及 DLL 资源所有权安全。
- 优先评估 QString8，避免维护两套字符串后端；明确 Unicode 码点与字素簇区别，验证非法 UTF-8 策略、索引边界及异常安全。
- 现有 simdjson、RE2、spdlog、OpenSSL、Crashpad 以及 Math、AI、2D、3D、Python 模块默认保留。任何替换必须有实际收益和完整测试证据；不因 CopperSpice 已提供同类功能就删除。
- 比较现有实现、独立 CsString 2.x 与 CsCore/QString8；记录每项采用/保留/拒绝及理由。不要在 General 强制引入 GUI、网络、数据库或多媒体依赖。
- 使用仓库现有 3rdparty 注册机制与 build_win/、build_linux/ 内独立 profile；不得在仓库外安装或写入未经授权的 SDK，不复制第三方源码进项目。
- LGPL-2.1 及各依赖许可证逐文件/模块核对；动态链接只是合规方案的一部分，需形成可分发清单、通知、对应源码和可替换/重新链接方案；法律结论需复核。

## 验收清单（后续执行）

- [ ] 固定上游版本、校验和、许可证及完整直接/传递依赖表。
- [ ] Windows/Linux 分别完成无 GUI 最小构建，验证独立 CsCore consumer 编译、链接和运行；记录实际产物及 DLL/SO 依赖。
- [ ] 记录压缩 SDK、安装后 SDK、最小运行时体积、冷启动耗时、峰值内存、编译耗时；同机器同配置对比。
- [ ] Python 字符串对照测试：ASCII、中文、emoji、组合字符、无效 UTF-8、边界索引、长文本、Unicode 大小写/规范化；基准包含逐字符遍历、查找、切片、分割、替换，报告 p50/p95 和内存分配。
- [ ] 审计当前 String 的索引数组重复分配、潜在 noexcept 终止、文档与真实实现不一致问题；验证修复路径。
- [ ] 验证 /MT 与 DLL 边界、资源释放、错误传播、异常策略、严格无异常 profile；无法保持契约的项明确阻断。
- [ ] 实际运行文件监控、进程、网络、数据库和 GUI 示例；不得仅凭编译宣称完成。
- [ ] 给出各模块保留/替换/不引入的决策表、代码减少量及迁移风险，并提交用户确认。
- [ ] 获得选型确认后再实施对应功能 PR，按影响范围回归；正式 Release 执行全量回归。

本次仅为评估计划；未下载 SDK、未构建、未运行基准、未改变生产代码或现行构建标准。
