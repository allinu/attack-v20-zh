# MITRE ATT&CK® v20 中文版

> 本文档依据 MITRE ATT&CK v20 网站（https://attack.mitre.org/versions/v20/）内容翻译整理，保留原网站的信息结构与关键层级。
> 术语翻译采用国内安全行业通行译法；对暂无统一中文译名的术语保留英文，并在首次出现时以括注形式补充中文说明。

---

## 目录

1. [ATT&CK 矩阵](#一attack-矩阵)
2. [战术（Tactics）](#二战术tactics)
3. [缓解措施（Mitigations）](#三缓解措施mitigations)
4. [数据源（Data Sources）与数据组件（Data Components）](#四数据源data-sources与数据组件data-components)
5. [资产（Assets）](#五资产assets)
6. [术语对照表](#六术语对照表)

---

## 一、ATT&CK 矩阵

### 1.1 企业（Enterprise）矩阵

**战术（Tactic）**

| 中文名称 | 英文名称 | ID |
|---|---|---|
| 侦察 | Reconnaissance | TA0043 |
| 资源开发 | Resource Development | TA0042 |
| 初始访问 | Initial Access | TA0001 |
| 执行 | Execution | TA0002 |
| 持久化 | Persistence | TA0003 |
| 权限提升 | Privilege Escalation | TA0004 |
| 隐蔽 | Stealth | TA0005 |
| 防御损害 | Defense Impairment | TA0112 |
| 凭据访问 | Credential Access | TA0006 |
| 发现 | Discovery | TA0007 |
| 横向移动 | Lateral Movement | TA0008 |
| 收集 | Collection | TA0009 |
| 命令与控制 | Command and Control | TA0011 |
| 外传 | Exfiltration | TA0010 |
| 影响 | Impact | TA0040 |

**技术（Technique）与子技术（Sub-technique）**

| ID | 中文名称 | 英文名称 | 层级 |
|---|---|---|---|
| T1595 | 主动扫描 | Active Scanning | 技术 |
| T1595.001 | 扫描 IP 块 | Scanning IP Blocks | 子技术 |
| T1595.002 | 漏洞扫描 | Vulnerability Scanning | 子技术 |
| T1595.003 | 字典扫描 | Wordlist Scanning | 子技术 |
| T1592 | 收集受害者主机信息 | Gather Victim Host Information | 技术 |
| T1592.001 | 硬件 | Hardware | 子技术 |
| T1592.002 | 软件 | Software | 子技术 |
| T1592.003 | 固件 | Firmware | 子技术 |
| T1592.004 | 客户端配置 | Client Configurations | 子技术 |
| T1589 | 收集受害者身份信息 | Gather Victim Identity Information | 技术 |
| T1589.001 | 凭据 | Credentials | 子技术 |
| T1589.002 | 电子邮件地址 | Email Addresses | 子技术 |
| T1589.003 | 员工姓名 | Employee Names | 子技术 |
| T1590 | 收集受害者网络信息 | Gather Victim Network Information | 技术 |
| T1590.001 | 域属性 | Domain Properties | 子技术 |
| T1590.002 | DNS | DNS | 子技术 |
| T1590.003 | 网络信任依赖 | Network Trust Dependencies | 子技术 |
| T1590.004 | 网络拓扑 | Network Topology | 子技术 |
| T1590.005 | IP 地址 | IP Addresses | 子技术 |
| T1590.006 | 网络安全设备 | Network Security Appliances | 子技术 |
| T1591 | 收集受害者组织信息 | Gather Victim Org Information | 技术 |
| T1591.001 | 确定物理位置 | Determine Physical Locations | 子技术 |
| T1591.002 | 业务关系 | Business Relationships | 子技术 |
| T1591.003 | 识别业务节奏 | Identify Business Tempo | 子技术 |
| T1591.004 | 识别角色 | Identify Roles | 子技术 |
| T1598 | 钓鱼获取信息 | Phishing for Information | 技术 |
| T1598.001 | 鱼叉式钓鱼服务 | Spearphishing Service | 子技术 |
| T1598.002 | 鱼叉式钓鱼附件 | Spearphishing Attachment | 子技术 |
| T1598.003 | 鱼叉式钓鱼链接 | Spearphishing Link | 子技术 |
| T1598.004 | 鱼叉式钓鱼语音 | Spearphishing Voice | 子技术 |
| T1682 | 查询公共 AI 服务 | Query Public AI Services | 技术 |
| T1597 | 搜索封闭来源 | Search Closed Sources | 技术 |
| T1597.001 | 威胁情报供应商 | Threat Intel Vendors | 子技术 |
| T1597.002 | 购买技术数据 | Purchase Technical Data | 子技术 |
| T1596 | 搜索开放技术数据库 | Search Open Technical Databases | 技术 |
| T1596.001 | DNS/被动 DNS | DNS/Passive DNS | 子技术 |
| T1596.002 | WHOIS | WHOIS | 子技术 |
| T1596.003 | 数字证书 | Digital Certificates | 子技术 |
| T1596.004 | CDN（内容分发网络） | CDNs | 子技术 |
| T1596.005 | 扫描数据库 | Scan Databases | 子技术 |
| T1593 | 搜索开放网站/域名 | Search Open Websites/Domains | 技术 |
| T1593.001 | 社交媒体 | Social Media | 子技术 |
| T1593.002 | 搜索引擎 | Search Engines | 子技术 |
| T1593.003 | 代码仓库 | Code Repositories | 子技术 |
| T1681 | 搜索威胁供应商数据 | Search Threat Vendor Data | 技术 |
| T1594 | 搜索受害者自有网站 | Search Victim-Owned Websites | 技术 |
| T1650 | 获取访问权限 | Acquire Access | 技术 |
| T1583 | 获取基础设施 | Acquire Infrastructure | 技术 |
| T1583.001 | 域名 | Domains | 子技术 |
| T1583.002 | DNS 服务器 | DNS Server | 子技术 |
| T1583.003 | 虚拟专用服务器 | Virtual Private Server | 子技术 |
| T1583.004 | 服务器 | Server | 子技术 |
| T1583.005 | 僵尸网络 | Botnet | 子技术 |
| T1583.006 | Web 服务 | Web Services | 子技术 |
| T1583.007 | 无服务器（Serverless） | Serverless | 子技术 |
| T1583.008 | 恶意广告 | Malvertising | 子技术 |
| T1586 | 攻陷账户 | Compromise Accounts | 技术 |
| T1586.001 | 社交媒体账户 | Social Media Accounts | 子技术 |
| T1586.002 | 邮件账户 | Email Accounts | 子技术 |
| T1586.003 | 云账户 | Cloud Accounts | 子技术 |
| T1584 | 攻陷基础设施 | Compromise Infrastructure | 技术 |
| T1584.001 | 域名 | Domains | 子技术 |
| T1584.002 | DNS 服务器 | DNS Server | 子技术 |
| T1584.003 | 虚拟专用服务器 | Virtual Private Server | 子技术 |
| T1584.004 | 服务器 | Server | 子技术 |
| T1584.005 | 僵尸网络 | Botnet | 子技术 |
| T1584.006 | Web 服务 | Web Services | 子技术 |
| T1584.007 | 无服务器（Serverless） | Serverless | 子技术 |
| T1584.008 | 网络设备 | Network Devices | 子技术 |
| T1587 | 开发能力 | Develop Capabilities | 技术 |
| T1587.001 | 恶意软件 | Malware | 子技术 |
| T1587.002 | 代码签名证书 | Code Signing Certificates | 子技术 |
| T1587.003 | 数字证书 | Digital Certificates | 子技术 |
| T1587.004 | 漏洞利用 | Exploits | 子技术 |
| T1585 | 建立账户 | Establish Accounts | 技术 |
| T1585.001 | 社交媒体账户 | Social Media Accounts | 子技术 |
| T1585.002 | 邮件账户 | Email Accounts | 子技术 |
| T1585.003 | 云账户 | Cloud Accounts | 子技术 |
| T1683 | 生成内容 | Generate Content | 技术 |
| T1683.001 | 书面内容 | Written Content | 子技术 |
| T1683.002 | 音视频内容 | Audio-Visual Content | 子技术 |
| T1588 | 获取能力 | Obtain Capabilities | 技术 |
| T1588.001 | 恶意软件 | Malware | 子技术 |
| T1588.002 | 工具 | Tool | 子技术 |
| T1588.003 | 代码签名证书 | Code Signing Certificates | 子技术 |
| T1588.004 | 数字证书 | Digital Certificates | 子技术 |
| T1588.005 | 漏洞利用 | Exploits | 子技术 |
| T1588.006 | 漏洞 | Vulnerabilities | 子技术 |
| T1588.007 | 人工智能（Artificial Intelligence） | Artificial Intelligence | 子技术 |
| T1608 | 暂存能力 | Stage Capabilities | 技术 |
| T1608.001 | 上传恶意软件 | Upload Malware | 子技术 |
| T1608.002 | 上传工具 | Upload Tool | 子技术 |
| T1608.003 | 安装数字证书 | Install Digital Certificate | 子技术 |
| T1608.004 | 网页挂马目标 | Drive-by Target | 子技术 |
| T1608.005 | 链接目标 | Link Target | 子技术 |
| T1608.006 | SEO 投毒 | SEO Poisoning | 子技术 |
| T1608.007 | AI 结果投毒（AI Result Poisoning） | AI Result Poisoning | 子技术 |
| T1659 | 内容注入 | Content Injection | 技术 |
| T1189 | 网页挂马攻陷 | Drive-by Compromise | 技术 |
| T1190 | 利用面向公众的应用程序 | Exploit Public-Facing Application | 技术 |
| T1133 | 外部远程服务 | External Remote Services | 技术 |
| T1200 | 硬件添加 | Hardware Additions | 技术 |
| T1566 | 钓鱼 | Phishing | 技术 |
| T1566.001 | 鱼叉式钓鱼附件 | Spearphishing Attachment | 子技术 |
| T1566.002 | 鱼叉式钓鱼链接 | Spearphishing Link | 子技术 |
| T1566.003 | 通过服务进行鱼叉式钓鱼 | Spearphishing via Service | 子技术 |
| T1566.004 | 鱼叉式钓鱼语音 | Spearphishing Voice | 子技术 |
| T1091 | 通过可移动介质复制 | Replication Through Removable Media | 技术 |
| T1195 | 供应链攻陷 | Supply Chain Compromise | 技术 |
| T1195.001 | 攻陷软件依赖与开发工具 | Compromise Software Dependencies and Development Tools | 子技术 |
| T1195.002 | 攻陷软件供应链 | Compromise Software Supply Chain | 子技术 |
| T1195.003 | 攻陷硬件供应链 | Compromise Hardware Supply Chain | 子技术 |
| T1199 | 可信关系 | Trusted Relationship | 技术 |
| T1078 | 有效账户 | Valid Accounts | 技术 |
| T1078.001 | 默认账户 | Default Accounts | 子技术 |
| T1078.002 | 域账户 | Domain Accounts | 子技术 |
| T1078.003 | 本地账户 | Local Accounts | 子技术 |
| T1078.004 | 云账户 | Cloud Accounts | 子技术 |
| T1669 | Wi-Fi 网络 | Wi-Fi Networks | 技术 |
| T1197 | BITS 作业（BITS Jobs） | BITS Jobs | 技术 |
| T1651 | 云管理命令 | Cloud Administration Command | 技术 |
| T1059 | 命令与脚本解释器 | Command and Scripting Interpreter | 技术 |
| T1059.001 | PowerShell | PowerShell | 子技术 |
| T1059.002 | AppleScript | AppleScript | 子技术 |
| T1059.003 | Windows 命令 Shell | Windows Command Shell | 子技术 |
| T1059.004 | Unix Shell | Unix Shell | 子技术 |
| T1059.005 | Visual Basic | Visual Basic | 子技术 |
| T1059.006 | Python | Python | 子技术 |
| T1059.007 | JavaScript | JavaScript | 子技术 |
| T1059.008 | 网络设备 CLI | Network Device CLI | 子技术 |
| T1059.009 | 云 API | Cloud API | 子技术 |
| T1059.010 | AutoHotKey 与 AutoIT | AutoHotKey & AutoIT | 子技术 |
| T1059.011 | Lua | Lua | 子技术 |
| T1059.012 | Hypervisor CLI（虚拟机监控器命令行） | Hypervisor CLI | 子技术 |
| T1059.013 | 容器 CLI/API | Container CLI/API | 子技术 |
| T1609 | 容器管理命令 | Container Administration Command | 技术 |
| T1610 | 部署容器 | Deploy Container | 技术 |
| T1699 | 直接提示注入 | Direct Prompt Injection | 技术 |
| T1675 | ESXi 管理命令 | ESXi Administration Command | 技术 |
| T1203 | 利用漏洞实现客户端执行 | Exploitation for Client Execution | 技术 |
| T1574 | 劫持执行流程 | Hijack Execution Flow | 技术 |
| T1574.001 | DLL（动态链接库） | DLL | 子技术 |
| T1574.004 | Dylib 劫持 | Dylib Hijacking | 子技术 |
| T1574.005 | 可执行安装程序文件权限弱点 | Executable Installer File Permissions Weakness | 子技术 |
| T1574.006 | 动态链接器劫持 | Dynamic Linker Hijacking | 子技术 |
| T1574.007 | 通过 PATH 环境变量进行路径拦截 | Path Interception by PATH Environment Variable | 子技术 |
| T1574.008 | 通过搜索顺序劫持进行路径拦截 | Path Interception by Search Order Hijacking | 子技术 |
| T1574.009 | 通过未加引号路径进行路径拦截 | Path Interception by Unquoted Path | 子技术 |
| T1574.010 | 服务文件权限弱点 | Services File Permissions Weakness | 子技术 |
| T1574.011 | 服务注册表权限弱点 | Services Registry Permissions Weakness | 子技术 |
| T1574.012 | COR_PROFILER | COR_PROFILER | 子技术 |
| T1574.013 | KernelCallbackTable | KernelCallbackTable | 子技术 |
| T1574.014 | AppDomainManager | AppDomainManager | 子技术 |
| T1698 | 间接提示注入 | Indirect Prompt Injection | 技术 |
| T1674 | 输入注入 | Input Injection | 技术 |
| T1559 | 进程间通信 | Inter-Process Communication | 技术 |
| T1559.001 | 组件对象模型（COM） | Component Object Model | 子技术 |
| T1559.002 | 动态数据交换（DDE） | Dynamic Data Exchange | 子技术 |
| T1559.003 | XPC 服务 | XPC Services | 子技术 |
| T1106 | 原生 API | Native API | 技术 |
| T1677 | 投毒的流水线执行 | Poisoned Pipeline Execution | 技术 |
| T1053 | 计划任务/作业 | Scheduled Task/Job | 技术 |
| T1053.002 | At（at 命令） | At | 子技术 |
| T1053.003 | Cron | Cron | 子技术 |
| T1053.005 | 计划任务 | Scheduled Task | 子技术 |
| T1053.006 | Systemd 定时器 | Systemd Timers | 子技术 |
| T1053.007 | 容器编排作业 | Container Orchestration Job | 子技术 |
| T1648 | 无服务器执行 | Serverless Execution | 技术 |
| T1129 | 共享模块 | Shared Modules | 技术 |
| T1072 | 软件部署工具 | Software Deployment Tools | 技术 |
| T1569 | 系统服务 | System Services | 技术 |
| T1569.001 | Launchctl | Launchctl | 子技术 |
| T1569.002 | 服务执行 | Service Execution | 子技术 |
| T1569.003 | Systemctl | Systemctl | 子技术 |
| T1127 | 受信任开发者实用工具代理执行 | Trusted Developer Utilities Proxy Execution | 技术 |
| T1127.001 | MSBuild | MSBuild | 子技术 |
| T1127.002 | ClickOnce | ClickOnce | 子技术 |
| T1127.003 | JamPlus | JamPlus | 子技术 |
| T1204 | 用户执行 | User Execution | 技术 |
| T1204.001 | 恶意链接 | Malicious Link | 子技术 |
| T1204.002 | 恶意文件 | Malicious File | 子技术 |
| T1204.003 | 恶意映像 | Malicious Image | 子技术 |
| T1204.004 | 恶意复制粘贴 | Malicious Copy and Paste | 子技术 |
| T1204.005 | 恶意库 | Malicious Library | 子技术 |
| T1047 | Windows 管理规范（WMI） | Windows Management Instrumentation | 技术 |
| T1098 | 账户操纵 | Account Manipulation | 技术 |
| T1098.001 | 附加云凭据 | Additional Cloud Credentials | 子技术 |
| T1098.002 | 附加邮件代理权限 | Additional Email Delegate Permissions | 子技术 |
| T1098.003 | 附加云角色 | Additional Cloud Roles | 子技术 |
| T1098.004 | SSH 授权密钥 | SSH Authorized Keys | 子技术 |
| T1098.005 | 设备注册 | Device Registration | 子技术 |
| T1098.006 | 附加容器集群角色 | Additional Container Cluster Roles | 子技术 |
| T1098.007 | 附加本地或域组 | Additional Local or Domain Groups | 子技术 |
| T1547 | 引导或登录时自动启动执行 | Boot or Logon Autostart Execution | 技术 |
| T1547.001 | 注册表 Run 键/启动文件夹 | Registry Run Keys / Startup Folder | 子技术 |
| T1547.002 | 认证包 | Authentication Package | 子技术 |
| T1547.003 | 时间提供程序 | Time Providers | 子技术 |
| T1547.004 | Winlogon 辅助 DLL | Winlogon Helper DLL | 子技术 |
| T1547.005 | 安全支持提供程序（SSP） | Security Support Provider | 子技术 |
| T1547.006 | 内核模块与扩展 | Kernel Modules and Extensions | 子技术 |
| T1547.007 | 重新打开的应用程序 | Re-opened Applications | 子技术 |
| T1547.008 | LSASS 驱动程序 | LSASS Driver | 子技术 |
| T1547.009 | 快捷方式修改 | Shortcut Modification | 子技术 |
| T1547.010 | 端口监视器 | Port Monitors | 子技术 |
| T1547.012 | 打印处理器 | Print Processors | 子技术 |
| T1547.013 | XDG 自动启动项 | XDG Autostart Entries | 子技术 |
| T1547.014 | Active Setup（活动安装） | Active Setup | 子技术 |
| T1547.015 | 登录项 | Login Items | 子技术 |
| T1037 | 引导或登录初始化脚本 | Boot or Logon Initialization Scripts | 技术 |
| T1037.001 | 登录脚本（Windows） | Logon Script (Windows) | 子技术 |
| T1037.002 | 登录钩子 | Login Hook | 子技术 |
| T1037.003 | 网络登录脚本 | Network Logon Script | 子技术 |
| T1037.004 | RC 脚本 | RC Scripts | 子技术 |
| T1037.005 | 启动项 | Startup Items | 子技术 |
| T1671 | 云应用集成 | Cloud Application Integration | 技术 |
| T1554 | 攻陷主机软件二进制文件 | Compromise Host Software Binary | 技术 |
| T1136 | 创建账户 | Create Account | 技术 |
| T1136.001 | 本地账户 | Local Account | 子技术 |
| T1136.002 | 域账户 | Domain Account | 子技术 |
| T1136.003 | 云账户 | Cloud Account | 子技术 |
| T1543 | 创建或修改系统进程 | Create or Modify System Process | 技术 |
| T1543.001 | 启动代理（Launch Agent） | Launch Agent | 子技术 |
| T1543.002 | Systemd 服务 | Systemd Service | 子技术 |
| T1543.003 | Windows 服务 | Windows Service | 子技术 |
| T1543.004 | 启动守护进程（Launch Daemon） | Launch Daemon | 子技术 |
| T1543.005 | 容器服务 | Container Service | 子技术 |
| T1546 | 事件触发执行 | Event Triggered Execution | 技术 |
| T1546.001 | 更改默认文件关联 | Change Default File Association | 子技术 |
| T1546.002 | 屏幕保护程序 | Screensaver | 子技术 |
| T1546.003 | WMI 事件订阅 | Windows Management Instrumentation Event Subscription | 子技术 |
| T1546.004 | Unix Shell 配置修改 | Unix Shell Configuration Modification | 子技术 |
| T1546.005 | 陷阱 | Trap | 子技术 |
| T1546.006 | LC_LOAD_DYLIB 添加 | LC_LOAD_DYLIB Addition | 子技术 |
| T1546.007 | Netsh 辅助 DLL | Netsh Helper DLL | 子技术 |
| T1546.008 | 辅助功能 | Accessibility Features | 子技术 |
| T1546.009 | AppCert DLL | AppCert DLLs | 子技术 |
| T1546.010 | AppInit DLL | AppInit DLLs | 子技术 |
| T1546.011 | 应用程序垫片（Application Shimming） | Application Shimming | 子技术 |
| T1546.012 | 映像文件执行选项注入 | Image File Execution Options Injection | 子技术 |
| T1546.013 | PowerShell 配置文件 | PowerShell Profile | 子技术 |
| T1546.014 | Emond | Emond | 子技术 |
| T1546.015 | 组件对象模型劫持 | Component Object Model Hijacking | 子技术 |
| T1546.016 | 安装程序包 | Installer Packages | 子技术 |
| T1546.017 | Udev 规则 | Udev Rules | 子技术 |
| T1546.018 | Python 启动钩子 | Python Startup Hooks | 子技术 |
| T1668 | 独占控制 | Exclusive Control | 技术 |
| T1525 | 植入内部映像 | Implant Internal Image | 技术 |
| T1556 | 修改认证过程 | Modify Authentication Process | 技术 |
| T1556.001 | 域控制器认证 | Domain Controller Authentication | 子技术 |
| T1556.002 | 密码过滤器 DLL | Password Filter DLL | 子技术 |
| T1556.003 | 可插拔认证模块（PAM） | Pluggable Authentication Modules | 子技术 |
| T1556.004 | 网络设备认证 | Network Device Authentication | 子技术 |
| T1556.005 | 可逆加密 | Reversible Encryption | 子技术 |
| T1556.006 | 多因素认证（MFA） | Multi-Factor Authentication | 子技术 |
| T1556.007 | 混合身份 | Hybrid Identity | 子技术 |
| T1556.008 | 网络提供程序 DLL | Network Provider DLL | 子技术 |
| T1556.009 | 条件访问策略 | Conditional Access Policies | 子技术 |
| T1112 | 修改注册表 | Modify Registry | 技术 |
| T1137 | Office 应用程序启动 | Office Application Startup | 技术 |
| T1137.001 | Office 模板宏 | Office Template Macros | 子技术 |
| T1137.002 | Office Test | Office Test | 子技术 |
| T1137.003 | Outlook 窗体 | Outlook Forms | 子技术 |
| T1137.004 | Outlook 主页 | Outlook Home Page | 子技术 |
| T1137.005 | Outlook 规则 | Outlook Rules | 子技术 |
| T1137.006 | 加载项 | Add-ins | 子技术 |
| T1653 | 电源设置 | Power Settings | 技术 |
| T1542 | 操作系统启动前（Pre-OS Boot） | Pre-OS Boot | 技术 |
| T1542.001 | 系统固件 | System Firmware | 子技术 |
| T1542.002 | 组件固件 | Component Firmware | 子技术 |
| T1542.003 | Bootkit（引导区恶意软件） | Bootkit | 子技术 |
| T1542.004 | ROMMONkit | ROMMONkit | 子技术 |
| T1542.005 | TFTP 引导 | TFTP Boot | 子技术 |
| T1505 | 服务器软件组件 | Server Software Component | 技术 |
| T1505.001 | SQL 存储过程 | SQL Stored Procedures | 子技术 |
| T1505.002 | 传输代理 | Transport Agent | 子技术 |
| T1505.003 | Web Shell（网页后门） | Web Shell | 子技术 |
| T1505.004 | IIS 组件 | IIS Components | 子技术 |
| T1505.005 | 终端服务 DLL | Terminal Services DLL | 子技术 |
| T1505.006 | vSphere 安装捆绑包 | vSphere Installation Bundles | 子技术 |
| T1176 | 软件扩展 | Software Extensions | 技术 |
| T1176.001 | 浏览器扩展 | Browser Extensions | 子技术 |
| T1176.002 | IDE 扩展 | IDE Extensions | 子技术 |
| T1205 | 流量信号 | Traffic Signaling | 技术 |
| T1205.001 | 端口敲门（Port Knocking） | Port Knocking | 子技术 |
| T1205.002 | 套接字过滤器 | Socket Filters | 子技术 |
| T1548 | 滥用提权控制机制 | Abuse Elevation Control Mechanism | 技术 |
| T1548.001 | Setuid 与 Setgid | Setuid and Setgid | 子技术 |
| T1548.002 | 绕过用户账户控制（UAC） | Bypass User Account Control | 子技术 |
| T1548.003 | Sudo 与 Sudo 缓存 | Sudo and Sudo Caching | 子技术 |
| T1548.004 | 带提示的提升执行 | Elevated Execution with Prompt | 子技术 |
| T1548.005 | 临时提升的云访问权限 | Temporary Elevated Cloud Access | 子技术 |
| T1548.006 | TCC 操纵（TCC Manipulation） | TCC Manipulation | 子技术 |
| T1134 | 访问令牌操纵 | Access Token Manipulation | 技术 |
| T1134.001 | 令牌冒充/窃取 | Token Impersonation/Theft | 子技术 |
| T1134.002 | 使用令牌创建进程 | Create Process with Token | 子技术 |
| T1134.003 | 制造并冒充令牌 | Make and Impersonate Token | 子技术 |
| T1134.004 | 父进程 PID 欺骗 | Parent PID Spoofing | 子技术 |
| T1134.005 | SID 历史注入 | SID-History Injection | 子技术 |
| T1484 | 域或租户策略修改 | Domain or Tenant Policy Modification | 技术 |
| T1484.001 | 组策略修改 | Group Policy Modification | 子技术 |
| T1484.002 | 信任修改 | Trust Modification | 子技术 |
| T1611 | 逃逸到主机 | Escape to Host | 技术 |
| T1068 | 利用漏洞实现权限提升 | Exploitation for Privilege Escalation | 技术 |
| T1055 | 进程注入 | Process Injection | 技术 |
| T1055.001 | 动态链接库注入 | Dynamic-link Library Injection | 子技术 |
| T1055.002 | 可移植可执行文件注入 | Portable Executable Injection | 子技术 |
| T1055.003 | 线程执行劫持 | Thread Execution Hijacking | 子技术 |
| T1055.004 | 异步过程调用（APC） | Asynchronous Procedure Call | 子技术 |
| T1055.005 | 线程本地存储（TLS） | Thread Local Storage | 子技术 |
| T1055.008 | Ptrace 系统调用 | Ptrace System Calls | 子技术 |
| T1055.009 | Proc 内存 | Proc Memory | 子技术 |
| T1055.011 | 额外窗口内存注入 | Extra Window Memory Injection | 子技术 |
| T1055.012 | 进程镂空（Process Hollowing） | Process Hollowing | 子技术 |
| T1055.013 | 进程替身（Process Doppelgänging） | Process Doppelgänging | 子技术 |
| T1055.014 | VDSO 劫持 | VDSO Hijacking | 子技术 |
| T1055.015 | ListPlanting（列表植入） | ListPlanting | 子技术 |
| T1696 | 反自动化规避 | Anti-Automation Evasion | 技术 |
| T1696.001 | 自动化完成 CAPTCHA | Automate CAPTCHA Completion | 子技术 |
| T1696.002 | 规避 CAPTCHA | Avoid CAPTCHA | 子技术 |
| T1612 | 在主机上构建映像 | Build Image on Host | 技术 |
| T1622 | 调试器规避 | Debugger Evasion | 技术 |
| T1678 | 延迟执行 | Delay Execution | 技术 |
| T1140 | 去混淆/解码文件或信息 | Deobfuscate/Decode Files or Information | 技术 |
| T1006 | 直接卷访问 | Direct Volume Access | 技术 |
| T1480 | 执行护栏（Execution Guardrails） | Execution Guardrails | 技术 |
| T1480.001 | 环境密钥（Environmental Keying） | Environmental Keying | 子技术 |
| T1480.002 | 互斥 | Mutual Exclusion | 子技术 |
| T1211 | 利用漏洞实现隐蔽 | Exploitation for Stealth | 技术 |
| T1564 | 隐藏痕迹 | Hide Artifacts | 技术 |
| T1564.001 | 隐藏文件和目录 | Hidden Files and Directories | 子技术 |
| T1564.002 | 隐藏用户 | Hidden Users | 子技术 |
| T1564.003 | 隐藏窗口 | Hidden Window | 子技术 |
| T1564.004 | NTFS 文件属性 | NTFS File Attributes | 子技术 |
| T1564.005 | 隐藏文件系统 | Hidden File System | 子技术 |
| T1564.006 | 运行虚拟实例 | Run Virtual Instance | 子技术 |
| T1564.007 | VBA 踩踏（VBA Stomping） | VBA Stomping | 子技术 |
| T1564.008 | 邮件隐藏规则 | Email Hiding Rules | 子技术 |
| T1564.009 | 资源分叉（Resource Forking） | Resource Forking | 子技术 |
| T1564.010 | 进程参数欺骗 | Process Argument Spoofing | 子技术 |
| T1564.011 | 忽略进程中断 | Ignore Process Interrupts | 子技术 |
| T1564.012 | 文件/路径排除 | File/Path Exclusions | 子技术 |
| T1564.013 | 绑定挂载 | Bind Mounts | 子技术 |
| T1564.014 | 扩展属性 | Extended Attributes | 子技术 |
| T1070 | 痕迹清除 | Indicator Removal | 技术 |
| T1070.003 | 清除命令历史 | Clear Command History | 子技术 |
| T1070.004 | 文件删除 | File Deletion | 子技术 |
| T1070.005 | 网络共享连接移除 | Network Share Connection Removal | 子技术 |
| T1070.006 | 时间戳篡改（Timestomp） | Timestomp | 子技术 |
| T1070.007 | 清除网络连接历史与配置 | Clear Network Connection History and Configurations | 子技术 |
| T1070.008 | 清除邮箱数据 | Clear Mailbox Data | 子技术 |
| T1070.009 | 清除持久化 | Clear Persistence | 子技术 |
| T1070.010 | 重定位恶意软件 | Relocate Malware | 子技术 |
| T1202 | 间接命令执行 | Indirect Command Execution | 技术 |
| T1036 | 伪装 | Masquerading | 技术 |
| T1036.001 | 无效代码签名 | Invalid Code Signature | 子技术 |
| T1036.002 | 从右到左覆盖（Right-to-Left Override） | Right-to-Left Override | 子技术 |
| T1036.003 | 重命名合法实用工具 | Rename Legitimate Utilities | 子技术 |
| T1036.004 | 伪装任务或服务 | Masquerade Task or Service | 子技术 |
| T1036.005 | 匹配合法资源名称或位置 | Match Legitimate Resource Name or Location | 子技术 |
| T1036.006 | 文件名后空格 | Space after Filename | 子技术 |
| T1036.007 | 双重文件扩展名 | Double File Extension | 子技术 |
| T1036.008 | 伪装文件类型 | Masquerade File Type | 子技术 |
| T1036.009 | 中断进程树 | Break Process Trees | 子技术 |
| T1036.010 | 伪装账户名 | Masquerade Account Name | 子技术 |
| T1036.011 | 覆盖进程参数 | Overwrite Process Arguments | 子技术 |
| T1036.012 | 浏览器指纹 | Browser Fingerprint | 子技术 |
| T1027 | 混淆文件或信息 | Obfuscated Files or Information | 技术 |
| T1027.001 | 二进制填充 | Binary Padding | 子技术 |
| T1027.002 | 软件加壳 | Software Packing | 子技术 |
| T1027.003 | 隐写术 | Steganography | 子技术 |
| T1027.004 | 投递后编译 | Compile After Delivery | 子技术 |
| T1027.005 | 从工具中清除痕迹 | Indicator Removal from Tools | 子技术 |
| T1027.006 | HTML 走私（HTML Smuggling） | HTML Smuggling | 子技术 |
| T1027.007 | 动态 API 解析 | Dynamic API Resolution | 子技术 |
| T1027.008 | 剥离的载荷 | Stripped Payloads | 子技术 |
| T1027.009 | 嵌入式载荷 | Embedded Payloads | 子技术 |
| T1027.010 | 命令混淆 | Command Obfuscation | 子技术 |
| T1027.011 | 无文件存储 | Fileless Storage | 子技术 |
| T1027.012 | LNK 图标走私 | LNK Icon Smuggling | 子技术 |
| T1027.013 | 加密/编码文件 | Encrypted/Encoded File | 子技术 |
| T1027.014 | 多态代码 | Polymorphic Code | 子技术 |
| T1027.015 | 压缩 | Compression | 子技术 |
| T1027.016 | 垃圾代码插入 | Junk Code Insertion | 子技术 |
| T1027.017 | SVG 走私 | SVG Smuggling | 子技术 |
| T1027.018 | 不可见 Unicode 字符 | Invisible Unicode | 子技术 |
| T1620 | 反射式代码加载 | Reflective Code Loading | 技术 |
| T1014 | Rootkit | Rootkit | 技术 |
| T1679 | 选择性排除 | Selective Exclusion | 技术 |
| T1684 | 社会工程 | Social Engineering | 技术 |
| T1684.001 | 冒充 | Impersonation | 子技术 |
| T1684.002 | 邮件欺骗 | Email Spoofing | 子技术 |
| T1218 | 系统二进制代理执行 | System Binary Proxy Execution | 技术 |
| T1218.001 | 编译的 HTML 文件（CHM） | Compiled HTML File | 子技术 |
| T1218.002 | 控制面板 | Control Panel | 子技术 |
| T1218.003 | CMSTP | CMSTP | 子技术 |
| T1218.004 | InstallUtil | InstallUtil | 子技术 |
| T1218.005 | Mshta | Mshta | 子技术 |
| T1218.007 | Msiexec | Msiexec | 子技术 |
| T1218.008 | Odbcconf | Odbcconf | 子技术 |
| T1218.009 | Regsvcs/Regasm | Regsvcs/Regasm | 子技术 |
| T1218.010 | Regsvr32 | Regsvr32 | 子技术 |
| T1218.011 | Rundll32 | Rundll32 | 子技术 |
| T1218.012 | Verclsid | Verclsid | 子技术 |
| T1218.013 | Mavinject | Mavinject | 子技术 |
| T1218.014 | MMC（微软管理控制台） | MMC | 子技术 |
| T1218.015 | Electron 应用 | Electron Applications | 子技术 |
| T1216 | 系统脚本代理执行 | System Script Proxy Execution | 技术 |
| T1216.001 | PubPrn | PubPrn | 子技术 |
| T1216.002 | SyncAppvPublishingServer | SyncAppvPublishingServer | 子技术 |
| T1221 | 模板注入 | Template Injection | 技术 |
| T1535 | 未使用/不支持的云区域 | Unused/Unsupported Cloud Regions | 技术 |
| T1497 | 虚拟化/沙箱规避 | Virtualization/Sandbox Evasion | 技术 |
| T1497.001 | 系统检查 | System Checks | 子技术 |
| T1497.002 | 基于用户活动的检查 | User Activity Based Checks | 子技术 |
| T1497.003 | 基于时间的检查 | Time Based Checks | 子技术 |
| T1220 | XSL 脚本处理 | XSL Script Processing | 技术 |
| T1686 | 禁用或修改系统防火墙 | Disable or Modify System Firewall | 技术 |
| T1686.001 | 云防火墙 | Cloud Firewall | 子技术 |
| T1686.002 | 网络设备防火墙 | Network Device Firewall | 子技术 |
| T1686.003 | Windows 主机防火墙 | Windows Host Firewall | 子技术 |
| T1685 | 禁用或修改工具 | Disable or Modify Tools | 技术 |
| T1685.001 | 禁用或修改 Windows 事件日志 | Disable or Modify Windows Event Log | 子技术 |
| T1685.002 | 禁用或修改云日志 | Disable or Modify Cloud Log | 子技术 |
| T1685.003 | 修改或伪造工具界面 | Modify or Spoof Tool UI | 子技术 |
| T1685.004 | 禁用或修改 Linux 审计系统日志 | Disable or Modify Linux Audit System Log | 子技术 |
| T1685.005 | 清除 Windows 事件日志 | Clear Windows Event Logs | 子技术 |
| T1685.006 | 清除 Linux 或 Mac 系统日志 | Clear Linux or Mac System Logs | 子技术 |
| T1685.007 | 损害自主防御 | Impair Autonomous Defenses | 子技术 |
| T1689 | 降级攻击 | Downgrade Attack | 技术 |
| T1687 | 利用漏洞损害防御 | Exploitation for Defense Impairment | 技术 |
| T1222 | 文件和目录权限修改 | File and Directory Permissions Modification | 技术 |
| T1222.001 | Windows 权限 | Windows Permissions | 子技术 |
| T1222.002 | Linux 与 Mac 权限 | Linux and Mac Permissions | 子技术 |
| T1578 | 修改云计算基础设施 | Modify Cloud Compute Infrastructure | 技术 |
| T1578.001 | 创建快照 | Create Snapshot | 子技术 |
| T1578.002 | 创建云实例 | Create Cloud Instance | 子技术 |
| T1578.003 | 删除云实例 | Delete Cloud Instance | 子技术 |
| T1578.004 | 还原云实例 | Revert Cloud Instance | 子技术 |
| T1578.005 | 修改云计算配置 | Modify Cloud Compute Configurations | 子技术 |
| T1666 | 修改云资源层级 | Modify Cloud Resource Hierarchy | 技术 |
| T1601 | 修改系统映像 | Modify System Image | 技术 |
| T1601.001 | 修补系统映像 | Patch System Image | 子技术 |
| T1601.002 | 降级系统映像 | Downgrade System Image | 子技术 |
| T1599 | 网络边界桥接 | Network Boundary Bridging | 技术 |
| T1599.001 | 网络地址转换穿越 | Network Address Translation Traversal | 子技术 |
| T1647 | Plist 文件修改 | Plist File Modification | 技术 |
| T1690 | 阻止命令历史记录 | Prevent Command History Logging | 技术 |
| T1207 | 流氓域控制器 | Rogue Domain Controller | 技术 |
| T1688 | 安全模式启动 | Safe Mode Boot | 技术 |
| T1553 | 颠覆信任控制 | Subvert Trust Controls | 技术 |
| T1553.001 | 绕过 Gatekeeper | Gatekeeper Bypass | 子技术 |
| T1553.002 | 代码签名 | Code Signing | 子技术 |
| T1553.003 | SIP 与信任提供程序劫持 | SIP and Trust Provider Hijacking | 子技术 |
| T1553.004 | 安装根证书 | Install Root Certificate | 子技术 |
| T1553.005 | 绕过 Web 标记（Mark-of-the-Web） | Mark-of-the-Web Bypass | 子技术 |
| T1553.006 | 代码签名策略修改 | Code Signing Policy Modification | 子技术 |
| T1600 | 弱化加密 | Weaken Encryption | 技术 |
| T1600.001 | 缩减密钥空间 | Reduce Key Space | 子技术 |
| T1600.002 | 禁用加密硬件 | Disable Crypto Hardware | 子技术 |
| T1557 | 中间人攻击（Adversary-in-the-Middle） | Adversary-in-the-Middle | 技术 |
| T1557.001 | 名称解析投毒与 SMB 中继 | Name Resolution Poisoning and SMB Relay | 子技术 |
| T1557.002 | ARP 缓存投毒 | ARP Cache Poisoning | 子技术 |
| T1557.003 | DHCP 欺骗 | DHCP Spoofing | 子技术 |
| T1557.004 | 邪恶双胞胎（Evil Twin） | Evil Twin | 子技术 |
| T1110 | 暴力破解 | Brute Force | 技术 |
| T1110.001 | 密码猜测 | Password Guessing | 子技术 |
| T1110.002 | 密码破解 | Password Cracking | 子技术 |
| T1110.003 | 密码喷洒（Password Spraying） | Password Spraying | 子技术 |
| T1110.004 | 凭据填充（Credential Stuffing） | Credential Stuffing | 子技术 |
| T1555 | 来自密码存储的凭据 | Credentials from Password Stores | 技术 |
| T1555.001 | 钥匙串（Keychain） | Keychain | 子技术 |
| T1555.002 | Securityd 内存 | Securityd Memory | 子技术 |
| T1555.003 | 来自 Web 浏览器的凭据 | Credentials from Web Browsers | 子技术 |
| T1555.004 | Windows 凭据管理器 | Windows Credential Manager | 子技术 |
| T1555.005 | 密码管理器 | Password Managers | 子技术 |
| T1555.006 | 云密钥管理存储 | Cloud Secrets Management Stores | 子技术 |
| T1212 | 利用漏洞获取凭据 | Exploitation for Credential Access | 技术 |
| T1187 | 强制认证 | Forced Authentication | 技术 |
| T1606 | 伪造 Web 凭据 | Forge Web Credentials | 技术 |
| T1606.001 | Web Cookie | Web Cookies | 子技术 |
| T1606.002 | SAML 令牌 | SAML Tokens | 子技术 |
| T1056 | 输入捕获 | Input Capture | 技术 |
| T1056.001 | 键盘记录 | Keylogging | 子技术 |
| T1056.002 | GUI 输入捕获 | GUI Input Capture | 子技术 |
| T1056.003 | Web 门户捕获 | Web Portal Capture | 子技术 |
| T1056.004 | 凭据 API 挂钩 | Credential API Hooking | 子技术 |
| T1111 | 多因素认证拦截 | Multi-Factor Authentication Interception | 技术 |
| T1621 | 多因素认证请求生成 | Multi-Factor Authentication Request Generation | 技术 |
| T1040 | 网络嗅探 | Network Sniffing | 技术 |
| T1003 | 操作系统凭据转储 | OS Credential Dumping | 技术 |
| T1003.001 | LSASS 内存 | LSASS Memory | 子技术 |
| T1003.002 | 安全账户管理器（SAM） | Security Account Manager | 子技术 |
| T1003.003 | NTDS | NTDS | 子技术 |
| T1003.004 | LSA 机密 | LSA Secrets | 子技术 |
| T1003.005 | 缓存的域凭据 | Cached Domain Credentials | 子技术 |
| T1003.006 | DCSync | DCSync | 子技术 |
| T1003.007 | Proc 文件系统 | Proc Filesystem | 子技术 |
| T1003.008 | /etc/passwd 与 /etc/shadow | /etc/passwd and /etc/shadow | 子技术 |
| T1528 | 窃取应用程序访问令牌 | Steal Application Access Token | 技术 |
| T1697 | 窃取应用程序专用密码 | Steal Application Specific Passwords | 技术 |
| T1649 | 窃取或伪造认证证书 | Steal or Forge Authentication Certificates | 技术 |
| T1558 | 窃取或伪造 Kerberos 票据 | Steal or Forge Kerberos Tickets | 技术 |
| T1558.001 | 黄金票据（Golden Ticket） | Golden Ticket | 子技术 |
| T1558.002 | 白银票据（Silver Ticket） | Silver Ticket | 子技术 |
| T1558.003 | Kerberoasting（Kerberos 票据爆破） | Kerberoasting | 子技术 |
| T1558.004 | AS-REP 烘焙（AS-REP Roasting） | AS-REP Roasting | 子技术 |
| T1558.005 | Ccache 文件 | Ccache Files | 子技术 |
| T1539 | 窃取 Web 会话 Cookie | Steal Web Session Cookie | 技术 |
| T1552 | 不安全凭据 | Unsecured Credentials | 技术 |
| T1552.001 | 文件中的凭据 | Credentials In Files | 子技术 |
| T1552.002 | 注册表中的凭据 | Credentials in Registry | 子技术 |
| T1552.003 | Shell 历史 | Shell History | 子技术 |
| T1552.004 | 私钥 | Private Keys | 子技术 |
| T1552.005 | 云实例元数据 API | Cloud Instance Metadata API | 子技术 |
| T1552.006 | 组策略首选项 | Group Policy Preferences | 子技术 |
| T1552.007 | 容器 API | Container API | 子技术 |
| T1552.008 | 聊天消息 | Chat Messages | 子技术 |
| T1087 | 账户发现 | Account Discovery | 技术 |
| T1087.001 | 本地账户 | Local Account | 子技术 |
| T1087.002 | 域账户 | Domain Account | 子技术 |
| T1087.003 | 邮件账户 | Email Account | 子技术 |
| T1087.004 | 云账户 | Cloud Account | 子技术 |
| T1010 | 应用窗口发现 | Application Window Discovery | 技术 |
| T1217 | 浏览器信息发现 | Browser Information Discovery | 技术 |
| T1580 | 云基础设施发现 | Cloud Infrastructure Discovery | 技术 |
| T1538 | 云服务仪表板 | Cloud Service Dashboard | 技术 |
| T1526 | 云服务发现 | Cloud Service Discovery | 技术 |
| T1619 | 云存储对象发现 | Cloud Storage Object Discovery | 技术 |
| T1613 | 容器与资源发现 | Container and Resource Discovery | 技术 |
| T1652 | 设备驱动程序发现 | Device Driver Discovery | 技术 |
| T1482 | 域信任发现 | Domain Trust Discovery | 技术 |
| T1083 | 文件和目录发现 | File and Directory Discovery | 技术 |
| T1615 | 组策略发现 | Group Policy Discovery | 技术 |
| T1680 | 本地存储发现 | Local Storage Discovery | 技术 |
| T1654 | 日志枚举 | Log Enumeration | 技术 |
| T1046 | 网络服务发现 | Network Service Discovery | 技术 |
| T1135 | 网络共享发现 | Network Share Discovery | 技术 |
| T1201 | 密码策略发现 | Password Policy Discovery | 技术 |
| T1120 | 外围设备发现 | Peripheral Device Discovery | 技术 |
| T1069 | 权限组发现 | Permission Groups Discovery | 技术 |
| T1069.001 | 本地组 | Local Groups | 子技术 |
| T1069.002 | 域组 | Domain Groups | 子技术 |
| T1069.003 | 云组 | Cloud Groups | 子技术 |
| T1057 | 进程发现 | Process Discovery | 技术 |
| T1012 | 查询注册表 | Query Registry | 技术 |
| T1018 | 远程系统发现 | Remote System Discovery | 技术 |
| T1518 | 软件发现 | Software Discovery | 技术 |
| T1518.001 | 安全软件发现 | Security Software Discovery | 子技术 |
| T1518.002 | 备份软件发现 | Backup Software Discovery | 子技术 |
| T1082 | 系统信息发现 | System Information Discovery | 技术 |
| T1614 | 系统位置发现 | System Location Discovery | 技术 |
| T1614.001 | 系统语言发现 | System Language Discovery | 子技术 |
| T1016 | 系统网络配置发现 | System Network Configuration Discovery | 技术 |
| T1016.001 | 互联网连接发现 | Internet Connection Discovery | 子技术 |
| T1016.002 | Wi-Fi 发现 | Wi-Fi Discovery | 子技术 |
| T1049 | 系统网络连接发现 | System Network Connections Discovery | 技术 |
| T1033 | 系统所有者/用户发现 | System Owner/User Discovery | 技术 |
| T1007 | 系统服务发现 | System Service Discovery | 技术 |
| T1124 | 系统时间发现 | System Time Discovery | 技术 |
| T1673 | 虚拟机发现 | Virtual Machine Discovery | 技术 |
| T1210 | 利用远程服务 | Exploitation of Remote Services | 技术 |
| T1534 | 内部鱼叉式钓鱼 | Internal Spearphishing | 技术 |
| T1570 | 横向工具传输 | Lateral Tool Transfer | 技术 |
| T1563 | 远程服务会话劫持 | Remote Service Session Hijacking | 技术 |
| T1563.001 | SSH 劫持 | SSH Hijacking | 子技术 |
| T1563.002 | RDP 劫持 | RDP Hijacking | 子技术 |
| T1021 | 远程服务 | Remote Services | 技术 |
| T1021.001 | 远程桌面协议（RDP） | Remote Desktop Protocol | 子技术 |
| T1021.002 | SMB/Windows 管理共享 | SMB/Windows Admin Shares | 子技术 |
| T1021.003 | 分布式组件对象模型（DCOM） | Distributed Component Object Model | 子技术 |
| T1021.004 | SSH | SSH | 子技术 |
| T1021.005 | VNC | VNC | 子技术 |
| T1021.006 | Windows 远程管理（WinRM） | Windows Remote Management | 子技术 |
| T1021.007 | 云服务 | Cloud Services | 子技术 |
| T1021.008 | 直接云虚拟机连接 | Direct Cloud VM Connections | 子技术 |
| T1080 | 污染共享内容 | Taint Shared Content | 技术 |
| T1550 | 使用替代认证材料 | Use Alternate Authentication Material | 技术 |
| T1550.001 | 应用程序访问令牌 | Application Access Token | 子技术 |
| T1550.002 | 哈希传递（Pass the Hash） | Pass the Hash | 子技术 |
| T1550.003 | 票据传递（Pass the Ticket） | Pass the Ticket | 子技术 |
| T1550.004 | Web 会话 Cookie | Web Session Cookie | 子技术 |
| T1560 | 归档收集的数据 | Archive Collected Data | 技术 |
| T1560.001 | 通过实用工具归档 | Archive via Utility | 子技术 |
| T1560.002 | 通过库归档 | Archive via Library | 子技术 |
| T1560.003 | 通过自定义方法归档 | Archive via Custom Method | 子技术 |
| T1123 | 音频捕获 | Audio Capture | 技术 |
| T1119 | 自动化收集 | Automated Collection | 技术 |
| T1185 | 浏览器会话劫持 | Browser Session Hijacking | 技术 |
| T1115 | 剪贴板数据 | Clipboard Data | 技术 |
| T1530 | 来自云存储的数据 | Data from Cloud Storage | 技术 |
| T1602 | 来自配置存储库的数据 | Data from Configuration Repository | 技术 |
| T1602.001 | SNMP（MIB 转储） | SNMP (MIB Dump) | 子技术 |
| T1602.002 | 网络设备配置转储 | Network Device Configuration Dump | 子技术 |
| T1213 | 来自信息存储库的数据 | Data from Information Repositories | 技术 |
| T1213.001 | Confluence | Confluence | 子技术 |
| T1213.002 | SharePoint | Sharepoint | 子技术 |
| T1213.003 | 代码仓库 | Code Repositories | 子技术 |
| T1213.004 | 客户关系管理软件 | Customer Relationship Management Software | 子技术 |
| T1213.005 | 消息应用程序 | Messaging Applications | 子技术 |
| T1213.006 | 数据库 | Databases | 子技术 |
| T1005 | 来自本地系统的数据 | Data from Local System | 技术 |
| T1039 | 来自网络共享驱动器的数据 | Data from Network Shared Drive | 技术 |
| T1025 | 来自可移动介质的数据 | Data from Removable Media | 技术 |
| T1074 | 暂存数据 | Data Staged | 技术 |
| T1074.001 | 本地数据暂存 | Local Data Staging | 子技术 |
| T1074.002 | 远程数据暂存 | Remote Data Staging | 子技术 |
| T1114 | 邮件收集 | Email Collection | 技术 |
| T1114.001 | 本地邮件收集 | Local Email Collection | 子技术 |
| T1114.002 | 远程邮件收集 | Remote Email Collection | 子技术 |
| T1114.003 | 邮件转发规则 | Email Forwarding Rule | 子技术 |
| T1113 | 屏幕捕获 | Screen Capture | 技术 |
| T1125 | 视频捕获 | Video Capture | 技术 |
| T1071 | 应用层协议 | Application Layer Protocol | 技术 |
| T1071.001 | Web 协议 | Web Protocols | 子技术 |
| T1071.002 | 文件传输协议 | File Transfer Protocols | 子技术 |
| T1071.003 | 邮件协议 | Mail Protocols | 子技术 |
| T1071.004 | DNS | DNS | 子技术 |
| T1071.005 | 发布/订阅协议 | Publish/Subscribe Protocols | 子技术 |
| T1092 | 通过可移动介质通信 | Communication Through Removable Media | 技术 |
| T1132 | 数据编码 | Data Encoding | 技术 |
| T1132.001 | 标准编码 | Standard Encoding | 子技术 |
| T1132.002 | 非标准编码 | Non-Standard Encoding | 子技术 |
| T1001 | 数据混淆 | Data Obfuscation | 技术 |
| T1001.001 | 垃圾数据 | Junk Data | 子技术 |
| T1001.002 | 隐写术 | Steganography | 子技术 |
| T1001.003 | 协议或服务冒充 | Protocol or Service Impersonation | 子技术 |
| T1568 | 动态解析 | Dynamic Resolution | 技术 |
| T1568.001 | 快速通量 DNS（Fast Flux DNS） | Fast Flux DNS | 子技术 |
| T1568.002 | 域名生成算法（DGA） | Domain Generation Algorithms | 子技术 |
| T1568.003 | DNS 计算 | DNS Calculation | 子技术 |
| T1573 | 加密通道 | Encrypted Channel | 技术 |
| T1573.001 | 对称密码学 | Symmetric Cryptography | 子技术 |
| T1573.002 | 非对称密码学 | Asymmetric Cryptography | 子技术 |
| T1008 | 回退通道 | Fallback Channels | 技术 |
| T1665 | 隐藏基础设施 | Hide Infrastructure | 技术 |
| T1105 | 入侵工具传输 | Ingress Tool Transfer | 技术 |
| T1104 | 多阶段通道 | Multi-Stage Channels | 技术 |
| T1095 | 非应用层协议 | Non-Application Layer Protocol | 技术 |
| T1571 | 非标准端口 | Non-Standard Port | 技术 |
| T1572 | 协议隧道 | Protocol Tunneling | 技术 |
| T1090 | 代理 | Proxy | 技术 |
| T1090.001 | 内部代理 | Internal Proxy | 子技术 |
| T1090.002 | 外部代理 | External Proxy | 子技术 |
| T1090.003 | 多跳代理 | Multi-hop Proxy | 子技术 |
| T1090.004 | 域前置（Domain Fronting） | Domain Fronting | 子技术 |
| T1219 | 远程访问工具 | Remote Access Tools | 技术 |
| T1219.001 | IDE 隧道 | IDE Tunneling | 子技术 |
| T1219.002 | 远程桌面软件 | Remote Desktop Software | 子技术 |
| T1219.003 | 远程访问硬件 | Remote Access Hardware | 子技术 |
| T1102 | Web 服务 | Web Service | 技术 |
| T1102.001 | 死信箱解析器（Dead Drop Resolver） | Dead Drop Resolver | 子技术 |
| T1102.002 | 双向通信 | Bidirectional Communication | 子技术 |
| T1102.003 | 单向通信 | One-Way Communication | 子技术 |
| T1700 | AI 赋能的窃取（AI-Enabled Exfiltration） | AI-Enabled Exfiltration | 技术 |
| T1020 | 自动化外传 | Automated Exfiltration | 技术 |
| T1020.001 | 流量复制 | Traffic Duplication | 子技术 |
| T1030 | 数据传输大小限制 | Data Transfer Size Limits | 技术 |
| T1048 | 通过替代协议外传 | Exfiltration Over Alternative Protocol | 技术 |
| T1048.001 | 通过对称加密的非 C2 协议外传 | Exfiltration Over Symmetric Encrypted Non-C2 Protocol | 子技术 |
| T1048.002 | 通过非对称加密的非 C2 协议外传 | Exfiltration Over Asymmetric Encrypted Non-C2 Protocol | 子技术 |
| T1048.003 | 通过未加密的非 C2 协议外传 | Exfiltration Over Unencrypted Non-C2 Protocol | 子技术 |
| T1041 | 通过 C2 通道外传 | Exfiltration Over C2 Channel | 技术 |
| T1011 | 通过其他网络介质外传 | Exfiltration Over Other Network Medium | 技术 |
| T1011.001 | 通过蓝牙外传 | Exfiltration Over Bluetooth | 子技术 |
| T1052 | 通过物理介质外传 | Exfiltration Over Physical Medium | 技术 |
| T1052.001 | 通过 USB 外传 | Exfiltration over USB | 子技术 |
| T1567 | 通过 Web 服务外传 | Exfiltration Over Web Service | 技术 |
| T1567.001 | 外传到代码仓库 | Exfiltration to Code Repository | 子技术 |
| T1567.002 | 外传到云存储 | Exfiltration to Cloud Storage | 子技术 |
| T1567.003 | 外传到文本存储站点 | Exfiltration to Text Storage Sites | 子技术 |
| T1567.004 | 通过 Webhook 外传 | Exfiltration Over Webhook | 子技术 |
| T1029 | 计划传输 | Scheduled Transfer | 技术 |
| T1537 | 传输数据到云账户 | Transfer Data to Cloud Account | 技术 |
| T1531 | 账户访问移除 | Account Access Removal | 技术 |
| T1485 | 数据销毁 | Data Destruction | 技术 |
| T1485.001 | 生命周期触发的删除 | Lifecycle-Triggered Deletion | 子技术 |
| T1486 | 为产生影响而加密数据 | Data Encrypted for Impact | 技术 |
| T1565 | 数据操纵 | Data Manipulation | 技术 |
| T1565.001 | 存储数据操纵 | Stored Data Manipulation | 子技术 |
| T1565.002 | 传输中数据操纵 | Transmitted Data Manipulation | 子技术 |
| T1565.003 | 运行时数据操纵 | Runtime Data Manipulation | 子技术 |
| T1491 | 篡改网页 | Defacement | 技术 |
| T1491.001 | 内部篡改 | Internal Defacement | 子技术 |
| T1491.002 | 外部篡改 | External Defacement | 子技术 |
| T1561 | 磁盘擦除 | Disk Wipe | 技术 |
| T1561.001 | 磁盘内容擦除 | Disk Content Wipe | 子技术 |
| T1561.002 | 磁盘结构擦除 | Disk Structure Wipe | 子技术 |
| T1667 | 邮件轰炸 | Email Bombing | 技术 |
| T1499 | 端点拒绝服务 | Endpoint Denial of Service | 技术 |
| T1499.001 | 操作系统耗尽型洪泛 | OS Exhaustion Flood | 子技术 |
| T1499.002 | 服务耗尽型洪泛 | Service Exhaustion Flood | 子技术 |
| T1499.003 | 应用耗尽型洪泛 | Application Exhaustion Flood | 子技术 |
| T1499.004 | 应用程序或系统利用 | Application or System Exploitation | 子技术 |
| T1657 | 金融盗窃 | Financial Theft | 技术 |
| T1495 | 固件损坏 | Firmware Corruption | 技术 |
| T1490 | 抑制系统恢复 | Inhibit System Recovery | 技术 |
| T1498 | 网络拒绝服务 | Network Denial of Service | 技术 |
| T1498.001 | 直接网络洪泛 | Direct Network Flood | 子技术 |
| T1498.002 | 反射放大 | Reflection Amplification | 子技术 |
| T1496 | 资源劫持 | Resource Hijacking | 技术 |
| T1496.001 | 计算资源劫持 | Compute Hijacking | 子技术 |
| T1496.002 | 带宽劫持 | Bandwidth Hijacking | 子技术 |
| T1496.003 | SMS 泵送（SMS Pumping） | SMS Pumping | 子技术 |
| T1496.004 | 云服务劫持 | Cloud Service Hijacking | 子技术 |
| T1489 | 服务停止 | Service Stop | 技术 |
| T1529 | 系统关闭/重启 | System Shutdown/Reboot | 技术 |

---

### 1.2 移动（Mobile）矩阵

**战术（Tactic）**

| 中文名称 | 英文名称 | ID |
|---|---|---|
| 初始访问 | Initial Access | TA0027 |
| 执行 | Execution | TA0041 |
| 持久化 | Persistence | TA0028 |
| 权限提升 | Privilege Escalation | TA0029 |
| 防御规避 | Defense Evasion | TA0030 |
| 凭据访问 | Credential Access | TA0031 |
| 发现 | Discovery | TA0032 |
| 横向移动 | Lateral Movement | TA0033 |
| 收集 | Collection | TA0035 |
| 命令与控制 | Command and Control | TA0037 |
| 外传 | Exfiltration | TA0036 |
| 影响 | Impact | TA0034 |

**技术（Technique）与子技术（Sub-technique）**

| ID | 中文名称 | 英文名称 | 层级 |
|---|---|---|---|
| T1661 | 应用程序版本控制 | Application Versioning | 技术 |
| T1476 | 通过其他方式投递恶意应用 | Deliver Malicious Application via Other Means | 技术 |
| T1456 | 网页挂马攻陷 | Drive-By Compromise | 技术 |
| T1664 | 利用漏洞实现初始访问 | Exploitation for Initial Access | 技术 |
| T1461 | 锁屏绕过 | Lockscreen Bypass | 技术 |
| T1660 | 钓鱼 | Phishing | 技术 |
| T1458 | 通过可移动介质复制 | Replication Through Removable Media | 技术 |
| T1451 | SIM 卡交换 | SIM Card Swap | 技术 |
| T1474 | 供应链攻陷 | Supply Chain Compromise | 技术 |
| T1474.001 | 攻陷软件依赖与开发工具 | Compromise Software Dependencies and Development Tools | 子技术 |
| T1474.002 | 攻陷硬件供应链 | Compromise Hardware Supply Chain | 子技术 |
| T1474.003 | 攻陷软件供应链 | Compromise Software Supply Chain | 子技术 |
| T1623 | 命令与脚本解释器 | Command and Scripting Interpreter | 技术 |
| T1623.001 | Unix Shell | Unix Shell | 子技术 |
| T1658 | 利用漏洞实现客户端执行 | Exploitation for Client Execution | 技术 |
| T1575 | 原生 API | Native API | 技术 |
| T1603 | 计划任务/作业 | Scheduled Task/Job | 技术 |
| T1398 | 引导或登录初始化脚本 | Boot or Logon Initialization Scripts | 技术 |
| T1577 | 攻陷应用程序可执行文件 | Compromise Application Executable | 技术 |
| T1645 | 攻陷客户端软件二进制文件 | Compromise Client Software Binary | 技术 |
| T1624 | 事件触发执行 | Event Triggered Execution | 技术 |
| T1624.001 | 广播接收器 | Broadcast Receivers | 子技术 |
| T1541 | 前台持久化 | Foreground Persistence | 技术 |
| T1625 | 劫持执行流程 | Hijack Execution Flow | 技术 |
| T1625.001 | 系统运行时 API 劫持 | System Runtime API Hijacking | 子技术 |
| T1676 | 关联设备 | Linked Devices | 技术 |
| T1626 | 滥用提权控制机制 | Abuse Elevation Control Mechanism | 技术 |
| T1626.001 | 设备管理员权限 | Device Administrator Permissions | 子技术 |
| T1404 | 利用漏洞实现权限提升 | Exploitation for Privilege Escalation | 技术 |
| T1631 | 进程注入 | Process Injection | 技术 |
| T1631.001 | Ptrace 系统调用 | Ptrace System Calls | 子技术 |
| T1407 | 运行时下载新代码 | Download New Code at Runtime | 技术 |
| T1627 | 执行护栏（Execution Guardrails） | Execution Guardrails | 技术 |
| T1627.001 | 地理围栏 | Geofencing | 子技术 |
| T1628 | 隐藏痕迹 | Hide Artifacts | 技术 |
| T1628.001 | 隐藏应用程序图标 | Suppress Application Icon | 子技术 |
| T1628.002 | 用户规避 | User Evasion | 子技术 |
| T1628.003 | 隐藏多媒体文件 | Conceal Multimedia Files | 子技术 |
| T1617 | 挂钩（Hooking） | Hooking | 技术 |
| T1629 | 损害防御 | Impair Defenses | 技术 |
| T1629.001 | 阻止应用程序移除 | Prevent Application Removal | 子技术 |
| T1629.002 | 设备锁定 | Device Lockout | 子技术 |
| T1629.003 | 禁用或修改工具 | Disable or Modify Tools | 子技术 |
| T1630 | 在主机上清除痕迹 | Indicator Removal on Host | 技术 |
| T1630.001 | 卸载恶意应用 | Uninstall Malicious Application | 子技术 |
| T1630.002 | 文件删除 | File Deletion | 子技术 |
| T1630.003 | 伪装越狱/破解迹象 | Disguise Root/Jailbreak Indicators | 子技术 |
| T1516 | 输入注入 | Input Injection | 技术 |
| T1655 | 伪装 | Masquerading | 技术 |
| T1655.001 | 匹配合法名称或位置 | Match Legitimate Name or Location | 子技术 |
| T1406 | 混淆文件或信息 | Obfuscated Files or Information | 技术 |
| T1406.001 | 隐写术 | Steganography | 子技术 |
| T1406.002 | 软件加壳 | Software Packing | 子技术 |
| T1604 | 通过受害者代理 | Proxy Through Victim | 技术 |
| T1632 | 颠覆信任控制 | Subvert Trust Controls | 技术 |
| T1632.001 | 代码签名策略修改 | Code Signing Policy Modification | 子技术 |
| T1670 | 虚拟化解决方案 | Virtualization Solution | 技术 |
| T1633 | 虚拟化/沙箱规避 | Virtualization/Sandbox Evasion | 技术 |
| T1633.001 | 系统检查 | System Checks | 子技术 |
| T1453 | 滥用辅助功能 | Abuse Accessibility Features | 技术 |
| T1517 | 访问通知 | Access Notifications | 技术 |
| T1414 | 剪贴板数据 | Clipboard Data | 技术 |
| T1634 | 来自密码存储的凭据 | Credentials from Password Store | 技术 |
| T1634.001 | 钥匙串（Keychain） | Keychain | 子技术 |
| T1417 | 输入捕获 | Input Capture | 技术 |
| T1417.001 | 键盘记录 | Keylogging | 子技术 |
| T1417.002 | GUI 输入捕获 | GUI Input Capture | 子技术 |
| T1635 | 窃取应用程序访问令牌 | Steal Application Access Token | 技术 |
| T1635.001 | URI 劫持 | URI Hijacking | 子技术 |
| T1420 | 文件和目录发现 | File and Directory Discovery | 技术 |
| T1430 | 位置追踪 | Location Tracking | 技术 |
| T1430.001 | 远程设备管理服务 | Remote Device Management Services | 子技术 |
| T1430.002 | 冒充 SS7 节点 | Impersonate SS7 Nodes | 子技术 |
| T1423 | 网络服务扫描 | Network Service Scanning | 技术 |
| T1424 | 进程发现 | Process Discovery | 技术 |
| T1418 | 软件发现 | Software Discovery | 技术 |
| T1418.001 | 安全软件发现 | Security Software Discovery | 子技术 |
| T1426 | 系统信息发现 | System Information Discovery | 技术 |
| T1422 | 系统网络配置发现 | System Network Configuration Discovery | 技术 |
| T1422.001 | 互联网连接发现 | Internet Connection Discovery | 子技术 |
| T1422.002 | Wi-Fi 发现 | Wi-Fi Discovery | 子技术 |
| T1421 | 系统网络连接发现 | System Network Connections Discovery | 技术 |
| T1428 | 利用远程服务 | Exploitation of Remote Services | 技术 |
| T1638 | 中间人攻击（Adversary-in-the-Middle） | Adversary-in-the-Middle | 技术 |
| T1532 | 归档收集的数据 | Archive Collected Data | 技术 |
| T1429 | 音频捕获 | Audio Capture | 技术 |
| T1616 | 调用控制 | Call Control | 技术 |
| T1533 | 来自本地系统的数据 | Data from Local System | 技术 |
| T1636 | 受保护用户数据 | Protected User Data | 技术 |
| T1636.001 | 日历条目 | Calendar Entries | 子技术 |
| T1636.002 | 通话记录 | Call Log | 子技术 |
| T1636.003 | 联系人列表 | Contact List | 子技术 |
| T1636.004 | SMS 消息 | SMS Messages | 子技术 |
| T1636.005 | 账户 | Accounts | 子技术 |
| T1513 | 屏幕捕获 | Screen Capture | 技术 |
| T1409 | 存储的应用程序数据 | Stored Application Data | 技术 |
| T1512 | 视频捕获 | Video Capture | 技术 |
| T1437 | 应用层协议 | Application Layer Protocol | 技术 |
| T1437.001 | Web 协议 | Web Protocols | 子技术 |
| T1637 | 动态解析 | Dynamic Resolution | 技术 |
| T1637.001 | 域名生成算法（DGA） | Domain Generation Algorithms | 子技术 |
| T1521 | 加密通道 | Encrypted Channel | 技术 |
| T1521.001 | 对称密码学 | Symmetric Cryptography | 子技术 |
| T1521.002 | 非对称密码学 | Asymmetric Cryptography | 子技术 |
| T1521.003 | SSL 固定（SSL Pinning） | SSL Pinning | 子技术 |
| T1544 | 入侵工具传输 | Ingress Tool Transfer | 技术 |
| T1509 | 非标准端口 | Non-Standard Port | 技术 |
| T1644 | 带外数据 | Out of Band Data | 技术 |
| T1663 | 远程访问软件 | Remote Access Software | 技术 |
| T1481 | Web 服务 | Web Service | 技术 |
| T1481.001 | 死信箱解析器（Dead Drop Resolver） | Dead Drop Resolver | 子技术 |
| T1481.002 | 双向通信 | Bidirectional Communication | 子技术 |
| T1481.003 | 单向通信 | One-Way Communication | 子技术 |
| T1639 | 通过替代协议外传 | Exfiltration Over Alternative Protocol | 技术 |
| T1639.001 | 通过未加密的非 C2 协议外传 | Exfiltration Over Unencrypted Non-C2 Protocol | 子技术 |
| T1646 | 通过 C2 通道外传 | Exfiltration Over C2 Channel | 技术 |
| T1640 | 账户访问移除 | Account Access Removal | 技术 |
| T1662 | 数据销毁 | Data Destruction | 技术 |
| T1471 | 为产生影响而加密数据 | Data Encrypted for Impact | 技术 |
| T1641 | 数据操纵 | Data Manipulation | 技术 |
| T1641.001 | 传输中数据操纵 | Transmitted Data Manipulation | 子技术 |
| T1642 | 端点拒绝服务 | Endpoint Denial of Service | 技术 |
| T1643 | 从受害者生成流量 | Generate Traffic from Victim | 技术 |
| T1464 | 网络拒绝服务 | Network Denial of Service | 技术 |
| T1582 | SMS 控制 | SMS Control | 技术 |

---

### 1.3 工业控制系统（ICS）矩阵

**战术（Tactic）**

| 中文名称 | 英文名称 | ID |
|---|---|---|
| 初始访问 | Initial Access | TA0108 |
| 执行 | Execution | TA0104 |
| 持久化 | Persistence | TA0110 |
| 权限提升 | Privilege Escalation | TA0111 |
| 规避 | Evasion | TA0103 |
| 发现 | Discovery | TA0102 |
| 横向移动 | Lateral Movement | TA0109 |
| 收集 | Collection | TA0100 |
| 命令与控制 | Command and Control | TA0101 |
| 抑制响应功能 | Inhibit Response Function | TA0107 |
| 损害过程控制 | Impair Process Control | TA0106 |
| 影响 | Impact | TA0105 |

**技术（Technique）与子技术（Sub-technique）**

| ID | 中文名称 | 英文名称 | 层级 |
|---|---|---|---|
| T0817 | 网页挂马攻陷 | Drive-by Compromise | 技术 |
| T0819 | 利用面向公众的应用程序 | Exploit Public-Facing Application | 技术 |
| T0866 | 利用远程服务 | Exploitation of Remote Services | 技术 |
| T0822 | 外部远程服务 | External Remote Services | 技术 |
| T0883 | 可访问互联网的设备 | Internet Accessible Device | 技术 |
| T0886 | 远程服务 | Remote Services | 技术 |
| T0847 | 通过可移动介质复制 | Replication Through Removable Media | 技术 |
| T0848 | 流氓主站 | Rogue Master | 技术 |
| T0865 | 鱼叉式钓鱼附件 | Spearphishing Attachment | 技术 |
| T0862 | 供应链攻陷 | Supply Chain Compromise | 技术 |
| T0864 | 瞬态网络资产 | Transient Cyber Asset | 技术 |
| T0860 | 无线攻陷 | Wireless Compromise | 技术 |
| T0895 | 自动运行映像 | Autorun Image | 技术 |
| T0858 | 更改运行模式 | Change Operating Mode | 技术 |
| T1701 | 命令与脚本解释器 | Command and Scripting Interpreter | 技术 |
| T1701.001 | PowerShell | PowerShell | 子技术 |
| T1701.002 | Windows 命令 Shell | Windows Command Shell | 子技术 |
| T1701.003 | Unix Shell | Unix Shell | 子技术 |
| T1701.004 | Visual Basic | Visual Basic | 子技术 |
| T1701.005 | Python | Python | 子技术 |
| T1701.006 | JavaScript | JavaScript | 子技术 |
| T0871 | 通过 API 执行 | Execution through API | 技术 |
| T0823 | 图形用户界面 | Graphical User Interface | 技术 |
| T0874 | 挂钩（Hooking） | Hooking | 技术 |
| T0821 | 修改控制器任务 | Modify Controller Tasking | 技术 |
| T0834 | 原生 API | Native API | 技术 |
| T0863 | 用户执行 | User Execution | 技术 |
| T1694 | 不安全凭据 | Insecure Credentials | 技术 |
| T1694.001 | 默认凭据 | Default Credentials | 子技术 |
| T1694.002 | 硬编码凭据 | Hardcoded Credentials | 子技术 |
| T1693 | 修改固件 | Modify Firmware | 技术 |
| T1693.001 | 系统固件 | System Firmware | 子技术 |
| T1693.002 | 模块固件 | Module Firmware | 子技术 |
| T0889 | 修改程序 | Modify Program | 技术 |
| T0873 | 项目文件感染 | Project File Infection | 技术 |
| T0873.001 | 西门子项目文件格式 | Siemens Project File Format | 子技术 |
| T0859 | 有效账户 | Valid Accounts | 技术 |
| T0890 | 利用漏洞实现权限提升 | Exploitation for Privilege Escalation | 技术 |
| T0820 | 利用漏洞规避 | Exploitation for Evasion | 技术 |
| T0872 | 在主机上清除痕迹 | Indicator Removal on Host | 技术 |
| T0849 | 伪装 | Masquerading | 技术 |
| T0851 | Rootkit | Rootkit | 技术 |
| T0894 | 系统二进制代理执行 | System Binary Proxy Execution | 技术 |
| T1692 | 未授权消息 | Unauthorized Message | 技术 |
| T1692.001 | 命令消息 | Command Message | 子技术 |
| T1692.002 | 报告消息 | Reporting Message | 子技术 |
| T0840 | 网络连接枚举 | Network Connection Enumeration | 技术 |
| T0842 | 网络嗅探 | Network Sniffing | 技术 |
| T0846 | 远程系统发现 | Remote System Discovery | 技术 |
| T0846.001 | 端口扫描 | Port Scan | 子技术 |
| T0846.002 | 广播发现 | Broadcast Discovery | 子技术 |
| T0846.003 | 组播发现 | Multicast Discovery | 子技术 |
| T0888 | 远程系统信息发现 | Remote System Information Discovery | 技术 |
| T0887 | 无线嗅探 | Wireless Sniffing | 技术 |
| T0867 | 横向工具传输 | Lateral Tool Transfer | 技术 |
| T0843 | 程序下载 | Program Download | 技术 |
| T0843.001 | 全部下载 | Download All | 子技术 |
| T0843.002 | 在线编辑 | Online Edit | 子技术 |
| T0843.003 | 程序追加 | Program Append | 子技术 |
| T0830 | 中间人攻击（Adversary-in-the-Middle） | Adversary-in-the-Middle | 技术 |
| T0802 | 自动化收集 | Automated Collection | 技术 |
| T0811 | 来自信息存储库的数据 | Data from Information Repositories | 技术 |
| T0893 | 来自本地系统的数据 | Data from Local System | 技术 |
| T0868 | 检测运行模式 | Detect Operating Mode | 技术 |
| T0877 | I/O 映像 | I/O Image | 技术 |
| T0801 | 监控进程状态 | Monitor Process State | 技术 |
| T0861 | 点与标签识别 | Point & Tag Identification | 技术 |
| T0845 | 程序上传 | Program Upload | 技术 |
| T0852 | 屏幕捕获 | Screen Capture | 技术 |
| T0885 | 常用端口 | Commonly Used Port | 技术 |
| T0884 | 连接代理 | Connection Proxy | 技术 |
| T0869 | 标准应用层协议 | Standard Application Layer Protocol | 技术 |
| T0869.001 | DNS | DNS | 子技术 |
| T0869.002 | 发布/订阅协议 | Publish/Subscribe Protocols | 子技术 |
| T0800 | 激活固件更新模式 | Activate Firmware Update Mode | 技术 |
| T0878 | 告警抑制 | Alarm Suppression | 技术 |
| T1695 | 阻断通信 | Block Communications | 技术 |
| T1695.001 | 串行 COM | Serial COM | 子技术 |
| T1695.002 | 以太网 | Ethernet | 子技术 |
| T1695.003 | Wi-Fi | Wi-Fi | 子技术 |
| T1691 | 阻断运营技术消息 | Block Operational Technology Message | 技术 |
| T1691.001 | 命令消息 | Command Message | 子技术 |
| T1691.002 | 报告消息 | Reporting Message | 子技术 |
| T0892 | 更改凭据 | Change Credential | 技术 |
| T0809 | 数据销毁 | Data Destruction | 技术 |
| T0814 | 拒绝服务 | Denial of Service | 技术 |
| T0816 | 设备重启/关闭 | Device Restart/Shutdown | 技术 |
| T0835 | 操纵 I/O 映像 | Manipulate I/O Image | 技术 |
| T0838 | 修改告警设置 | Modify Alarm Settings | 技术 |
| T0881 | 服务停止 | Service Stop | 技术 |
| T0806 | 暴力破解 I/O | Brute Force I/O | 技术 |
| T0836 | 修改参数 | Modify Parameter | 技术 |
| T0879 | 财产损坏 | Damage to Property | 技术 |
| T0813 | 控制拒绝 | Denial of Control | 技术 |
| T0815 | 视图拒绝 | Denial of View | 技术 |
| T0826 | 可用性丧失 | Loss of Availability | 技术 |
| T0827 | 控制丧失 | Loss of Control | 技术 |
| T0828 | 生产力与收入损失 | Loss of Productivity and Revenue | 技术 |
| T0837 | 防护丧失 | Loss of Protection | 技术 |
| T0880 | 安全丧失 | Loss of Safety | 技术 |
| T0829 | 视图丧失 | Loss of View | 技术 |
| T0831 | 操纵控制 | Manipulation of Control | 技术 |
| T0832 | 操纵视图 | Manipulation of View | 技术 |
| T0882 | 窃取运营信息 | Theft of Operational Information | 技术 |

---

## 二、战术（Tactics）

### 2.1 企业（Enterprise）

#### TA0043 侦察（Reconnaissance）

攻击者正试图收集可用于规划未来行动的信息。侦察（Reconnaissance）由涉及攻击者主动或被动收集可用于支持目标定位的信息的技术组成。此类信息可能包括受害者组织、基础设施或员工/人员的详细信息。攻击者可以利用这些信息来辅助攻击者生命周期的其他阶段，例如利用收集的信息规划和执行初始访问、确定攻陷后目标的优先级和范围，或推动和引导进一步的侦察工作。

#### TA0042 资源开发（Resource Development）

攻击者正试图建立可用于支持行动的资源。资源开发（Resource Development）由涉及攻击者创建、购买或攻陷/窃取可用于支持目标定位的资源的技术组成。此类资源包括基础设施、账户或能力。攻击者可以利用这些资源来辅助攻击者生命周期的其他阶段，例如使用购买的域名支持命令与控制、使用电子邮件账户进行钓鱼作为初始访问的一部分，或窃取代码签名证书以帮助防御规避。

#### TA0001 初始访问（Initial Access）

攻击者正试图进入你的网络。初始访问（Initial Access）由各种技术组成，这些技术利用多种入口载体在网络中获得初始立足点。用于获得立足点的技术包括定向鱼叉式钓鱼和利用面向公众的 Web 服务器中的弱点。通过初始访问获得的立足点可能允许持续访问（如有效账户和使用外部远程服务），也可能因密码更改而受限使用。

#### TA0002 执行（Execution）

攻击者正试图在系统上运行恶意代码或指令。执行（Execution）由导致攻击者控制的代码在本地或远程系统上运行的技术组成。运行恶意代码的技术通常与所有其他战术中的技术配合，以实现更广泛的目标，例如探查网络或窃取数据。例如，攻击者可能使用远程访问工具运行执行远程系统发现的 PowerShell 脚本。

#### TA0003 持久化（Persistence）

攻击者正试图维持其立足点。持久化（Persistence）由攻击者用来在重启、凭据更改以及其他可能切断其访问的中断之后保持对系统访问的技术组成。用于持久化的技术包括任何允许他们在系统上维持立足点的访问、操作或配置更改，例如替换或劫持合法代码或添加启动代码。

#### TA0004 权限提升（Privilege Escalation）

攻击者正试图获得更高级别权限。权限提升（Privilege Escalation）由攻击者用来在系统或网络上获得更高级别权限的技术组成。攻击者通常可以以非特权访问进入并探查网络，但需要提升权限才能完成其目标。常见方法是利用系统弱点、错误配置和漏洞。提升访问权限的示例包括：这些技术通常与持久化技术重叠，因为允许攻击者持久化的操作系统功能可以在提升的上下文中执行。

#### TA0005 隐蔽

攻击者正试图隐藏和掩饰其行为，使其表现为正常活动。隐蔽由通过与合法活动融合或最小化可观察信号来降低被检测可能性的技术组成。这些技术的特点是 concealment（隐藏）行为，例如规避、混淆或模仿正常操作，而不修改安全控制或破坏收集与监控数据源。其目标是在保持防御系统完好无损的同时，使其与良性活动无法区分。

#### TA0112 防御损害

攻击者正试图破坏安全机制、管道和工具，使防御者无法看到或信任正在发生的事情。防御损害由降低、禁用或削弱安全控制与监控机制的有效性和可信度的技术组成。这些技术的特点是对防御系统进行直接干扰。其目标是削弱防御者检测、解读或响应攻击者活动的能力。

#### TA0006 凭据访问（Credential Access）

攻击者正试图窃取账户名和密码。凭据访问（Credential Access）由用于窃取账户名和密码等凭据的技术组成。用于获取凭据的技术包括键盘记录和凭据转储。使用合法凭据可以让攻击者访问系统，使其更难被检测，并提供创建更多账户以帮助实现其目标的机会。

#### TA0007 发现（Discovery）

攻击者正试图摸清你的环境。发现（Discovery）由攻击者可能用来获取有关系统和内部网络知识的技术组成。这些技术帮助攻击者观察环境并在决定如何行动之前确定方向。它们还允许攻击者探查他们可以控制的内容以及其入口点周围的内容，以发现如何使其有利于当前目标。原生操作系统工具常常被用于这种攻陷后的信息收集目标。

#### TA0008 横向移动（Lateral Movement）

攻击者正试图在你的环境中移动。横向移动（Lateral Movement）由攻击者用来进入和控制网络远程系统的技术组成。完成其主要目标通常需要探查网络以找到目标，然后通过多个系统和账户进行枢轴转动以获得访问权限。攻击者可能安装自己的远程访问工具来完成横向移动，或者使用合法凭据配合原生网络和操作系统工具，后者可能更为隐蔽。

#### TA0009 收集（Collection）

攻击者正试图收集与其目标相关的数据。收集（Collection）由攻击者可能用来收集信息的技术以及与之相关的、信息被收集的来源组成，这些技术与攻击者目标的推进相关。通常，收集数据之后的下一个目标是窃取（外传）数据，或使用数据获取有关目标环境的更多信息。常见目标来源包括各种驱动器类型、浏览器、音频、视频和电子邮件。常见收集方法包括捕获屏幕截图和键盘输入。

#### TA0011 命令与控制（Command and Control）

攻击者正试图与被攻陷的系统通信以控制它们。命令与控制（Command and Control）由攻击者可能用来与其在受害者网络内控制的系统进行通信的技术组成。攻击者通常试图模仿正常的、预期的流量以避免检测。根据受害者网络结构和防御情况，攻击者可以通过多种方式建立命令与控制，其隐蔽程度各不相同。

#### TA0010 外传（Exfiltration）

攻击者正试图窃取数据。外传（Exfiltration）由攻击者可能用来从你的网络窃取数据的技术组成。一旦收集了数据，攻击者通常会将其打包以避免在带出时被检测到。这可能包括压缩和加密。将数据带出目标网络的技术通常包括通过其命令与控制通道或备用通道进行传输，也可能包括对传输设置大小限制。

#### TA0040 影响（Impact）

攻击者正试图操纵、中断或破坏你的系统和数据。影响（Impact）由攻击者用来通过操纵业务和运营流程来破坏可用性或损害完整性的技术组成。用于影响的技术可能包括破坏或篡改数据。在某些情况下，业务流程看起来可能正常，但可能已被更改以利于攻击者的目标。这些技术可能被攻击者用来完成其最终目标，或为机密性泄露提供掩护。

---

### 2.2 移动（Mobile）

#### TA0027 初始访问（Initial Access）

攻击者正试图进入你的设备。初始访问战术表示攻击者用来在移动设备上获得初始立足点的载体。

#### TA0041 执行（Execution）

攻击者正试图运行恶意代码。执行由导致攻击者控制的代码在移动设备上运行的技术组成。运行恶意代码的技术通常与所有其他战术中的技术配合，以实现更广泛的目标，例如探查网络或窃取数据。

#### TA0028 持久化（Persistence）

攻击者正试图维持其立足点。持久化是对移动设备进行的任何访问、操作或配置更改，使攻击者能够在设备上持续存在。攻击者通常需要设备重启甚至恢复出厂设置等中断之后仍保持对移动设备的访问。

#### TA0029 权限提升（Privilege Escalation）

攻击者正试图获得更高级别权限。权限提升包括允许攻击者在移动设备上获得更高级别权限的技术。攻击者可能以非常有限的权限进入移动设备，可能需要利用设备弱点来获得成功完成任务目标所需的更高权限。

#### TA0030 防御规避（Defense Evasion）

攻击者正试图避免被检测。防御规避由攻击者可能用来规避检测或避开其他防御的技术组成。有时这些行动与其他类别中的技术相同或为其变体，但额外具有颠覆特定防御或缓解措施的好处。防御规避可以被视为攻击者应用于行动所有其他阶段的一组属性。

#### TA0031 凭据访问（Credential Access）

攻击者正试图窃取账户名、密码或使访问资源成为可能的其他秘密。凭据访问表示攻击者可用来获得对密码、令牌、加密密钥或其他值的访问或控制的技术，这些值可被攻击者用来获得对资源的未授权访问。凭据访问使攻击者能够冒充某个账户的身份，拥有该账户在系统 and 网络上的所有权限，并使防御者更难检测到攻击者。有了网络内的足够访问权限，攻击者可以创建账户供以后在环境中使用。

#### TA0032 发现（Discovery）

攻击者正试图摸清你的环境。发现由允许攻击者获取有关移动设备特征以及可能其他联网系统知识的技术组成。当攻击者获得对新系统的访问权限时，他们必须确定自己现在控制的内容，以及从该系统运行对其当前目标或入侵期间总体目标带来的好处。操作系统可能提供有助于这一攻陷后信息收集阶段的能力。

#### TA0033 横向移动（Lateral Movement）

攻击者正试图在你的环境中移动。横向移动由使攻击者能够访问和控制网络远程系统的技术组成，可能但不一定包括在远程系统上执行工具。横向移动技术可以使攻击者无需额外工具（如远程访问工具）即可从系统收集信息。

#### TA0035 收集（Collection）

攻击者正试图收集与其目标相关的数据。收集由用于识别和收集信息（例如目标网络中的敏感文件）的技术组成，这些信息在外传之前被收集。此类别还涵盖系统或网络上攻击者可能寻找要外传信息的位置。

#### TA0037 命令与控制（Command and Control）

攻击者正试图与被攻陷的设备通信以控制它们。命令与控制战术表示攻击者如何与他们在目标网络内控制的系统进行通信。根据系统配置和网络拓扑，攻击者可以通过多种方式建立命令与控制，其隐蔽程度各不相同。由于攻击者在网络层面可用的变化范围很广，仅使用最常见的因素来描述命令与控制之间的差异。在所记录的方法中仍有大量具体技术，这很大程度上是因为定义新协议以及使用现有的合法协议和网络服务进行通信非常容易。由此产生的分类应有助于传达这样的概念：在没有先验知识的情况下，通过命令与控制协议检测入侵从长远来看是一项困难的任务。攻击者在网络层面规避防御的主要限制是测试和部署工具以快速更改其协议、对现有防御技术的了解，以及访问合法 Web 服务——这些服务在适当使用时使其工具难以与良性流量区分。此外，在移动环境中，移动设备经常连接到企业控制之外的网络，例如蜂窝网络或公共 Wi-Fi 网络。攻击者可能试图通过在这些网络上通信来规避检测，甚至可能使用非互联网协议机制，例如短消息服务（SMS）。然而，蜂窝网络通常有数据上限和/或额外数据费用，这可能增加攻击者通信被检测的可能性。

#### TA0036 外传（Exfiltration）

攻击者正试图窃取数据。外传是指导致或帮助攻击者从目标移动设备移走文件和信息的技术与属性。在移动环境中，移动设备经常连接到企业控制之外的网络，例如蜂窝网络或公共 Wi-Fi 网络。攻击者可能试图通过在这些网络上通信来规避检测，甚至可能使用非互联网协议机制，例如短消息服务（SMS）。然而，蜂窝网络通常有数据上限和/或额外数据费用，这可能增加攻击者通信被检测的可能性。

#### TA0034 影响（Impact）

攻击者正试图操纵、中断或破坏你的设备和数据。影响战术由攻击者用来执行其任务目标、但又不完全适合其他类别（如收集）的技术组成。任务目标因每个攻击者的目标而异，但示例包括话费欺诈、破坏设备数据，或将用户锁定在设备之外直到支付赎金。

---

### 2.3 工业控制系统（ICS）

#### TA0108 初始访问（Initial Access）

攻击者正试图进入你的 ICS 环境。初始访问由攻击者可能用来作为入口载体以在 ICS 环境中获得初始立足点的技术组成。这些技术包括攻陷运营技术资产、OT 网络中的 IT 资源，以及外部远程服务和网站。它们还可能针对具有特权访问的第三方实体和用户。特别是，这些初始访问立足点可能包括同时具有 IT 和 OT 环境访问权限和特权 devices 与通信机制。OT 环境中的 IT 资源也可能容易受到与企业 IT 系统相同的攻击。值得关注的受信任第三方可能包括供应商、维护人员、工程师、外部集成商以及参与预期 ICS 运营的其他外部实体。供应商维护的资产可能包括物理设备、软件和运营设备。初始访问技术还可能利用外部设备，例如无线电、控制器或可移动介质，以远程干扰并可能感染 OT 运营。

#### TA0104 执行（Execution）

攻击者正试图以未经授权的方式运行代码或操纵系统功能、参数和数据。执行由导致攻击者控制的代码在本地或远程系统、设备或其他资产上运行的技术组成。这种执行还可能依赖不知情的最终用户或操纵设备运行模式来运行。攻击者可能用编程的可执行文件或恶意项目文件感染远程目标，这些文件按照指定行为运行，并可能以微妙的方式改变预期的设备行为。执行命令也可能从命令行界面、API、GUI 或其他可用接口发出。运行恶意代码的技术还可能与其他战术中的技术配合，特别是帮助网络发现与收集、影响操作以及抑制响应功能。

#### TA0110 持久化（Persistence）

攻击者正试图在你的 ICS 环境中维持其立足点。持久化由攻击者用来在重启、凭据更改以及其他可能切断其访问的中断之后保持对 ICS 系统和设备访问的技术组成。用于持久化的技术包括任何允许他们确保持续活动并在系统上保持立足点的访问、操作或配置更改。这可能包括替换或劫持合法代码、固件和其他项目文件，或添加启动代码并将程序下载到设备上。

#### TA0111 权限提升（Privilege Escalation）

攻击者正试图获得更高级别权限。权限提升由攻击者用来在系统或网络上获得更高级别权限的技术组成。攻击者通常可以以非特权访问进入并探查网络，但需要提升权限才能完成其目标。常见方法是利用系统弱点、错误配置和漏洞。

#### TA0103 规避（Evasion）

攻击者正试图避开安全防御。规避由攻击者用来在整个行动期间避开技术防御的技术组成。用于规避的技术包括清除攻陷痕迹、欺骗通信以及利用软件漏洞。攻击者还可能利用和滥用受信任的设备和进程来隐藏其活动，可能通过伪装成主设备或原生软件。用于此目的的防御规避方法通常更具被动性。

#### TA0102 发现（Discovery）

攻击者正在定位信息以评估和识别你环境中的目标。发现由攻击者用来勘测你的 ICS 环境并获取有关内部网络、控制系统设备及其流程如何交互的知识的技术组成。这些技术帮助攻击者观察环境并确定目标选择和横向移动的下一步。它们还允许攻击者探查他们可以控制的内容，并深入了解各种控制系统流程之间的交互。发现技术通常是向环境推进的一种行为，使攻击者能够在决定如何行动之前确定方向。攻击者可能使用导致收集的发现技术，以帮助确定可用资源如何有利于其当前目标。为了这一攻陷后的信息收集目标，通常使用原生设备通信与功能和定制工具的组合。

#### TA0109 横向移动（Lateral Movement）

攻击者正试图在你的 ICS 环境中移动。横向移动由攻击者用来进入和控制网络远程系统的技术组成。这些技术滥用默认凭据、已知账户和易受攻击的服务，还可能利用双宿主设备以及同时驻留在 IT 和 OT 网络上的系统。攻击者使用这些技术转向环境中的下一个点，将自己定位到他们想要或认为应该到达的位置。完成其主要目标通常需要发现网络以及进行收集，以加深对独特 ICS 设备和流程的认识，从而找到目标并随后获得对其的访问。达成这一目标通常涉及通过多个系统、设备和账户进行枢轴转动。攻击者可能安装自己的远程工具来完成横向移动，或利用默认工具、程序、制造商设置或其他合法凭据等网络原生手段，后者可能更为隐蔽。

#### TA0100 收集（Collection）

攻击者正试图收集有关你 ICS 环境的目标信息和领域知识，以为其目标提供信息。收集由攻击者用来在 ICS 环境中获取领域知识和上下文反馈的技术组成。此战术通常作为发现的一部分执行，用于汇编有关控制系统和感兴趣目标的数据，这些数据可用于推进攻击者的目标。这些技术的示例包括观察运行状态、捕获屏幕截图、识别独特的设备角色，以及收集系统和图表原理图。收集这些数据可以在规划、执行甚至修订针对 ICS 的攻击中发挥关键作用。收集方法取决于所针对的数据类别，其中可能包括特定协议、特定设备和特定流程的配置与功能。收集的信息可能涉及系统、监控、设备和网络相关数据的组合，这些概念上属于计划运营的高、中、低层级。例如，高层级的工厂数据信息存储库或低层级的设备专用程序。敏感的平面图、供应商设备手册和其他参考资料也可能面临风险并暴露在互联网上或以其他方式公开可访问。

#### TA0101 命令与控制（Command and Control）

攻击者正试图与能够访问你 ICS 环境的被攻陷系统、控制器和平台进行通信并加以控制。命令与控制由攻击者用来与 ICS 环境中使用的专用应用程序，与被攻陷的系统、设备、控制器和平台进行通信并发送命令的技术组成。此类专用通信设备的示例包括人机界面（HMI）、数据历史库、SCADA 服务器和工程工作站（EWS）。攻击者通常寻求使用常见可用资源并模仿预期网络流量以避免检测和引起怀疑。例如，ICS 环境中常用的端口和协议，甚至预期的 IT 资源（取决于目标网络）。命令与控制的建立可能具有不同程度的隐蔽性，这通常取决于受害者的网络结构和防御。

#### TA0107 抑制响应功能（Inhibit Response Function）

攻击者正试图阻止你的安全、防护、质量保证和运营商干预功能对故障、危险或不安全状态做出响应。抑制响应功能由攻击者用来阻碍为流程和产品设置的安全措施的技术组成。这可能涉及抑制安全、防护、质量保证或运营商干预功能，以破坏旨在防止生命损失、设备毁坏和生产中断的安全保障。这些技术旨在主动阻止和防范因 ICS 环境中的状态而出现的预期告警和响应。攻击者可能修改或更新系统逻辑，甚至直接通过拒绝服务阻止响应。它们可能导致程序、逻辑、设备和通信被阻止、破坏、操纵或修改。由于预防功能通常处于休眠状态，报告和 processing 功能可能看起来正常，但可能已被更改以在危险场景中阻止故障响应。与规避不同，抑制响应功能技术可能更具侵入性，例如主动阻止对已知危险场景的响应。攻击者可能使用这些技术来完成影响技术或为其提供掩护。

#### TA0106 损害过程控制（Impair Process Control）

攻击者正试图操纵、禁用或破坏物理控制流程。损害过程控制由攻击者用来破坏控制逻辑并对目标环境中被控制的流程造成有害影响的技术组成。感兴趣的目标可能包括操纵物理环境的活动程序或参数。这些技术还可能包括对报告要素和控制逻辑的阻止或操纵。如果攻击者修改了流程功能，他们还可能混淆结果，这些结果在其对产品或环境的产出影响中往往是自我暴露的。这些技术施加的直接物理控制还可能威胁操作员和下游用户的安全，从而触发响应机制。攻击者可能随后使用或结合使用抑制响应功能技术，以帮助成功滥用控制流程并导致影响。

#### TA0105 影响（Impact）

攻击者正试图操纵、中断或破坏你的 ICS 系统、数据及其周边环境。影响由攻击者用来破坏、损害、摧毁和操纵控制系统运营、流程、设备和数据的完整性与可用性的技术组成。这些技术涵盖了对 ICS 环境进行攻击或对其产生附带影响所产生的效应与作用。影响技术可能导致对控制流程和操作员更即时的中断，也可能导致对 ICS 环境及相关运营更长期的损害或损失。攻击者可能利用损害过程控制技术（其通常表现为对运营更具自我暴露性的影响），或利用损害过程控制技术来阻碍安全保障和告警，以完成影响并为其提供掩护。在某些场景中，控制系统流程可能看起来按预期运行，但可能已在较长时间内被更改以利于攻击者的目标。这些技术可能被攻击者用来完成其最终目标，或为机密性泄露提供掩护。生产力与收入损失、窃取运营信息和财产损坏旨在涵盖攻击者在定向和非定向攻击中的一些更细粒度的目标。这些技术本身不一定可被检测，但相关的攻击者行为有可能被缓解和/或检测。

---

## 三、缓解措施（Mitigations）

### M0800 授权强制（Authorization Enforcement）

设备或系统应将读取、操纵或执行权限限制为仅基于已批准安全策略需要访问的已认证用户。基于角色的访问控制（RBAC）方案有助于降低为 ICS 内大量设备分配权限的开销。例如，IEC 62351 提供了用于支持电力行业常见系统操作的角色示例，而 IEEE 1686 定义了 IED 用户的标准权限。

### M0801 访问管理（Access Management）

访问管理技术可用于强制实施授权策略和决策，尤其是在现有现场设备不足以支持用户识别与认证时。这些技术通常利用内联网络设备或网关系统阻止未经认证用户的访问，同时与认证服务集成以首先验证用户凭据。

### M0802 通信真实性（Communication Authenticity）

在不可信网络上通信时，应使用既能认证消息发送方又能验证其完整性的安全网络协议。这可以通过消息认证码（MAC）或数字签名来实现，以检测欺骗性网络消息和未授权连接。

### M0803 数据防泄漏（DLP）（Data Loss Prevention）

数据防泄漏（DLP）技术可用于帮助识别攻击者外传运营信息的企图，例如工程图纸、商业机密、配方、知识产权或过程遥测数据。DLP 功能可内置于其他安全产品（例如防火墙），或作为运行在网络上的独立套件以及基于主机的代理。对于基于主机的解决方案，DLP 可配置为阻止通过企业资源（如电子邮件、Web）以及物理介质（如 USB）传输信息。

### M0804 人工用户认证（Human User Authentication）

在允许访问数据或接受向设备发出的命令之前，要求用户认证。虽然强多因素认证更可取，但在 ICS 环境中并非总是可行。执行强用户认证还需要额外的安全控制和流程，而这些往往是相关攻击技术的目标（例如有效账户、默认凭据）。因此，除本项之外还应考虑相关的 ATT&CK 缓解措施，包括多因素认证、账户使用策略、密码策略、用户账户管理、特权账户管理和用户账户控制。

### M0805 机械防护层（Mechanical Protection Layers）

利用基于物理或机械防护系统的分层防护设计，防止对财产、设备、人身安全或环境造成损害。示例包括联锁装置、爆破片、泄放阀等。

### M0806 最小化无线信号传播（Minimize Wireless Signal Propagation）

无线信号常常传播到组织边界之外，这为攻击者监视或获得对无线网络的未授权访问提供了机会。为最大限度降低此威胁，组织应实施措施以检测、理解并减少不必要的射频（RF）传播。

### M0807 网络允许列表（Network Allowlists）

网络允许列表可通过基于主机的文件或系统主机文件实现，以指定设备可以建立哪些连接（例如 IP 地址、MAC 地址、端口、协议）。在应用层运行的允许列表技术（例如 DNP3、Modbus、HTTP）在“过滤网络流量”缓解措施中讨论。

### M0808 加密网络流量（Encrypt Network Traffic）

利用强密码技术和协议防止对网络通信的窃听。

### M0809 运营信息保密性（Operational Information Confidentiality）

部署机制以保护与运营流程、设施位置、设备配置、程序或数据库相关信息的机密性，这些信息可能包含可用于推断组织商业机密、配方和其他知识产权（IP）的内容。

### M0810 带外通信通道（Out-of-Band Communications Channel）

在通信故障和数据完整性攻击期间，具备支持通信需求的替代方法。

### M0811 服务冗余（Redundancy of Service）

可为关键 ICS 设备和服务提供冗余，例如备用设备或热备份。

### M0812 安全仪表系统（Safety Instrumented Systems）

利用安全仪表系统（SIS）为可能造成财产损失的危险场景提供额外防护层。SIS 通常包括传感器、逻辑求解器和最终控制元件，可用于对危险状况自动响应。确保所有 SIS 与运营网络分段，以防止其成为其他攻击行为的目标。

### M0813 软件过程与设备认证（Software Process and Device Authentication）

在适当情况下要求设备和软件进程进行认证。远程连接到其他系统的设备应要求强认证，以防止通信被欺骗。此外，软件进程在访问 API 时也应要求认证。

### M0814 静态网络配置（Static Network Configuration）

在可能的情况下，将主机和设备配置为使用静态网络配置；需要动态发现/寻址的协议（例如 ARP、DHCP、DNS）可被用于操纵网络消息转发并启用各种中间人（AiTM）攻击。由于设备功能有限或不同网络配置带来的挑战，此缓解措施可能并非始终可用。

### M0815 看门狗定时器（Watchdog Timers）

利用看门狗定时器确保设备能够快速检测系统是否无响应。

### M0816 缓解有限或无效（Mitigation Limited or Not Effective）

此类攻击技术基于对系统功能的滥用，难以通过预防性控制加以缓解。

### M0817 供应链管理（Supply Chain Management）

实施供应链管理计划，包括政策和程序，以确保所有设备和组件来自可信供应商，并经过测试以验证其完整性。

### M0818 验证程序输入（Validate Program Inputs）

设计用于与控制系统参数交互的设备和程序应验证所有用户输入和操作的形式与内容，以确保值处于预期运行范围内。这些值应通过现场控制器上运行的程序逻辑进行评估并进一步强制执行。如果发现有问题或无效的输入，程序应使用预定义的安全值或进入已知安全状态，同时记录或告警该事件。

### M0913 应用程序开发者指南（Application Developer Guidance）

此缓解措施描述为应用程序开发者提供的任何指南或培训，以避免引入攻击者可能利用的安全弱点。

### M0915 Active Directory 配置（Active Directory Configuration）

配置 Active Directory 以防止使用某些技术；使用安全标识符（SID）过滤等。

### M0916 漏洞扫描（Vulnerability Scanning）

漏洞扫描用于发现可能被利用的软件漏洞以便进行修复。

### M0917 用户培训（User Training）

培训用户了解攻击者访问或操纵的企图，以降低鱼叉式钓鱼、社会工程和其他涉及用户交互的技术成功的风险。

### M0918 用户账户管理（User Account Management）

管理与用户账户相关的创建、修改、使用和权限。

### M0919 威胁情报计划（Threat Intelligence Program）

威胁情报计划帮助组织生成自己的威胁情报信息并跟踪趋势，以确定防御优先级并降低风险。

### M0920 SSL/TLS 检查（SSL/TLS Inspection）

破解并检查 SSL/TLS 会话，以查看加密的 Web 流量中是否存在攻击者活动。

### M0921 限制基于 Web 的内容（Restrict Web-Based Content）

限制某些网站的使用、阻止下载/附件、阻止 JavaScript、限制浏览器扩展等。

### M0922 限制文件和目录权限（Restrict File and Directory Permissions）

通过设置不特定于用户或特权账户的目录和文件权限来限制访问。

### M0924 限制注册表权限（Restrict Registry Permissions）

限制修改 Windows 注册表中某些配置单元或键的能力。

### M0926 特权账户管理（Privileged Account Management）

管理与特权账户相关的创建、修改、使用和权限，包括 SYSTEM 和 root。

### M0927 密码策略（Password Policies）

为账户设置并强制实施安全的密码策略。

### M0928 操作系统配置（Operating System Configuration）

进行与操作系统或操作系统通用功能相关的配置更改，从而使系统针对相关技术得到加固。

### M0930 网络分段（Network Segmentation）

对网络各区段进行架构设计，以隔离关键系统、功能或资源。使用物理和逻辑分段来防止访问潜在敏感的系统和信息。使用 DMZ 来容纳不应从内部网络暴露的任何面向互联网的服务。将网络访问限制为仅必需的系统和服务。此外，防止来自其他网络或业务职能（例如企业）的系统访问关键过程控制系统。例如，在 IEC 62443 中，同一安全等级内的系统应分组为一个区域，对该区域的访问受导管（conduit）限制，即通过网络分段来限制区域间数据流的机制。

### M0931 网络入侵防护（Network Intrusion Prevention）

使用入侵检测签名在网络边界阻断流量。在工业控制环境中，网络入侵防护的配置应确保不会破坏负责控制或安全相关实时功能的协议和通信。

### M0932 多因素认证（MFA）（Multi-factor Authentication）

使用两个或更多证据对系统进行认证；例如用户名和密码，再加上来自物理智能卡或令牌生成器的令牌。在工业控制环境中，低级控制器、工作站和 HMI 等资产具有实时运行控制和安全要求，这可能限制多因素认证的使用。

### M0934 限制硬件安装（Limit Hardware Installation）

阻止用户或组在系统上安装或使用未经批准的硬件，包括 USB 设备。

### M0935 限制通过网络访问资源（Limit Access to Resource Over Network）

防止访问文件共享、对系统的远程访问以及不必要的服务。限制访问的机制可包括使用网络集中器、RDP 网关等。

### M0936 账户使用策略（Account Use Policies）

配置与账户使用相关的功能，例如登录尝试锁定、特定登录时间等。

### M0937 过滤网络流量（Filter Network Traffic）

使用网络设备过滤入站或出站流量并执行基于协议的过滤。在端点上配置软件以过滤网络流量。基于应用层（OSI 第 7 层）协议对网络消息执行内联允许/拒绝列表，尤其是针对自动化协议。当预期系统运行期间需要明确定义的通信序列、类型、速率或模式时，应用程序允许列表是有益的。如果无法定义所有可接受的通信序列，则可能需要应用程序拒绝列表，但可以拒绝一组已知的恶意用途（例如过多的通信尝试、关闭消息、无效命令）。执行这些功能的设备通常被称为深度包检测（DPI）防火墙、上下文感知防火墙，或阻断特定自动化/SCADA 协议感知的防火墙。

### M0938 执行防护（Execution Prevention）

通过应用程序控制和/或脚本阻止，阻断系统上的代码执行。

### M0941 加密敏感信息（Encrypt Sensitive Information）

使用强加密保护静态敏感数据。

### M0942 禁用或移除功能或程序（Disable or Remove Feature or Program）

移除或拒绝对不必要且可能存在漏洞的软件的访问，以防止被攻击者滥用。

### M0944 限制库加载（Restrict Library Loading）

通过配置适当的库加载机制并调查可能存在漏洞的软件，防止滥用操作系统和软件中的库加载机制来加载不受信任的代码。

### M0945 代码签名（Code Signing）

通过数字签名验证强制实施二进制和应用程序完整性，以防止不受信任的代码执行。

### M0946 启动完整性（Boot Integrity）

使用安全方法引导系统，并验证操作系统和加载机制的完整性。

### M0947 审计（Audit）

对系统、权限、不安全软件、不安全配置等执行审计或扫描，以识别潜在弱点。定期对设备执行完整性检查，以验证固件、软件、程序和配置的正确性。完整性检查（通常包括加密哈希或数字签名）应与已知有效状态下获得的值进行比较，尤其是在设备重启、程序下载或程序重启等事件之后。

### M0948 应用程序隔离与沙箱（Application Isolation and Sandboxing）

将代码执行限制在端点系统上或传输到端点系统的虚拟环境中。

### M0949 防病毒/反恶意软件（Antivirus/Antimalware）

使用签名或启发式方法检测恶意软件。在工业控制环境中，防病毒/反恶意软件的安装应限于不参与关键或实时运行的资产。为最大限度降低对系统可用性的影响，所有产品都应先在代表性测试环境中验证，然后再部署到生产系统。

### M0950 漏洞利用防护（Exploit Protection）

使用相关能力来检测和阻断可能导致或表明软件漏洞利用发生的条件。

### M0951 更新软件（Update Software）

执行定期软件更新以降低被利用的风险。软件更新可能需要围绕运行停机时间进行安排。

### M0953 数据备份（Data Backup）

从最终用户系统和关键服务器获取数据备份并进行存储。确保备份和存储系统得到加固并与企业网络保持分离，以防止被攻陷。维护并演练事件响应计划，包括管理关键系统的“黄金副本”备份映像和配置，以便从影响控制、视图或可用性的攻击者活动中快速恢复和响应。

### M0954 软件配置（Software Configuration）

对软件（操作系统除外）实施配置更改，以缓解与软件运行方式相关的安全风险。

### M1001 安全更新（Security Updates）

针对发现的漏洞安装安全更新。购买设备时，应选择供应商和/或移动运营商承诺在一段时间内及时提供安全更新的设备。停用将不再接收安全更新的设备。限制或阻止未安装近期安全更新的设备访问企业资源。在 Android 设备上，可根据每台设备的安全补丁级别控制访问。在 iOS 设备上，可根据 iOS 版本控制访问。

### M1002 证明（Attestation）（Attestation）

在可用时启用远程证明能力（例如 Android SafetyNet 或 Samsung Knox TIMA Attestation），并禁止证明失败的设备访问企业资源。

### M1003 锁定引导加载程序（Lock Bootloader）

在提供解锁引导加载程序能力的设备（因而允许将任何操作系统代码刷入设备）上，执行定期检查以确保引导加载程序处于锁定状态。

### M1004 系统分区完整性（System Partition Integrity）

确保所使用的 Android 设备包含并启用 Verified Boot（验证启动）能力，该能力以密码学方式确保系统分区的完整性。

### M1006 使用较新的操作系统版本（Use Recent OS Version）

新的移动操作系统版本不仅带来针对已发现漏洞的补丁，还常常带来安全架构改进，从而对尚未发现的潜在漏洞或弱点提供韧性。它们还可能带来阻止使用已观察到的攻击者技术的改进。

### M1009 加密网络流量（Encrypt Network Traffic）

应用程序开发者应使用传输层安全（TLS）协议对其所有应用程序网络流量进行加密，以确保敏感数据受到保护并阻止基于网络的攻击。如果需要，应用程序开发者可以在将数据传输给 TLS 加密之前执行基于消息的加密。iOS 的 App Transport Security 功能可用于帮助确保所有应用程序网络流量得到适当保护。Apple 打算强制要求 Apple App Store 中的所有应用使用 App Transport Security，除非给出适当理由。Android 的 Network Security Configuration 功能同样可被应用开发者用于帮助确保其所有应用程序网络流量得到适当保护。使用虚拟专用网络（VPN）隧道（例如使用 IPsec 协议）也有助于缓解某些类型的网络攻击。

### M1010 部署受损设备检测方法（Deploy Compromised Device Detection Method）

存在多种方法可用于使企业能够识别被攻陷的设备（例如已 root/越狱的设备），无论是使用直接内置在设备中的安全机制、第三方移动安全应用程序、企业移动管理（EMM）/移动设备管理（MDM）能力，还是其他方法。某些方法可能很容易规避，而另一些可能更复杂。

### M1011 用户指南（User Guidance）

描述为用户提供的任何指南或培训，以设置特定配置设置或避免特定的潜在风险行为。

### M1012 企业策略（Enterprise Policy）

企业移动管理（EMM，也称为移动设备管理 MDM）系统可用于向移动设备下发策略，以控制其允许行为的各个方面。

### M1013 应用程序开发者指南（Application Developer Guidance）

应用程序开发者指南侧重于为开发者提供编写安全代码、减少漏洞和实施安全设计原则所需的知识、工具和最佳实践。通过在软件开发生命周期（SDLC）中全面集成安全性，此缓解措施旨在防止在应用程序、系统和 API 中引入可利用的弱点。此缓解措施可通过以下措施实施：防止 SQL 注入（安全编码实践）：跨站脚本（XSS）缓解：安全的 API 设计：构建管道中的静态代码分析：设计阶段的威胁建模：实施工具：

### M1014 互连过滤（Interconnection Filtering）

为缓解信令系统 7（SS7）利用，通信、安全、可靠性和互操作性委员会（CSRIC）描述了在网络运营商之间过滤互连以阻断不当请求。

### M1015 Active Directory 配置（Active Directory Configuration）

使用组策略实施稳健的 Active Directory（AD）配置，以保护用户账户、控制访问并最小化攻击面。AD 配置能够对账户设置、登录策略和权限进行集中控制，降低未授权访问和网络中横向移动的风险。此缓解措施可通过以下措施实施：账户配置：交互式登录限制：远程桌面设置：专用管理账户：认证隔离区：实施工具：

### M1016 漏洞扫描（Vulnerability Scanning）

漏洞扫描涉及对系统、应用程序和网络进行自动或人工评估，以识别错误配置、未打补丁的软件或其他安全弱点。该过程通过基于风险和影响对漏洞进行分类，帮助确定修复工作的优先级，降低被攻击者利用的可能性。此缓解措施可通过以下措施实施：主动识别漏洞、云环境扫描、网络设备扫描、Web 应用程序扫描、漏洞优先级排序、实施工具、开源工具：

### M1017 用户培训（User Training）

用户培训涉及教育员工和承包商识别、报告并防范依赖人机交互的网络威胁，例如钓鱼、社会工程和其他操纵性技术。全面的培训计划通过使使用者成为组织网络安全防御的主动组成部分，构建起一道人力防火墙。此缓解措施可通过以下措施实施：创建全面培训计划：使用模拟演练：利用游戏化和参与度：将安全策略纳入入职培训：定期复习课程：强调真实场景：

### M1018 用户账户管理（User Account Management）

用户账户管理涉及为账户生命周期（包括创建、修改和停用）实施并强制执行策略。适当的账户管理通过限制未授权访问、管理账户权限并确保账户按组织策略使用，来减少攻击面。此缓解措施可通过以下措施实施：强制实施最小权限原则、实施强密码策略、管理休眠和孤立账户、账户锁定策略、对高风险账户使用多因素认证（MFA）、限制交互式登录、实施工具、内置工具：身份与访问管理（IAM）工具：特权账户管理（PAM）：CyberArk、BeyondTrust、Thycotic：管理和监控特权账户使用，强制实施会话记录和即时（JIT）访问。

### M1019 威胁情报计划（Threat Intelligence Program）

威胁情报计划使组织能够通过利用内部和外部数据源，主动识别、分析网络威胁并对其采取行动。该计划通过提供针对组织风险状况和运营环境定制的可操作情报，支持决策过程、确定防御优先级并改进事件响应。此缓解措施可通过以下措施实施：建立威胁情报团队：定义情报需求：利用内部和外部数据源：实施自动化工具：分析情报并采取行动：共享与协作：评估和更新计划：实施工具、威胁情报平台（TIP）：威胁情报订阅源：自动化与富化工具：分析框架：社区与协作工具：

### M1020 SSL/TLS 检查（SSL/TLS Inspection）

SSL/TLS 检查涉及解密加密的网络流量以检查其内容中是否存在恶意活动迹象。此能力对于检测利用加密规避检测的威胁（例如钓鱼、恶意软件或数据外传）至关重要。检查后，流量被重新加密并转发至其目的地。此缓解措施可通过以下措施实施：部署 SSL/TLS 检查设备：配置解密策略：集成威胁情报：与安全工具集成：实施证书管理：监控与调优：

### M1021 限制基于 Web 的内容（Restrict Web-Based Content）

限制基于 Web 的内容涉及强制执行策略和技术，以限制访问潜在恶意网站、不安全下载和未授权的浏览器行为。这可以包括 URL 过滤、下载限制、脚本阻止和扩展控制，以防范漏洞利用、钓鱼和恶意软件投递。此缓解措施可通过以下措施实施：部署 Web 代理过滤：启用基于 DNS 的过滤：强制执行内容安全策略（CSP）：控制浏览器功能：监控并告警基于 Web 的威胁：

### M1022 限制文件和目录权限（Restrict File and Directory Permissions）

限制文件和目录权限涉及在文件系统级别设置访问控制，以限制哪些用户、组或进程可以读取、写入或执行文件。通过适当配置权限，组织可以减少攻击面，防止攻击者访问敏感数据、植入恶意代码或篡改系统文件。强制实施最小权限：示例（Windows）：右键单击共享文件夹 → 属性 → 安全选项卡 → 调整 NTFS ACL 权限。加固文件共享：示例：设置权限以限制对关键文件（例如系统可执行文件，如 Linux 上的 /bin 或 /sbin）的写访问。使用 chown 和 chmod 等工具分配文件所有权并限制访问。在 Linux 上，应用：chmod 750 /etc/sensitive.conf、chown root:admin /etc/sensitive.conf。文件完整性监控（FIM）：审计文件系统访问：限制启动目录：示例：限制对 /etc/、/usr/local/ 等关键目录以及 C:\Windows\System32 等 Windows 目录的写访问。

### M1024 限制注册表权限（Restrict Registry Permissions）

限制注册表权限涉及为敏感注册表键和配置单元配置访问控制设置，以确保只有授权用户或进程可以进行修改。通过限制访问，组织可以防止攻击者可能用于持久化、权限提升或防御规避的未授权更改。此缓解措施可通过以下措施实施：审查并调整关键键的权限、启用注册表审计、保护凭据相关配置单元、限制注册表编辑器使用、部署基线配置工具、实施工具、注册表权限工具：监控工具：策略管理工具：

### M1025 特权进程完整性（Privileged Process Integrity）

特权进程完整性侧重于保护高权限进程（例如系统服务、防病毒或认证进程）免受攻击者的篡改、注入或攻陷。这些进程通常与关键组件交互，使其成为代码注入、权限提升和进程操纵等技术的主要目标。此缓解措施可通过以下措施实施：受保护进程机制：反注入与内存保护：代码签名验证：访问控制：内核级保护：实施工具、受保护进程轻量级（PPL）：代码完整性与签名：内存保护：进程隔离/沙箱：内核保护：

### M1026 特权账户管理（Privileged Account Management）

特权账户管理侧重于实施策略、控制和工具来安全管理特权账户（例如 SYSTEM、root 或管理员账户）。这包括限制访问、限制权限范围、监控特权账户使用，以及通过日志和审计确保可追溯性。此缓解措施可通过以下措施实施：账户权限和角色：凭据安全：多因素认证（MFA）：特权访问管理（PAM）：审计与监控：即时访问：实施工具、特权访问管理（PAM）：凭据管理：多因素认证：Linux 权限管理：即时访问：

### M1027 密码策略（Password Policies）

为账户设置并强制实施安全的密码策略，以降低未授权访问的可能性。强密码策略包括强制密码复杂度、要求定期更改密码以及防止密码重用。此缓解措施可通过以下措施实施：Windows 系统：Linux 系统：密码管理器：密码黑名单：定期审计：实施工具、Windows：Linux/macOS：跨平台：

### M1028 操作系统配置（Operating System Configuration）

操作系统配置涉及调整系统设置并加固操作系统（OS）的默认配置，以缓解攻击者利用并防止系统功能被滥用。适当的操作系统配置可解决安全漏洞、限制攻击面，并确保针对广泛技术具备稳健防御。此缓解措施可通过以下措施实施：禁用未使用功能：强制实施操作系统级防护：安全访问设置：文件系统加固：安全远程访问：加固引导配置：定期审计：实施工具、Windows：Linux/macOS：跨平台：

### M1029 远程数据存储（Remote Data Storage）

远程数据存储侧重于将关键数据（例如安全日志和敏感文件）迁移到安全的主机外位置，以最大限度减少攻击者的未授权访问、篡改或破坏。通过利用远程存储解决方案，组织增强了取证证据、敏感信息和监控数据的保护。此缓解措施可通过以下措施实施：集中式日志管理：远程文件存储解决方案：入侵检测日志转发：不可变备份配置：数据加密：

### M1030 网络分段（Network Segmentation）

网络分段涉及将网络划分为更小、隔离的区段，以控制和限制设备、系统及应用程序之间的流量流动。通过分段网络，组织可以减少攻击面、限制攻击者的横向移动，并保护关键资产免遭攻陷。有效的网络分段利用物理边界、通过 VLAN 实现的逻辑分离，以及由防火墙、路由器和基于云的配置等网络设备强制实施的访问控制策略的组合。此缓解措施可通过以下措施实施：分段关键系统：为面向公众的服务实施 DMZ：使用基于云的分段：为工作负载应用微分段：使用 ACL 和防火墙限制流量：监控和审计分段网络：测试分段有效性：

### M1031 网络入侵防护（Network Intrusion Prevention）

使用入侵检测签名在网络边界阻断流量。

### M1032 多因素认证（MFA）（Multi-factor Authentication）

多因素认证（MFA）通过要求用户提供至少两种形式的验证来证明其身份，然后再授予访问权限，从而增强安全性。这些因素通常包括：在所有关键系统和服务中实施 MFA，可针对账户接管和未授权访问提供稳健保护。此缓解措施可通过以下措施实施：身份与访问管理（IAM）：认证工具和方法：保护遗留系统：监控与告警：培训与策略强制执行：

### M1033 限制软件安装（Limit Software Installation）

阻止用户或组安装未经授权或未经批准的软件，以降低引入恶意或存在漏洞应用程序的风险。这可以通过允许列表、软件限制策略、端点管理工具和最小权限访问原则来实现。此缓解措施可通过以下措施实施：应用程序白名单、限制用户权限、软件限制策略（SRP）、端点管理解决方案、监控软件安装事件、实施软件资产管理、实施工具、应用程序白名单：端点管理：软件限制策略：监控与日志记录：资产管理与审计：

### M1034 限制硬件安装（Limit Hardware Installation）

通过强制执行硬件使用策略和技术控制，阻止未授权用户或组安装或使用硬件，例如外部驱动器、外围设备或未经批准的内部硬件组件。这包括禁用 USB 端口、限制驱动程序安装，以及实施端点安全工具来监控和阻止未经批准的设备。此缓解措施可通过以下措施实施：禁用 USB 端口和硬件安装策略：部署端点保护和设备控制解决方案：加固 BIOS/UEFI 和系统固件：限制外围设备和驱动程序：禁用蓝牙和无线硬件：日志记录与监控：实施工具、USB 和设备控制：端点监控：硬件白名单：BIOS/UEFI 安全：

### M1035 限制通过网络访问资源（Limit Access to Resource Over Network）

将对网络资源（例如文件共享、远程系统和服务）的访问限制为仅具有合法业务需求的那些用户、账户或系统。这可以包括采用网络集中器、RDP 网关和零信任网络访问（ZTNA）模型等技术，并加固服务和协议。此缓解措施可通过以下措施实施：审计并限制访问：部署安全远程访问解决方案：禁用不必要的服务：网络分段与隔离：监控并记录访问：实施工具、文件共享管理：安全远程访问：服务与协议加固：网络分段：

### M1036 账户使用策略（Account Use Policies）

账户使用策略通过配置并强制执行管理账户使用方式和时间的规则，帮助缓解未授权访问。这些策略包括强制实施账户锁定机制、限制登录时间和设置不活动超时。适当配置这些策略可通过限制恶意行为者利用账户的机会，降低暴力破解、凭据窃取和未授权访问的风险。此缓解措施可通过以下措施实施：账户锁定策略：登录时间限制：不活动超时与会话终止：密码时效策略：账户过期与停用：实施工具：

### M1037 过滤网络流量（Filter Network Traffic）

使用网络设备和端点软件过滤入站、出站及横向网络流量。这包括基于协议的过滤、强制执行防火墙规则，以及基于预定义条件阻断或限制流量，以限制攻击者移动和数据外传。此缓解措施可通过以下措施实施：入站流量过滤：出站流量过滤：基于协议的过滤：网络分段：应用层过滤：

### M1038 执行防护（Execution Prevention）

通过实施应用程序控制、脚本阻止和其他执行防护机制，防止在系统上执行未经授权或恶意代码。这确保仅执行可信和授权的代码，降低恶意软件和未授权操作的风险。此缓解措施可通过以下措施实施：应用程序控制：脚本阻止：可执行文件阻止：动态分析防护：使用场景：使用基于行为的执行防护工具实时识别并阻断恶意活动。实施方式：采用分析运行时行为并阻断可疑代码执行的 EDR 解决方案。

### M1039 环境变量权限（Environment Variable Permissions）

通过强制执行严格的权限和策略，将环境变量的修改限制为授权用户和进程。这确保环境变量的完整性，防止攻击者出于恶意目的滥用或更改它们。此缓解措施可通过以下措施实施：限制写访问：安全访问控制：限制进程范围：审计环境变量更改：

### M1040 端点行为防护（Behavior Prevention on Endpoint）

端点行为防护是指通过分析进程、文件、API 调用和其他端点事件的行为，来检测和阻断潜在恶意活动的技术和策略。此方法不单纯依赖已知签名，而是利用启发式、机器学习和实时监控来识别表明攻击的异常模式。此缓解措施可通过以下措施实施：可疑进程行为：未授权文件访问：异常 API 调用：漏洞利用防护：

### M1041 加密敏感信息（Encrypt Sensitive Information）

通过使用强加密算法保护静态、传输中和处理中的敏感信息。加密确保数据的机密性和完整性，防止未授权访问或篡改。此缓解措施可通过以下措施实施：加密静态数据：加密传输中数据：加密备份：加密应用程序密钥：数据库加密：

### M1042 禁用或移除功能或程序（Disable or Remove Feature or Program）

禁用或移除不必要且可能存在漏洞的软件、功能或服务，以减少攻击面并防止被攻击者滥用。这涉及识别不再需要或可能被利用的软件或功能，并确保将其移除或适当禁用。此缓解措施可通过以下措施实施：移除遗留软件：禁用未使用功能：控制用户安装的应用程序：移除不必要的服务：限制附加组件和插件：

### M1043 凭据访问防护（Credential Access Protection）

凭据访问防护侧重于实施措施，防止攻击者获取可用于未授权访问的凭据，例如密码、哈希、令牌或密钥。这涉及限制对凭据存储机制的访问、加固配置以阻断凭据转储方法，以及使用监控工具检测可疑的凭据相关活动。此缓解措施可通过以下措施实施：限制对凭据存储的访问：使用 Credential Guard：监控凭据转储工具：禁用缓存凭据：启用安全启动和内存保护：

### M1044 限制库加载（Restrict Library Loading）

限制库加载涉及实施安全控制，以确保只有可信且经过验证的库（DLL、共享对象等）被加载到进程中。攻击者常常滥用动态链接库（DLL）注入、DLL 搜索顺序劫持或 LD_PRELOAD 机制，通过强制操作系统加载不受信任的库来执行恶意代码。此缓解措施可通过以下措施实施：强制实施安全的库加载实践：代码签名强制：环境加固：审计和监控库加载：使用应用程序控制解决方案：实施工具、Windows 专用工具：Linux 专用工具：跨平台解决方案：

### M1045 代码签名（Code Signing）

代码签名是一种安全过程，通过对可执行文件、脚本和其他代码制品进行数字签名，确保软件的真实性和完整性。它通过将数字签名与可信来源比对来防止不受信任或恶意代码执行。代码签名可防范篡改、冒充以及未经授权或恶意软件的传播，构成针对供应链和软件利用攻击的关键防御。此缓解措施可通过以下措施实施：强制实施签名代码执行：供应商签名驱动程序强制：证书吊销管理：第三方软件验证：CI/CD 管道中的脚本完整性：代码签名的关键组件

### M1046 启动完整性（Boot Integrity）

引导完整性通过验证系统引导过程、操作系统及相关组件的完整性，确保系统安全启动。此缓解措施侧重于利用安全引导机制、硬件根信任和运行时完整性检查，防止引导序列期间被篡改。它旨在阻止试图修改系统固件、引导加载程序或关键操作系统组件的攻击者。此缓解措施可通过以下措施实施：实施安全启动：利用 TPM：启用引导加载程序密码：运行时完整性监控：

### M1047 审计（Audit）

审计是记录活动并对活动及系统配置进行系统审查和分析的过程。审计的主要目的是检测异常并识别环境中的潜在威胁或弱点。适当的审计配置还有助于满足合规要求。审计过程包括对用户行为和系统日志的定期分析，以支持主动安全措施。审计适用于组织内使用的所有系统，从建筑物前门到访问文件服务器上的文件。对于医疗、金融和政府等受监管行业，审计被认为更为关键，因为这些行业的合规要求需要对用户和系统活动进行严格跟踪。此缓解措施可通过以下措施实施：系统审计：权限审计：软件审计：配置审计：网络审计：

### M1048 应用程序隔离与沙箱（Application Isolation and Sandboxing）

应用程序隔离与沙箱是指将代码执行限制在受控且隔离的环境（例如虚拟环境、容器或沙箱）中的技术。此方法通过限制对敏感资源和关键操作的访问，防止潜在恶意代码影响系统或网络的其余部分。目标是遏制威胁并最小化其影响。此缓解措施可通过以下措施实施：浏览器沙箱：应用程序虚拟化：电子邮件附件沙箱：端点沙箱：

### M1049 防病毒/反恶意软件（Antivirus/Antimalware）

防病毒/反恶意软件解决方案利用签名、启发式和行为分析来检测、阻断和修复恶意软件，包括病毒、木马、勒索软件和间谍软件。这些解决方案持续监控端点和系统中的已知恶意模式以及表明已被攻陷的可疑行为。防病毒/反恶意软件软件应部署在所有设备上，并通过自动更新确保抵御最新威胁。此缓解措施可通过以下措施实施：基于签名的检测：基于启发式的检测：行为检测（行为防护）：实时扫描：云辅助威胁情报：实施工具：

### M1050 漏洞利用防护（Exploit Protection）

部署能够检测、阻断并缓解表明软件漏洞利用的条件的能力。这些能力旨在通过对漏洞进行处理、监控异常行为以及应用漏洞利用缓解技术来加固系统和软件，从而防止被利用。操作系统漏洞利用防护：第三方端点安全：虚拟补丁：使用场景：使用工具实施虚拟补丁，在应用官方补丁之前缓解应用程序或操作系统中的漏洞。实施方式：使用入侵防护系统（IPS）阻断对过时应用程序中已知漏洞的利用尝试。加固应用程序配置：

### M1051 更新软件（Update Software）

软件更新通过应用供应商提供的补丁和升级，确保系统免受已知漏洞影响。定期更新可减少攻击面，并防止攻击者利用已知安全缺口。这包括为操作系统、应用程序、驱动程序和固件打补丁。此缓解措施可通过以下措施实施：定期操作系统更新、应用程序打补丁、固件更新、紧急补丁部署、集中式补丁管理、实施工具、补丁管理工具：漏洞扫描工具：

### M1052 用户账户控制（UAC）（User Account Control）

用户账户控制（UAC）是 Microsoft Windows 中的一项安全功能，可防止对操作系统进行未授权更改。当某项操作需要提升权限时，UAC 会提示用户确认或提供管理员凭据。适当配置 UAC 可降低权限提升攻击的风险。此缓解措施可通过以下措施实施：全局启用 UAC：要求凭据提示：限制内置管理员账户：在组策略中将内置管理员账户的管理员批准模式设置为“已启用”。保护 UAC 提示：防止 UAC 绕过：监控 UAC 相关事件：实施工具、内置 Windows 工具：端点安全解决方案：第三方安全工具：

### M1053 数据备份（Data Backup）

数据备份涉及获取并安全存储来自最终用户系统和关键服务器的数据备份。它确保在系统被攻陷、勒索软件攻击或其他中断发生时数据仍然可用。备份过程应包括加固备份系统、实施安全存储解决方案，并使备份与企业网络隔离，以防止在真实事件期间被攻陷。此缓解措施可通过以下措施实施：定期备份计划：使用场景：确保关键数据及时且一致地备份。实施方式：为所有关键服务器和系统安排每日增量备份和每周完整备份。不可变备份：使用场景：保护备份免遭修改或删除，即使攻击者也无法做到。实施方式：对备份使用一次写入多次读取（WORM）存储，防止勒索软件加密或删除备份文件。备份加密：使用场景：在传输和存储期间保护数据完整性和机密性。实施方式：在将备份存储到本地、云端或远程位置之前，使用强加密协议（例如 AES-256）对其进行加密。异地备份存储：使用场景：确保物理灾难或现场入侵期间的数据可用性。实施方式：使用基于云的解决方案（如 AWS S3、Azure Backup）或物理异地存储来维护关键数据的副本。备份测试：使用场景：验证备份完整性并确保可恢复性。实施方式：定期测试数据恢复过程，确保备份未损坏且可快速恢复。

### M1054 软件配置（Software Configuration）

软件配置是指对应用程序、中间件、数据库或其他软件的设置进行以安全为重点的调整，以缓解潜在威胁。这些更改有助于减少攻击面、强制实施最佳实践并保护敏感数据。此缓解措施可通过以下措施实施：对应用程序设置执行安全审查：实施访问控制和权限：启用日志记录和监控：定期更新和打补丁软件：禁用不必要的功能或服务：测试配置更改：实施工具、配置管理工具：安全基准测试工具：漏洞管理解决方案：日志记录和监控工具：

### M1055 不予缓解（Do Not Mitigate）

“不予缓解”类别强调了一些场景，在这些场景中，尝试缓解某项特定技术可能会无意中增加组织的安全风险或运营不稳定性。这可能由于系统复杂性、关键流程的集成或引入新漏洞的可能性而发生。这些情况可能需要采用检测、监控或响应等替代策略，而非直接缓解。“不予缓解”类别强调评估缓解工作与整体系统完整性之间权衡的重要性。此缓解措施可通过以下措施实施：缓解存在风险复杂系统：降低安全覆盖范围的风险：引入新漏洞：对性能和可用性产生负面影响：

### M1056 攻陷前（Pre-compromise）

攻陷前缓解涉及采取主动措施和防御，以防止攻击者在攻击的侦察和资源开发阶段成功识别并利用弱点。这些活动侧重于减少组织的攻击面、识别攻击者的准备工作，并增加攻击者成功实施行动的难度。此缓解措施可通过以下措施实施：限制信息暴露：保护域名和 DNS 基础设施：外部监控：威胁情报：内容和电子邮件防护：培训与意识：

### M1057 数据防泄漏（DLP）（Data Loss Prevention）

数据防泄漏（DLP）涉及实施策略和技术，以识别、分类、监控和控制组织内敏感数据的流动。这包括保护表明个人身份信息（PII）、知识产权或财务数据的数据格式，防止其被未授权访问、传输或外传。DLP 解决方案与网络、端点和云平台集成，以强制实施安全策略并防止意外或恶意的数据泄漏。此缓解措施可通过以下措施实施：敏感数据分类：外传限制：传输中数据监控：端点数据保护：云数据安全：

### M1058 防病毒/反恶意软件（Antivirus/Antimalware）

移动安全产品（例如移动威胁防御 MTD）针对某些行为提供各种基于设备的缓解措施。

### M1059 不予缓解（Do Not Mitigate）

此类别用于关联那些缓解措施可能增加被攻陷风险、因此不建议采取缓解的相关技术。

### M1060 带外通信通道（Out-of-Band Communications Channel）

建立安全的带外通信通道，以确保在安全事件、数据完整性攻击或网络内通信失败期间关键通信的连续性。带外通信是指使用不依赖于可能被攻陷的主网络基础设施的替代性独立通信路径。此方法可包括安全消息应用、加密电话线路、卫星通信或专用应急通信系统。利用这些替代通道可降低攻击者截获、中断或篡改敏感通信的风险，并有助于协调有效的事件响应。

### M1061 限制软件/软件包安装（Limit Software/Package Installation）

防止在 ICS 资产上未经授权安装软件。

---

## 四、数据源（Data Sources）与数据组件（Data Components）

### 4.1 数据源（Data Sources）

#### DS0001 固件（Firmware）

为主机的硬件和设备提供低级控制的计算机软件，例如 BIOS 或 UEFI/EFI。

#### DS0002 用户账户（User Account）

表示用户、设备、服务或应用程序的配置文件，用于认证和访问资源。

#### DS0003 计划作业（Scheduled Job）

可在特定时间或按循环计划在后台执行的自动化任务（例如 Cron 守护进程、任务计划程序、BITS）。

#### DS0004 恶意软件仓库（Malware Repository）

通过共享或提交的样本获得的、关于攻击者使用的恶意软件（投放器、后门等）的信息。

#### DS0005 WMI（Windows 管理规范）（WMI）

用于管理数据和操作的基础设施，支持对 Windows 个人计算机和服务器进行本地和远程管理。

#### DS0006 Web 凭据（Web Credential）

用于向 Web 应用程序和服务进行认证的凭据材料，例如会话 Cookie 或令牌。

#### DS0007 映像（Image）

用于将虚拟机/可引导磁盘部署到本地或第三方云环境的单个文件。

#### DS0008 内核（Kernel）

位于计算机操作系统核心的程序，驻留在内存中并促进硬件与软件组件之间的交互。

#### DS0009 进程（Process）

由至少一个线程执行的计算机程序实例。进程具有用于进程可执行文件、已加载模块（DLL 或共享库）的内存空间，以及包含从用户输入到应用程序专用数据结构等内容的已分配内存区域。

#### DS0010 云存储（Cloud Storage）

在本地或由第三方提供商托管的数据对象存储基础设施，通过网络连接和/或 API 向用户提供。

#### DS0011 模块（Module）

由一个或多个共享类和接口组成的可执行文件，例如可移植可执行（PE）格式二进制文件/动态链接库（DLL）、可执行与可链接格式（ELF）二进制文件/共享库，以及 Mach-O 格式二进制文件/共享库。

#### DS0012 脚本（Script）



#### DS0013 传感器健康状态（Sensor Health）

来自主机遥测的信息，提供有关系统状态、错误或其他值得注意的功能活动的洞察。

#### DS0014 Pod（Pod）



#### DS0015 应用程序日志（Application Log）

由第三方服务（例如邮件服务器、Web 应用程序或其他设备）收集的事件的事件（而非由原生操作系统或平台收集）。

#### DS0016 驱动器（Drive）

一种非易失性数据存储设备（硬盘、软盘、USB 闪存驱动器），具有至少一个格式化分区，通常挂载到文件系统和/或分配驱动器号。

#### DS0017 命令（Command）

给予计算机程序（充当某种解释器）以执行特定任务的指令。

#### DS0018 防火墙（Firewall）

一种网络安全系统，在端点本地运行或作为远程服务（例如云环境）运行，基于预定义规则监控和控制入站/出站网络流量。

#### DS0019 服务（Service）

配置为在后台持续执行并执行系统任务的计算机进程，在某些情况下在用户登录之前即已运行。

#### DS0020 快照（Snapshot）

云卷（文件、设置等）在某个时间点的副本，可在云环境中创建和/或部署。

#### DS0021 身份伪装（Persona）（Persona）

一种恶意的在线身份，代表常被攻击者用于社会工程或以其他方式针对受害者的用户。

#### DS0022 文件（File）

由 I/O 系统管理的计算机资源对象，用于存储数据（例如图像、文本、视频、计算机程序或任何其他各种媒体）。

#### DS0023 命名管道（Named Pipe）

允许本地或跨网络进行进程间通信的机制。命名管道通常表现为文件，进程附加到该文件上。

#### DS0024 Windows 注册表（Windows Registry）

一种 Windows 操作系统分层数据库，存储软件程序、硬件设备、用户偏好和操作系统配置的大量信息与设置。

#### DS0025 云服务（Cloud Service）

在本地或由第三方提供商托管的基础设施、平台或软件，通过网络连接和/或 API 向用户提供。

#### DS0026 Active Directory（活动目录）（Active Directory）

一个数据库和一组服务，使管理员能够管理权限、对网络资源的访问以及存储的数据对象（用户、组、应用程序或设备）。

#### DS0027 驱动程序（Driver）

操作或控制连接到计算机的特定类型设备的计算机程序。为硬件设备提供软件接口，使操作系统和其他计算机程序能够访问硬件功能，而无需了解所使用硬件的精确细节。

#### DS0028 登录会话（Logon Session）

在系统或资源（本地、域或云）上发生的登录，用户/设备在成功认证和授权后获得访问权限。

#### DS0029 网络流量（Network Traffic）

跨网络传输的数据（例如 Web、DNS、邮件、文件等），其要么被汇总（例如 Netflow），和/或以可分析格式捕获为原始数据（例如 PCAP）。

#### DS0030 实例（Instance）

运行工作负载的虚拟服务器环境，在本地或由第三方云提供商托管。

#### DS0031 集群（Cluster）

一组一起管理的容器化计算资源，但具有独立的节点来执行各种任务和/或应用程序。

#### DS0032 容器（Container）

虚拟化软件的标准单元，将代码及其所有依赖项打包在一起，使应用程序能够从一个计算环境快速可靠地运行到另一个计算环境。

#### DS0033 网络共享（Network Share）

使用网络协议（例如服务器消息块 SMB 或网络文件系统 NFS）从一个主机向其他主机提供的存储资源（通常是文件夹或驱动器）。

#### DS0034 卷（Volume）

在本地或由第三方提供商托管的块对象存储，通常以虚拟化硬盘的形式提供给资源。

#### DS0035 互联网扫描（Internet Scan）

通常通过主动网络流量探测或网络爬虫获得的、关于连接到公共互联网的各种资源类型服务器的信息。

#### DS0036 组（Group）

共享相同计算机和/或网络资源访问权限并具有共同安全权限的多个用户账户的集合。

#### DS0037 证书（Certificate）

一种数字文档，突出显示所有者身份等信息，用于在加密网络通信时向所用公钥灌输信任。

#### DS0038 域名（Domain Name）

通常通过注册或活动日志获得的、关于一个或多个以人类可读名称注册的 IP 地址的信息（例如 mitre.org）。

#### DS0039 资产（Asset）

包含有关网络内发现的设备集合及其当前软件和配置信息的数据源。

#### DS0040 运营数据库（Operational Databases）

运营数据库包含有关运营流程状态及相关设备的信息，包括任何测量值、事件、历史记录或已发生的告警。

#### DS0041 应用程序审查（Application Vetting）



#### DS0042 用户界面（User Interface）



### 4.2 数据组件（Data Components）

#### DC0001 计划作业创建（Scheduled Job Creation）

建立将在预定义时间或基于特定触发器执行的任务或作业。

#### DC0002 用户账户认证（User Account Authentication）

用户、服务或应用程序尝试获得对网络、系统或基于云的资源的访问（包括成功和失败的登录尝试）。这通常涉及凭据，例如密码、令牌、多因素认证（MFA）或生物特征验证。

#### DC0003 恶意软件元数据（Malware Metadata）

关于恶意载荷的上下文数据，例如编译时间、文件哈希，以及水印或其他可识别的配置信息。

#### DC0004 固件修改（Firmware Modification）

对固件所做的更改，可能包括其设置、配置或底层数据。这可能包括对主引导记录（MBR）、卷引导记录（VBR）或对系统引导和功能至关重要的其他固件组件的更改。此类修改通常是攻击者活动的迹象，包括恶意软件持久化和系统被攻陷。示例：此数据组件可通过以下措施收集：

#### DC0005 计划作业元数据（Scheduled Job Metadata）

关于计划作业的上下文数据，可能包括名称、时间、命令等信息。

#### DC0006 Web 凭据创建（Web Credential Creation）

新 Web 凭据材料的初始构建（例如 Windows EID 1200 或 4769）。

#### DC0007 Web 凭据使用（Web Credential Usage）

用户尝试通过提供 Web 凭据来获得对网络或计算资源的访问（例如 Windows EID 1202）。

#### DC0008 WMI 创建（WMI Creation）

WMI 对象的初始构建，例如筛选器、使用者、订阅、绑定或提供程序。

#### DC0009 用户账户删除（User Account Deletion）

从操作系统、云身份管理系统或目录服务中移除用户、服务或机器账户。

#### DC0010 用户账户修改（User Account Modification）

对现有用户、服务或机器账户所做的更改，包括属性、权限、角色、认证方法或组成员身份的变更。

#### DC0011 恶意软件内容（Malware Content）

存储在恶意软件仓库中的恶意载荷的代码、字符串、签名及其他识别特征。它包括静态（基于文件）和动态（基于行为或执行）组件，可用于威胁情报、检测和防御目的的分析。示例：数据收集措施：

#### DC0012 计划作业修改（Scheduled Job Modification）

对现有计划作业所做的更改，包括对其执行参数、命令载荷或执行时间的修改。

#### DC0013 用户账户元数据（User Account Metadata）

关于账户的上下文数据，可能包括用户名、用户 ID、环境数据等。

#### DC0014 用户账户创建（User Account Creation）

在操作系统、云环境或身份管理系统内新建立用户、服务或机器账户。

#### DC0015 映像创建（Image Creation）

在云环境中虚拟机器映像的初始构建。虚拟机映像是包含操作系统和已安装应用程序的模板，可部署以创建新虚拟机。监控这些映像的创建非常重要，因为攻击者可能创建自定义映像以包含恶意软件或错误配置供以后利用。示例：

#### DC0016 模块加载（Module Load）

当进程或程序动态地将共享库、模块或插件附加到其内存空间时。此操作通常是为了扩展应用程序功能、访问共享系统资源或与内核模式组件交互。

#### DC0017 云存储枚举（Cloud Storage Enumeration）

云存储枚举涉及检索云环境中可用云存储基础设施（例如存储桶、容器或对象）的列表。此活动可能是出于合法管理目的，也可能是试图识别可访问存储资源的攻击者的恶意侦察。示例：

#### DC0018 主机状态（Host Status）

日志、消息及其他工件，用于突出显示基于主机的安全传感器（例如端点检测与响应 EDR 代理、防病毒软件、日志服务和系统监控工具）的健康状况和运行状态。监控传感器健康状况对于检测错误配置、传感器故障、篡改或攻击者蓄意规避安全控制至关重要。数据收集措施：

#### DC0019 Pod 创建（Pod Creation）

在容器化环境中新 Pod 的初始部署或实例化。这包括手动创建 Pod、通过编排工具（Kubernetes）创建，或通过基础设施即代码（IaC）配置创建。Pod 是 Kubernetes 中最小的可部署单元，通常包含一个或多个容器。创建方法包括：直接 Pod 部署（kubectl run、kubectl apply）、通过 CI/CD 管道自动部署（例如 ArgoCD、Jenkins、GitOps）、基础设施即代码（IaC）模板（例如 Terraform、Helm Charts）、通过 Kubernetes 控制平面基于 API 的部署（create_pod API 调用）。Pod 可以是临时的（短期存在）或持久的（StatefulSet 或 Deployment 的一部分）。数据收集措施：

#### DC0020 进程修改（Process Modification）

对正在运行的进程所做的更改，例如将数据写入内存、修改执行行为或向现有进程注入代码。攻击者频繁修改进程以执行恶意载荷、规避检测或获得提升的权限。

#### DC0021 OS API 执行（OS API Execution）

进程对操作系统提供的应用程序编程接口（API）的调用。这些调用对于与系统资源（例如内存、文件和硬件）交互或执行系统级任务至关重要。监控这些调用可以深入了解进程的意图，尤其是当进程是恶意的时候。

#### DC0022 云存储删除（Cloud Storage Deletion）

云存储删除是指移除或破坏云环境中的云存储基础设施，例如存储桶、容器或目录。监控此活动对于检测潜在的未授权或恶意行为（例如攻击者的数据破坏，或可能导致数据丢失的意外删除）至关重要。示例：此数据组件可通过以下措施收集：为云存储服务启用日志记录、集中式日志记录与分析。

#### DC0023 云存储修改（Cloud Storage Modification）

云存储修改涉及跟踪对云存储基础设施所做的更改，包括对设置、权限或存储数据的更新。示例包括修改对象访问控制列表（ACL）、上传新对象或更新存储桶策略。示例：AWS S3：上传对象或修改其 ACL。Azure Blob Storage：更新 blob 的元数据或权限。Google Cloud Storage：更新对象的生命周期策略，或更改存储桶策略。OpenStack Swift：修改容器设置或上传新对象。

#### DC0024 云存储创建（Cloud Storage Creation）

云存储创建是指在云环境中初始创建新的云存储资源，例如存储桶、容器或目录。跟踪此操作至关重要，因为它可能表示合法的资源配置，也可能是攻击者为暂存、存储或外传数据而采取的未授权行为。示例：

#### DC0025 云存储访问（Cloud Storage Access）

云存储访问是指检索或与云基础设施中存储的数据进行交互。此数据组件包括读取、下载或访问云存储系统内文件和对象等活动。常见示例包括 AWS S3 中的 GetObject 等 API 调用，其从云存储桶中检索对象。示例：

#### DC0026 映像删除（Image Deletion）

移除云基础设施中的虚拟机映像（例如 Azure Compute Service Images DELETE）。示例：此数据组件可通过以下措施收集：启用云平台日志记录、API 监控、云 SIEM 集成、事件关联。

#### DC0027 云存储元数据（Cloud Storage Metadata）

云存储元数据提供关于云存储基础设施及其相关活动的上下文信息。此数据可能包括存储名称、大小、所有者、权限、创建日期、区域和活动元数据等属性。它对于监控、审计和识别云存储环境中的异常至关重要。示例：

#### DC0028 映像元数据（Image Metadata）

与虚拟机映像相关的上下文信息，例如其名称、资源组、状态（活动或非活动）、类型（自定义或预构建）、大小、创建日期和权限。此元数据对于理解云环境中虚拟机映像的状态和配置至关重要。示例：

#### DC0029 脚本执行（Script Execution）

通过解释器执行包含代码的文本文件。

#### DC0030 Pod 修改（Pod Modification）

对容器化集群中 Pod 的配置或控制数据所做的更改。这可以包括更新设置，例如资源限制、环境变量、注解、标签，甚至 Pod 内运行的容器。Pod 修改通常使用 kubectl set、kubectl patch 或 kubectl edit 等命令执行。数据收集措施：

#### DC0031 内核模块加载（Kernel Module Load）

将内核模块加载到操作系统内核的过程。内核模块是扩展内核功能的目标文件，例如添加对设备驱动程序、新文件系统或附加系统调用的支持。此操作可以是合法的（例如加载驱动程序），也可以是恶意的（例如添加 rootkit）。数据收集措施：

#### DC0032 进程创建（Process Creation）

指操作系统初始化新进程（可执行文件）的事件。这可能涉及父子进程关系、进程参数和环境变量。监控进程创建对于检测恶意行为至关重要，例如执行未经授权的二进制文件、脚本滥用或权限提升尝试。

#### DC0033 进程终止（Process Termination）

系统上正在运行的进程的退出或终止。这可能是由于正常操作、用户发起的命令，或恶意行为（例如恶意软件终止进程以禁用安全控制）。

#### DC0034 进程元数据（Process Metadata）

关于正在运行的进程的上下文数据，可能包括环境变量、映像名称、用户/所有者等信息。

#### DC0035 进程访问（Process Access）

指一个进程尝试打开另一个进程的事件，通常是为了检查或操纵其内存、访问句柄或修改执行流程。监控这些访问尝试可以为良性和恶意行为提供有价值的洞察，例如调试、进程间通信（IPC）或进程注入。数据收集措施：

#### DC0036 映像修改（Image Modification）

对虚拟机映像所做的更改，包括设置和/或控制数据（例如 Azure Compute Service Images PATCH）。

#### DC0037 Pod 枚举（Pod Enumeration）

提取容器化集群环境中正在运行或现有 Pod 的列表。Pod 是 Kubernetes 集群中最小的可部署单元，通常代表一个应用程序或工作负载。Pod 枚举可深入了解集群中运行的应用程序的结构和状态，例如 Pod 名称、其命名空间及其相关元数据。数据收集措施：

#### DC0038 应用程序日志内容（Application Log Content）

应用程序日志内容是指由应用程序或服务生成的日志，提供其活动记录。这些日志可能包括来自 Web、邮件或其他应用程序的指标、错误、性能数据和运营告警。这些日志对于监控应用程序行为以及检测恶意活动或异常至关重要。示例：

#### DC0039 文件创建（File Creation）

在系统或网络存储上创建新文件。此操作通常表示诸如保存文档、写入数据或部署文件之类的操作。记录这些事件有助于识别合法或潜在恶意的文件创建活动。示例包括记录文件创建事件（例如 Sysmon 事件 ID 11 或 Linux auditd 日志）。

#### DC0040 文件删除（File Deletion）

指从系统或存储设备移除文件的事件。这些事件可能表示合法的日常维护活动，也可能表示攻击者试图掩盖痕迹等恶意行为。监控文件删除有助于组织识别未经授权或可疑的活动。

#### DC0041 服务元数据（Service Metadata）

关于服务/守护进程的上下文数据，可能包括名称、服务可执行文件、启动类型等信息。

#### DC0042 驱动器创建（Drive Creation）

为数据存储设备（例如 USB、网络共享或外部硬盘）分配新驱动器号或创建挂载点的活动，使其内容能够在主机系统上被访问。示例：

#### DC0043 防火墙禁用（Firewall Disable）

防火墙服务的停用、错误配置或完全停止，无论发生在主机上还是云控制平面中。此类活动可能涉及关闭防火墙、修改规则以禁用防护，或删除防火墙相关配置和活动日志。示例：此数据组件可通过以下措施收集：云控制平面、主机级防火墙、网络级监控、SIEM 和 CSPM 工具。

#### DC0044 防火墙枚举（Firewall Enumeration）

查询并提取可用防火墙或其相关配置和规则的列表。此活动可跨主机系统和云控制平面发生，提供对保护环境的防火墙状态和配置的洞察。示例：

#### DC0045 Windows 注册表键删除（Windows Registry Key Deletion）

在 Windows 操作系统中移除注册表键。数据收集措施：

#### DC0046 驱动器修改（Drive Modification）

对数据存储设备的驱动器号、挂载点或其他属性的更改，可能涉及重新分配、重命名、权限更改或其他修改。示例：此数据组件可通过以下措施收集：Windows 事件日志、Linux 系统日志、macOS 系统日志、端点检测与响应（EDR）工具、SIEM 工具。

#### DC0047 快照枚举（Snapshot Enumeration）

列出或检索云环境中现有快照的元数据的过程。数据收集措施：

#### DC0048 命名管道元数据（Named Pipe Metadata）

关于系统上命名管道的上下文数据，包括管道名称和创建进程（例如 Sysmon EID 17-18）。数据收集措施：

#### DC0049 快照删除（Snapshot Deletion）

移除云存储卷、虚拟机（VM）或数据库的某个时间点的备份。数据收集措施：

#### DC0050 Windows 注册表键访问（Windows Registry Key Access）

打开特定 Windows 注册表键的操作，通常是为了读取其关联的值。此活动可用于系统配置、应用程序设置检索和安全策略。

#### DC0051 防火墙规则修改（Firewall Rule Modification）

创建、删除或更改防火墙规则以允许或阻止特定网络流量。监控这些规则的更改对于检测错误配置、未授权访问或绕过网络防护的恶意企图至关重要。示例：此数据组件可通过以下措施收集：云控制平面、基于主机的防火墙、SIEM 集成、API 监控。

#### DC0052 社交媒体（Social Media）

由攻击者建立、攻陷或以其他方式获取，用于实施侦察、影响行动、社会工程或其他网络威胁。数据收集措施：

#### DC0053 防火墙元数据（Firewall Metadata）

关于防火墙的上下文信息，包括其配置、策略、状态，以及名称和关联规则等其他细节。此元数据为了解云控制平面和主机系统中防火墙的运行状态和配置提供有价值的洞察。示例：此数据组件可通过以下措施收集：云控制平面、基于主机的防火墙、SIEM 集成、API 监控、端点检测与响应（EDR）。

#### DC0054 驱动器访问（Drive Access）

指访问数据存储设备（例如硬盘、SSD、USB 或网络挂载驱动器）的行为。此数据组件记录驱动器的打开或挂载，捕获在分配的驱动器号（例如 C:\、/mnt/drive）或挂载点内读取、写入或执行文件等活动。示例：

#### DC0055 文件访问（File Access）

指文件被打开或访问、使其内容对请求者可用的事件。这包括授权或未授权实体读取、执行文件或与文件交互。示例包括记录文件访问事件（例如 Windows 事件 ID 4663）、监控文件读取以及检测异常的文件访问模式。示例：

#### DC0056 Windows 注册表键创建（Windows Registry Key Creation）

在 Windows 操作系统中新建立注册表键。

#### DC0057 快照创建（Snapshot Creation）

获取云存储卷（文件、设置、配置等）、虚拟机（VM）或数据库的时间点副本的过程，该副本可在云环境中创建和部署。

#### DC0058 快照修改（Snapshot Modification）

对云快照的元数据、属性或控制设置所做的更改。这些修改可能涉及调整访问权限、更改保留策略或更改加密设置。数据收集措施：

#### DC0059 文件元数据（File Metadata）

关于文件的上下文信息，包括文件名、大小、类型、内容（例如签名、头部、媒体）、用户/所有者、权限、时间戳及其他相关属性等属性。文件元数据提供对文件特征的洞察，可用于检测恶意活动、未授权修改或其他异常。示例：

#### DC0060 服务创建（Service Creation）

在操作系统上注册新服务或守护进程。数据收集措施：

#### DC0061 文件修改（File Modification）

对文件所做的更改，包括对其内容、元数据、访问权限或属性的更新。这些修改可能表示合法活动（例如软件更新）或未经授权的更改（例如篡改、勒索软件或攻击者修改）。示例：

#### DC0062 快照元数据（Snapshot Metadata）

关于快照的上下文数据，可能包括 ID、类型和状态等信息。

#### DC0063 Windows 注册表键修改（Windows Registry Key Modification）

对现有注册表键或其值所做的更改。这些修改可包括更改权限、修改存储的数据或更新配置设置。数据收集措施：

#### DC0064 命令执行（Command Execution）

命令执行涉及监控和捕获操作系统或应用程序内文本命令（包括 shell 命令、cmdlet 和脚本）的执行。这些命令可能包含参数或变量，通常通过 cmd.exe、bash、zsh、PowerShell 等解释器执行，或通过编程方式执行。示例：

#### DC0065 服务修改（Service Modification）

对现有服务或守护进程所做的更改，例如修改服务名称、启动类型、执行参数或安全配置。

#### DC0066 Active Directory 对象修改（Active Directory Object Modification）

对 AD 对象（例如用户、组、组织单位 OU）的更改记录为事件 ID 5136（对象修改）或 5163（属性更改）。示例：

#### DC0067 登录会话创建（Logon Session Creation）

在成功认证尝试后成功建立新用户会话。这通常表示用户提供了有效凭据或认证令牌，且系统已启动与该用户账户关联的会话。此数据对于跟踪认证事件和识别潜在未授权访问至关重要。示例：

#### DC0068 Active Directory 对象删除（Active Directory Object Deletion）

AD 中的对象删除（例如用户账户、组、OU）记录为事件 ID 5141。示例：数据收集措施：

#### DC0069 云服务修改（Cloud Service Modification）

云服务修改是指对云服务的配置、设置或数据所做的更改。这些修改可包括管理性更改，例如启用或禁用功能、更改权限或删除关键组件。监控这些更改对于检测潜在的错误配置或恶意活动至关重要。示例：

#### DC0070 云服务元数据（Cloud Service Metadata）

云服务元数据是指关于云服务的上下文和描述性信息，包括其名称、类型、用途、配置及围绕它们的活动。此元数据对于理解云服务的角色和功能、其运行状态及其潜在滥用至关重要。示例：

#### DC0071 Active Directory 对象访问（Active Directory Object Access）

对象访问是指 AD 对象（例如用户账户、组、策略）被访问或查询的活动。示例：Windows 事件 ID 4663 记录对象访问尝试。示例：数据收集措施：

#### DC0072 容器创建（Container Creation）

“容器创建”数据组件捕获有关在容器化环境中容器初始构建的详细信息。这包括新容器被实例化的事件，例如通过 Docker、Kubernetes 或其他容器编排平台。监控这些事件有助于检测未经授权或潜在恶意的容器创建。示例：

#### DC0073 实例修改（Instance Modification）

对虚拟机（VM）或计算实例所做的更改，包括对其配置、元数据、附加策略或运行状态的变更。此类修改可包括更新元数据、附加或分离资源策略、调整实例大小或修改网络配置。示例：数据收集措施：

#### DC0074 驱动程序元数据（Driver Metadata）

指关于驱动程序的上下文数据，包括其属性、功能和活动。这可能涉及驱动程序的来源、完整性、加密签名、使用期间报告的问题以及运行时行为等细节。示例包括驱动程序完整性检查、哈希验证或错误报告期间捕获的元数据。示例：此数据组件可通过以下措施收集：Windows、Linux、macOS、SIEM 工具、漏洞管理工具。

#### DC0075 实例枚举（Instance Enumeration）

检索或查询云基础设施中虚拟机实例或计算实例列表的过程。此活动提供所有可用或正在运行的实例的视图，通常包括实例 ID、名称、状态和配置详情等相关元数据。示例：数据收集措施：

#### DC0076 实例创建（Instance Creation）

在云基础设施环境内虚拟机（VM）或计算实例的初始配置和构建。此活动涉及定义和分配 CPU、内存、存储和网络等资源，以启动新的计算实例。示例：

#### DC0077 容器启动（Container Start）

“容器启动”数据组件捕获与容器化环境中容器激活或调用相关的事件。这包括启动先前停止的容器、重启现有容器，或初始化容器以供运行时使用。监控这些活动对于识别未经授权或意外的容器激活至关重要，这些活动可能表明潜在的攻击者活动或错误配置。示例：此数据组件可通过以下措施收集：

#### DC0078 网络流量流向（Network Traffic Flow）

汇总的网络数据包数据，捕获会话级详细信息，例如源/目标 IP、端口、协议类型、时间戳和数据量，而不存储完整的数据包载荷。这通常用于流量分析、异常检测和网络性能监控。

#### DC0079 驱动程序加载（Driver Load）

附加驱动程序的过程，驱动程序是允许操作系统和应用程序与硬件设备交互的软件组件，可附加到系统的用户模式或内核模式。这可以包括良性行为（例如硬件驱动程序）或恶意行为（例如 rootkit 或未签名驱动程序）。示例：

#### DC0080 实例启动（Instance Start）

云基础设施中虚拟机实例的启动或激活。此操作通常涉及启动先前已停止或暂停的现有实例，使其恢复运行。示例：

#### DC0081 实例删除（Instance Deletion）

云基础设施中虚拟机（VM）或计算实例的移除。此活动导致已分配资源（例如 CPU、内存、存储）的终止和删除，使该实例无法供将来使用。示例：

#### DC0082 网络连接创建（Network Connection Creation）

网络会话的初始建立，其中系统或进程发起与本地或远程端点的连接。这通常涉及捕获套接字信息（源/目标 IP、端口、协议）并跟踪会话元数据。监控这些事件有助于检测横向移动、数据外传和命令与控制（C2）活动。数据收集措施：

#### DC0083 云服务枚举（Cloud Service Enumeration）

云服务枚举涉及列出或查询云控制平面中的可用云服务。此活动通常用于识别云环境中的虚拟机、存储桶、计算集群或其他服务等资源。示例包括 AWS ECS ListServices、Azure ListAllResources 或 Google Cloud ListInstances 等 API 调用。示例：AWS 云服务枚举：攻击者收集有关现有 ECS 服务的详细信息，以识别权限提升或数据外传的机会。Azure 资源枚举：攻击者收集有关虚拟机、资源组和其他 Azure 资产的信息，用于侦察目的。Google Cloud 资源枚举：攻击者试图描绘环境并找到配置错误或利用率不足的资源加以利用。Office 365 服务枚举：攻击者可能寻找数据存储库或协作工具以窃取敏感信息。

#### DC0084 Active Directory 凭据请求（Active Directory Credential Request）

通过 Kerberos 或其他方法（例如 NTLM 和 LDAP 查询）请求认证凭据。示例：

#### DC0085 网络流量内容（Network Traffic Content）

完整的数据包捕获（PCAP）或会话数据，记录协议头部和载荷内容。这使分析人员能够检查命令与控制（C2）流量、数据外传以及网络通信中的其他可疑活动。与基于元数据的日志不同，完整内容分析能够实现更深入的协议检查、载荷解码和取证调查。数据收集措施：

#### DC0086 实例元数据（Instance Metadata）

关于实例及其周围活动的上下文数据，例如名称、类型或状态。

#### DC0087 Active Directory 对象创建（Active Directory Object Creation）

在 AD 中创建新对象，例如用户账户、组、组织单位（OU）或信任关系。记录为事件 ID 5137。示例：

#### DC0088 登录会话元数据（Logon Session Metadata）

关于登录会话的上下文数据，例如用户名、登录类型、访问令牌（安全上下文、用户 SID、登录标识符和登录 SID）以及其中发生的任何活动。

#### DC0089 实例停止（Instance Stop）

云基础设施中虚拟机实例的停用或关闭。此操作通常涉及停止正在运行的实例，从而暂停其运行并释放某些相关资源（例如 CPU 和内存）。示例：

#### DC0090 禁用云服务（Cloud Service Disable）

此数据组件指监控在云控制平面中停用或停止云服务的操作。示例包括禁用基本日志服务，例如 AWS CloudTrail（StopLogging API 调用）、Microsoft Azure Monitor Logs 或 Google Cloud 的 Operations Suite（原 Stackdriver）。禁用此类服务会阻碍对云环境中攻击者活动的可见性。示例：

#### DC0091 容器枚举（Container Enumeration）

“容器枚举”数据组件捕获与在容器化环境中列出和识别活动或可用容器相关的事件和操作。这包括有关正在运行、已停止或已配置容器的信息，例如其名称、ID、状态或关联映像。监控此活动对于检测未经授权的发现或侦察工作至关重要。示例：

#### DC0092 卷修改（Volume Modification）

对云卷所做的更改，包括其设置和控制数据（例如 AWS modify-volume）。

#### DC0093 证书注册（Certificate Registration）

证书注册是指收集和分析有关数字证书的信息，包括当前、已吊销和已过期的证书。证书透明度日志等来源及其他公共资源提供了对为特定域或组织颁发的证书的可见性。监控证书注册有助于识别潜在滥用，例如未经授权的证书或攻击者侦察的迹象。示例：此数据组件可通过以下措施收集：使用证书透明度监控器、分析证书吊销来源、利用公共扫描工具、自动化证书监控、与威胁情报集成。

#### DC0094 组修改（Group Modification）

对组所做的更改，例如成员身份、名称或权限（例如 Windows EID 4728 或 4732、AWS IAM UpdateGroup）。示例：数据收集措施：

#### DC0095 卷枚举（Volume Enumeration）

从云环境中提取的可用卷列表（例如 AWS describe-volumes）。

#### DC0096 被动 DNS（Passive DNS）

“域名：被动 DNS”捕获记录的历史和实时域名系统（DNS）数据。这包括随时间推移的域名到 IP 地址解析记录，使分析人员能够跟踪域名基础设施的演变、发现历史使用模式，并检测与域名及其关联 IP 地址相关的恶意活动。示例：此数据组件可通过以下措施收集：

#### DC0097 卷创建（Volume Creation）

在云或本地环境中块存储卷的初始配置，通常用于数据存储、备份或工作负载扩展。

#### DC0098 卷删除（Volume Deletion）

移除基于云或本地的块存储卷。此操作会永久删除已分配的存储，如果未备份，可能导致数据丢失。数据收集措施：

#### DC0099 组枚举（Group Enumeration）

从身份系统提取组列表可识别权限、角色或配置。攻击者可能利用高权限组或错误配置。示例：数据收集措施：

#### DC0100 卷元数据（Volume Metadata）

关于云卷及其周围活动的上下文数据，例如 ID、类型、状态和大小。

#### DC0101 域名注册（Domain Registration）

“域名：域名注册”数据组件捕获有关域名分配、所有权和元数据的信息。此信息通常来自 WHOIS 等注册机构，包括注册人姓名、联系信息、注册日期、到期日期和注册商详情等细节。此数据对于跟踪域名所有权、检测恶意域名注册以及识别攻击者行为趋势非常宝贵。示例：此数据组件可通过以下措施收集：

#### DC0102 网络共享访问（Network Share Access）

打开网络共享，使其内容对请求者可用（例如 Windows EID 5140 或 5145）。

#### DC0103 主动 DNS（Active DNS）

“域名：主动 DNS”数据组件捕获查询到的 DNS 注册数据，突出显示当前域名到 IP 地址的解析。此数据包括对 DNS 服务器的直接查询以及提供域名与关联 IP 地址之间映射的记录。它是跟踪活动基础设施和理解组织或攻击者网络足迹的关键资源。示例：此数据组件可通过以下措施收集：

#### DC0104 响应内容（Response Content）

捕获的网络流量，提供有关在互联网扫描期间收到的响应的详细信息。此数据包括协议头值（例如 HTTP 状态码、IP 头或 DNS 响应码）和响应体内容（例如 HTML、JSON 或原始数据）。示例：

#### DC0105 组元数据（Group Metadata）

组元数据包括名称、权限、用途以及关联用户账户或角色等属性，攻击者可能利用这些属性进行权限提升。示例：数据收集措施：

#### DC0106 响应元数据（Response Metadata）

在扫描期间收集的关于面向互联网资源的上下文信息，包括开放端口、运行服务、协议和版本等细节。此元数据通常来自对扫描结果的解读，有助于构建目标系统的画像。示例：数据收集措施：

#### DC0107 进程历史/实时数据（Process History/Live Data）

这包括维护从各种传感器或设备记录的历史或实时事件与遥测的任何数据存储。

#### DC0108 设备告警（Device Alarm）

这包括与意外设备功能相关的告警，例如关机、重启、故障或配置更改。

#### DC0109 进程/事件告警（Process/Event Alarm）

这包括为指示运营流程中的异常或令人关注的活动（例如温度升高/压力升高）而产生的任何过程告警或警报的列表。

#### DC0110 资产清单（Asset Inventory）

这包括有关网络上当前和预期设备的来源，包括制造商、型号和必要的标识符（例如 IP 和硬件地址）。

#### DC0111 软件（Software）

这包括部署到设备上的当前和预期软件或应用程序的来源，以及供应商产品的版本和补丁级别信息、任何应用程序的完整源代码和唯一标识符（例如哈希、签名）。

#### DC0112 API 调用（API Calls）

应用程序使用的 API 调用，可能表明存在恶意活动。

#### DC0113 网络通信（Network Communication）

网络通信捕获由应用程序或移动设备发起的出站或入站通信，包括所联系的域名、使用的协议以及与该通信关联的会话元数据。监控网络通信使防御者能够识别命令与控制流量、数据外传，或源自移动应用程序的可疑通信模式。示例、收集方法

#### DC0114 应用程序权限（Application Permission）

表示与移动应用程序关联的权限、授权或能力授予，包括应用程序声明的权限以及运行时授予或请求的权限。监控权限状态有助于防御者识别试图访问受保护设备资源（例如传感器、存储、通信接口或系统服务）的应用程序。示例包括：Android、iOS。

#### DC0115 受保护配置（Protected Configuration）

受保护配置表示通常仅限于管理员、系统服务或设备管理平台的安全敏感设备设置、安全策略或操作系统配置。监控这些配置能够检测试图削弱设备安全控制或更改可信设备关系的攻击者。示例 Android：iOS：

#### DC0116 权限请求（Permissions Request）

当应用程序请求新的或附加的权限时触发的系统提示。

#### DC0117 系统通知（System Notifications）

系统通知表示操作系统为响应应用程序操作、系统状态变化或安全事件而生成的警报、警告或状态消息。这些通知可能表明潜在的恶意活动或异常的应用程序行为。示例、收集方法

#### DC0118 系统设置（System Settings）

系统设置表示影响设备行为、应用程序权限、连接性或系统功能的用户可见或操作系统级配置设置。监控系统设置更改使防御者能够检测可能表明恶意活动或设备被攻陷的异常修改。收集方法

#### DC0119 应用程序资产（Application Assets）

应用程序资产表示与应用程序捆绑的静态或打包资源，其中可能包含可执行逻辑、配置数据或隐藏载荷。这些资产可能包括嵌入的二进制文件、脚本、配置文件、库或存储在应用程序包内的其他资源。攻击者可能在应用程序资产中隐藏恶意组件，以在安装或初始检查期间规避检测。示例 Android：iOS：收集方法、移动 EDR 应用程序检查、静态应用程序分析、安装或侧载期间的应用包扫描。

#### DC0123 应用程序状态（Application State）

应用程序状态表示移动应用程序在给定时间点的运行状态和生命周期上下文。这包括应用程序是在前台还是后台运行、其活动状态、最近的用户交互，以及生命周期状态之间的转换。监控应用程序状态有助于防御者识别可疑行为，例如应用程序在非活动状态、后台运行或没有近期用户交互时执行敏感操作。应用程序状态在检测正常用户驱动工作流之外发生的恶意活动时特别有用。示例 Android、iOS、数据收集措施、移动 EDR/MTD 运行时监控、操作系统生命周期事件遥测、应用程序运行时插桩、移动安全平台行为监控。

---

## 五、资产（Assets）

### A0001 工作站（Workstation）

工作站是人类操作员或工程师用于执行各种配置、编程、维护、诊断或运营任务的设备。工作站通常采用标准台式机或笔记本硬件及操作系统（例如 MS Windows），但运行专用的控制系统应用程序或诊断/管理软件，以支持与控制服务器或现场设备的接口。某些工作站在网络架构中具有固定位置，而另一些则是直接连接到各种现场设备以支持本地管理活动的瞬态设备。

### A0002 人机界面（HMI）（Human-Machine Interface (HMI)）

人机界面（HMI）是操作员用于监控运营流程实时状态并执行必要控制功能（包括调整设备参数）的系统。HMI 可以采用多种形式，包括与特定设备/控制器集成的专用屏幕或控制面板，或运行在标准操作系统（例如 MS Windows）上并与控制/SCADA 服务器接口的可定制软件 GUI 应用程序。HMI 对于确保操作员对运营流程具备充分的可见性和控制至关重要。

### A0003 可编程逻辑控制器（PLC）（Programmable Logic Controller (PLC)）

可编程逻辑控制器（PLC）是一种嵌入式可编程控制设备。PLC 通常采用模块化架构，使用独立模块支持其处理能力、通信介质和 I/O 接口。PLC 允许部署定制的程序/逻辑来控制或监控运营流程。该逻辑使用行业专用编程语言定义，例如 IEC 61131，其定义了设备程序中包含的任务和程序组织单元（POU）集合。PLC 通常还具有不同的运行模式（例如远程、运行、编程、停止），用于确定何时可以对设备编程或其是否应执行定制逻辑。

### A0004 远程终端单元（RTU）（Remote Terminal Unit (RTU)）

远程终端单元（RTU）是一种通常位于现场设备（例如 PLC、IED）与控制/SCADA 服务器之间的设备，支持多种通信接口和数据聚合功能。RTU 通常负责转发来自控制服务器的命令，以及收集来自现场设备的遥测、事件和告警。RTU 可实现为专用嵌入式设备、运行在加固型计算机上的软件平台，或使用 PLC 上的定制应用程序。

### A0005 智能电子设备（IED）（Intelligent Electronic Device (IED)）

智能电子设备（IED）是一种专用现场设备，旨在执行特定运营功能，通常用于电力领域的保护、监控或控制。IED 通常用于获取遥测数据，并基于可定制的参数/设置执行定制的控制算法/动作。IED 通常实现为专用嵌入式设备，并支持多种网络自动化协议以与 RTU 和控制服务器通信。

### A0006 数据历史库（Data Historian）（Data Historian）

数据历史库（data historian，或 historian）是用于收集和存储数据的系统，包括关于运营流程及支持设备的遥测、事件、告警和报警。历史库通常使用数据库来存储这些数据，并通常提供工具和接口以支持对这些数据的分析。数据历史库常用于支持各种工程或业务分析功能，因此通常需要来自企业网络的访问。数据历史库通常以分层范式工作，其中较低/站点级历史库收集和存储数据，随后聚合到站点/工厂级历史库。因此，数据历史库通常具有可从 ICS 网络外部访问的远程服务。许多数据历史库供应商设计其软件以在 ICS 与业务网络之间安全传输数据，而非要求业务系统直接访问 ICS 网络中的数据历史库。

### A0007 控制服务器（Control Server）

控制服务器通常是运行在现代服务器操作系统（例如 MS Windows Server）上的软件平台。该服务器通常使用一种或多种自动化协议（例如 Modbus、DNP3）与各种低级控制设备（例如远程终端单元 RTU 和可编程逻辑控制器 PLC）通信。控制服务器通常还提供一个接口/网络服务以连接 HMI。

### A0008 应用服务器（Application Server）

应用服务器被用于许多不同领域，以托管支持 ICS 所需的各种软件应用程序。示例功能可包括数据分析与报告、告警管理，以及不同控制服务器的管理/协调。应用服务器通常运行在现代服务器操作系统（例如 MS Windows Server）上。

### A0009 数据网关（Data Gateway）

数据网关是一种设备，支持 ICS 内不同系统、网络或协议之间的通信和数据交换。不同类型的数据网关用于执行各种功能，包括：数据网关通常对 ICS 内关键控制或监控数据的转发/传输至关重要。此外，这些设备通常具有各种远程网络服务，用于跨不同区域或网络进行通信。这些资产可专注于下面列出的单一功能，或这些功能的组合，以最佳适应行业用例。

### A0010 安全控制器（Safety Controller）

安全控制器通常是一种用于执行安全关键功能的现场设备。安全控制器通常支持部署定制程序/逻辑，类似于 PLC，但也可针对特定领域的功能/应用进行定制。安全控制器通常采用冗余硬件和处理器，以确保在组件故障时仍能可靠运行。

### A0011 虚拟专用网络（VPN）服务器（Virtual Private Network (VPN) Server）

VPN 服务器是一种设备，用于在其自身与其他远程 VPN 设备（包括现场 VPN）之间建立安全网络隧道。VPN 服务器可用于与单个远程设备建立安全连接，或通过对两个独立网络之间的所有数据进行封装，安全地桥接这两个网络之间的所有流量。VPN 服务器通常支持远程网络服务，现场 VPN 使用这些服务来发起现场设备与服务器之间安全 VPN 隧道的建立。

### A0012 跳板主机（Jump Host）

跳板主机是用于支持进入 ICS 网络或设备的远程管理会话的设备。该系统用于从外部网络（例如企业网络）安全地访问 ICS 环境。用户必须先远程登录跳板主机，然后才能访问 ICS 设备。跳板主机可以是使用常见远程访问协议（例如 RDP）的定制 Windows 服务器，也可以是专用访问管理设备。跳板主机通常执行各种安全功能以确保远程会话的真实性，包括认证、强制执行访问控制/权限，以及审计所有访问尝试。

### A0013 现场 I/O（Field I/O）

现场 I/O 是与控制器或数据聚合器通信的设备，用于发送输入数据或接收输出数据。输入数据可包括来自传感器的关于特定环境/设备状态的读数，而输出数据可包括发送回执行器的数据，使其执行动作或更改参数值。这些设备通常是运行在轻量级嵌入式操作系统或 RTOS 上的嵌入式设备。

### A0014 路由器（Routers）

一种计算机，是在 OSI 第 3 层连接两个网络的网关，并在该互网之间中继和引导数据包。最常见的路由器形式作用于 IP 数据包。

### A0015 交换机（Switch）

交换机是一种网络设备，用于连接端点（例如工作站、服务器、HMI、PLC 等），使其能够通信并共享数据和资源。交换机可在 OSI 模型的第 2 层或第 3 层运行，并基于指定地址（第 2 层为媒体访问控制 MAC 地址，第 3 层为互联网协议 IP 地址）智能地跨网络转发数据包。交换机通常用于定义网段，并连接 Purdue 模型特定层级内的设备。

### A0016 防火墙（Firewall）

一种根据本地安全策略限制网络之间访问的网关。在 ICS 网络中，防火墙可存在于网络架构的多个位置，并服务于多种目的。第一个、也是通常最重要的，是将 ICS 网络与业务网络分段的防火墙。该防火墙充当主要网络边界点，控制 ICS 与业务网络之间网络流量的入站/出站。该防火墙也可以是连接到多个网段的单一设备，其中防火墙为不同网段定义独立区域，并可控制对区域以及区域之间的访问。这可以限制攻击者穿越网络的能力。

### A0017 分布式控制系统（DCS）控制器（Distributed Control System (DCS) Controller）

分布式控制系统（DCS）控制器是一种用于管理自动化过程的微处理器单元。DCS 控制器常见于需要大规模连续自动化过程的工厂（化工、制造、石油和天然气等）。DCS 控制器通常作为更大的网络化系统的一部分与其他 DCS 控制器一起运行，其中每个 DCS 控制器管理连续过程的一个独立部分。除了这些其他控制器之外，DCS 控制器还与多个其他系统组件一起运行，包括系统软件、操作员站和其他嵌入式现场控制器。DCS 控制器的分布式特性提供了可扩展性、冗余和改进的过程可靠性。DCS 控制器使用传统过程自动化编程语言（IEC-61131）进行编程。

### A0018 可编程自动化控制器（PAC）（Programmable Automation Controller (PAC)）

可编程自动化控制器（PAC）是一种嵌入式可编程控制设备。PAC 旨在支持跨集成软件应用、对等控制器（例如 PLC）、人机界面及其他系统的自动化应用。PAC 通常包含用于过程控制、运动控制、驱动控制和视觉应用的高级功能。PAC 使用传统过程自动化编程语言（IEC-61131）编程，有时也使用 C 和 C++ 等语言以支持更高级的控制。

---

## 六、术语对照表

| 英文术语 | 中文译名 |
|---|---|
| /etc/passwd and /etc/shadow | /etc/passwd 与 /etc/shadow |
| AI Result Poisoning | AI 结果投毒（AI Result Poisoning） |
| AI-Enabled Exfiltration | AI 赋能的窃取（AI-Enabled Exfiltration） |
| API Calls | API 调用 |
| ARP Cache Poisoning | ARP 缓存投毒 |
| AS-REP Roasting | AS-REP 烘焙（AS-REP Roasting） |
| Abuse Accessibility Features | 滥用辅助功能 |
| Abuse Elevation Control Mechanism | 滥用提权控制机制 |
| Access Management | 访问管理 |
| Access Notifications | 访问通知 |
| Access Token Manipulation | 访问令牌操纵 |
| Accessibility Features | 辅助功能 |
| Account Access Removal | 账户访问移除 |
| Account Discovery | 账户发现 |
| Account Manipulation | 账户操纵 |
| Account Use Policies | 账户使用策略 |
| Accounts | 账户 |
| Acquire Access | 获取访问权限 |
| Acquire Infrastructure | 获取基础设施 |
| Activate Firmware Update Mode | 激活固件更新模式 |
| Active DNS | 主动 DNS |
| Active Directory | Active Directory（活动目录） |
| Active Directory Configuration | Active Directory 配置 |
| Active Directory Credential Request | Active Directory 凭据请求 |
| Active Directory Object Access | Active Directory 对象访问 |
| Active Directory Object Creation | Active Directory 对象创建 |
| Active Directory Object Deletion | Active Directory 对象删除 |
| Active Directory Object Modification | Active Directory 对象修改 |
| Active Scanning | 主动扫描 |
| Active Setup | Active Setup（活动安装） |
| Add-ins | 加载项 |
| Additional Cloud Credentials | 附加云凭据 |
| Additional Cloud Roles | 附加云角色 |
| Additional Container Cluster Roles | 附加容器集群角色 |
| Additional Email Delegate Permissions | 附加邮件代理权限 |
| Additional Local or Domain Groups | 附加本地或域组 |
| Adversary-in-the-Middle | 中间人攻击（Adversary-in-the-Middle） |
| Alarm Suppression | 告警抑制 |
| Anti-Automation Evasion | 反自动化规避 |
| Antivirus/Antimalware | 防病毒/反恶意软件 |
| AppCert DLLs | AppCert DLL |
| AppDomainManager | AppDomainManager |
| AppInit DLLs | AppInit DLL |
| AppleScript | AppleScript |
| Application Access Token | 应用程序访问令牌 |
| Application Assets | 应用程序资产 |
| Application Developer Guidance | 应用程序开发者指南 |
| Application Exhaustion Flood | 应用耗尽型洪泛 |
| Application Isolation and Sandboxing | 应用程序隔离与沙箱 |
| Application Layer Protocol | 应用层协议 |
| Application Log | 应用程序日志 |
| Application Log Content | 应用程序日志内容 |
| Application Permission | 应用程序权限 |
| Application Server | 应用服务器 |
| Application Shimming | 应用程序垫片（Application Shimming） |
| Application State | 应用程序状态 |
| Application Versioning | 应用程序版本控制 |
| Application Vetting | 应用程序审查 |
| Application Window Discovery | 应用窗口发现 |
| Application or System Exploitation | 应用程序或系统利用 |
| Archive Collected Data | 归档收集的数据 |
| Archive via Custom Method | 通过自定义方法归档 |
| Archive via Library | 通过库归档 |
| Archive via Utility | 通过实用工具归档 |
| Artificial Intelligence | 人工智能（Artificial Intelligence） |
| Asset | 资产 |
| Asset Inventory | 资产清单 |
| Asymmetric Cryptography | 非对称密码学 |
| Asynchronous Procedure Call | 异步过程调用（APC） |
| At | At（at 命令） |
| Attestation | 证明（Attestation） |
| Audio Capture | 音频捕获 |
| Audio-Visual Content | 音视频内容 |
| Audit | 审计 |
| Authentication Package | 认证包 |
| Authorization Enforcement | 授权强制 |
| AutoHotKey & AutoIT | AutoHotKey 与 AutoIT |
| Automate CAPTCHA Completion | 自动化完成 CAPTCHA |
| Automated Collection | 自动化收集 |
| Automated Exfiltration | 自动化外传 |
| Autorun Image | 自动运行映像 |
| Avoid CAPTCHA | 规避 CAPTCHA |
| BITS Jobs | BITS 作业（BITS Jobs） |
| Backup Software Discovery | 备份软件发现 |
| Bandwidth Hijacking | 带宽劫持 |
| Behavior Prevention on Endpoint | 端点行为防护 |
| Bidirectional Communication | 双向通信 |
| Binary Padding | 二进制填充 |
| Bind Mounts | 绑定挂载 |
| Block Communications | 阻断通信 |
| Block Operational Technology Message | 阻断运营技术消息 |
| Boot Integrity | 启动完整性 |
| Boot or Logon Autostart Execution | 引导或登录时自动启动执行 |
| Boot or Logon Initialization Scripts | 引导或登录初始化脚本 |
| Bootkit | Bootkit（引导区恶意软件） |
| Botnet | 僵尸网络 |
| Break Process Trees | 中断进程树 |
| Broadcast Discovery | 广播发现 |
| Broadcast Receivers | 广播接收器 |
| Browser Extensions | 浏览器扩展 |
| Browser Fingerprint | 浏览器指纹 |
| Browser Information Discovery | 浏览器信息发现 |
| Browser Session Hijacking | 浏览器会话劫持 |
| Brute Force | 暴力破解 |
| Brute Force I/O | 暴力破解 I/O |
| Build Image on Host | 在主机上构建映像 |
| Business Relationships | 业务关系 |
| Bypass User Account Control | 绕过用户账户控制（UAC） |
| CDNs | CDN（内容分发网络） |
| CMSTP | CMSTP |
| COR_PROFILER | COR_PROFILER |
| Cached Domain Credentials | 缓存的域凭据 |
| Calendar Entries | 日历条目 |
| Call Control | 调用控制 |
| Call Log | 通话记录 |
| Ccache Files | Ccache 文件 |
| Certificate | 证书 |
| Certificate Registration | 证书注册 |
| Change Credential | 更改凭据 |
| Change Default File Association | 更改默认文件关联 |
| Change Operating Mode | 更改运行模式 |
| Chat Messages | 聊天消息 |
| Clear Command History | 清除命令历史 |
| Clear Linux or Mac System Logs | 清除 Linux 或 Mac 系统日志 |
| Clear Mailbox Data | 清除邮箱数据 |
| Clear Network Connection History and Configurations | 清除网络连接历史与配置 |
| Clear Persistence | 清除持久化 |
| Clear Windows Event Logs | 清除 Windows 事件日志 |
| ClickOnce | ClickOnce |
| Client Configurations | 客户端配置 |
| Clipboard Data | 剪贴板数据 |
| Cloud API | 云 API |
| Cloud Account | 云账户 |
| Cloud Accounts | 云账户 |
| Cloud Administration Command | 云管理命令 |
| Cloud Application Integration | 云应用集成 |
| Cloud Firewall | 云防火墙 |
| Cloud Groups | 云组 |
| Cloud Infrastructure Discovery | 云基础设施发现 |
| Cloud Instance Metadata API | 云实例元数据 API |
| Cloud Secrets Management Stores | 云密钥管理存储 |
| Cloud Service | 云服务 |
| Cloud Service Dashboard | 云服务仪表板 |
| Cloud Service Disable | 禁用云服务 |
| Cloud Service Discovery | 云服务发现 |
| Cloud Service Enumeration | 云服务枚举 |
| Cloud Service Hijacking | 云服务劫持 |
| Cloud Service Metadata | 云服务元数据 |
| Cloud Service Modification | 云服务修改 |
| Cloud Services | 云服务 |
| Cloud Storage | 云存储 |
| Cloud Storage Access | 云存储访问 |
| Cloud Storage Creation | 云存储创建 |
| Cloud Storage Deletion | 云存储删除 |
| Cloud Storage Enumeration | 云存储枚举 |
| Cloud Storage Metadata | 云存储元数据 |
| Cloud Storage Modification | 云存储修改 |
| Cloud Storage Object Discovery | 云存储对象发现 |
| Cluster | 集群 |
| Code Repositories | 代码仓库 |
| Code Signing | 代码签名 |
| Code Signing Certificates | 代码签名证书 |
| Code Signing Policy Modification | 代码签名策略修改 |
| Collection | 收集 |
| Command | 命令 |
| Command Execution | 命令执行 |
| Command Message | 命令消息 |
| Command Obfuscation | 命令混淆 |
| Command and Control | 命令与控制 |
| Command and Scripting Interpreter | 命令与脚本解释器 |
| Commonly Used Port | 常用端口 |
| Communication Authenticity | 通信真实性 |
| Communication Through Removable Media | 通过可移动介质通信 |
| Compile After Delivery | 投递后编译 |
| Compiled HTML File | 编译的 HTML 文件（CHM） |
| Component Firmware | 组件固件 |
| Component Object Model | 组件对象模型（COM） |
| Component Object Model Hijacking | 组件对象模型劫持 |
| Compression | 压缩 |
| Compromise Accounts | 攻陷账户 |
| Compromise Application Executable | 攻陷应用程序可执行文件 |
| Compromise Client Software Binary | 攻陷客户端软件二进制文件 |
| Compromise Hardware Supply Chain | 攻陷硬件供应链 |
| Compromise Host Software Binary | 攻陷主机软件二进制文件 |
| Compromise Infrastructure | 攻陷基础设施 |
| Compromise Software Dependencies and Development Tools | 攻陷软件依赖与开发工具 |
| Compromise Software Supply Chain | 攻陷软件供应链 |
| Compute Hijacking | 计算资源劫持 |
| Conceal Multimedia Files | 隐藏多媒体文件 |
| Conditional Access Policies | 条件访问策略 |
| Confluence | Confluence |
| Connection Proxy | 连接代理 |
| Contact List | 联系人列表 |
| Container | 容器 |
| Container API | 容器 API |
| Container Administration Command | 容器管理命令 |
| Container CLI/API | 容器 CLI/API |
| Container Creation | 容器创建 |
| Container Enumeration | 容器枚举 |
| Container Orchestration Job | 容器编排作业 |
| Container Service | 容器服务 |
| Container Start | 容器启动 |
| Container and Resource Discovery | 容器与资源发现 |
| Content Injection | 内容注入 |
| Control Panel | 控制面板 |
| Control Server | 控制服务器 |
| Create Account | 创建账户 |
| Create Cloud Instance | 创建云实例 |
| Create Process with Token | 使用令牌创建进程 |
| Create Snapshot | 创建快照 |
| Create or Modify System Process | 创建或修改系统进程 |
| Credential API Hooking | 凭据 API 挂钩 |
| Credential Access | 凭据访问 |
| Credential Access Protection | 凭据访问防护 |
| Credential Stuffing | 凭据填充（Credential Stuffing） |
| Credentials | 凭据 |
| Credentials In Files | 文件中的凭据 |
| Credentials from Password Store | 来自密码存储的凭据 |
| Credentials from Password Stores | 来自密码存储的凭据 |
| Credentials from Web Browsers | 来自 Web 浏览器的凭据 |
| Credentials in Registry | 注册表中的凭据 |
| Cron | Cron |
| Customer Relationship Management Software | 客户关系管理软件 |
| DCSync | DCSync |
| DHCP Spoofing | DHCP 欺骗 |
| DLL | DLL（动态链接库） |
| DNS | DNS |
| DNS Calculation | DNS 计算 |
| DNS Server | DNS 服务器 |
| DNS/Passive DNS | DNS/被动 DNS |
| Damage to Property | 财产损坏 |
| Data Backup | 数据备份 |
| Data Destruction | 数据销毁 |
| Data Encoding | 数据编码 |
| Data Encrypted for Impact | 为产生影响而加密数据 |
| Data Gateway | 数据网关 |
| Data Historian | 数据历史库（Data Historian） |
| Data Loss Prevention | 数据防泄漏（DLP） |
| Data Manipulation | 数据操纵 |
| Data Obfuscation | 数据混淆 |
| Data Staged | 暂存数据 |
| Data Transfer Size Limits | 数据传输大小限制 |
| Data from Cloud Storage | 来自云存储的数据 |
| Data from Configuration Repository | 来自配置存储库的数据 |
| Data from Information Repositories | 来自信息存储库的数据 |
| Data from Local System | 来自本地系统的数据 |
| Data from Network Shared Drive | 来自网络共享驱动器的数据 |
| Data from Removable Media | 来自可移动介质的数据 |
| Databases | 数据库 |
| Dead Drop Resolver | 死信箱解析器（Dead Drop Resolver） |
| Debugger Evasion | 调试器规避 |
| Defacement | 篡改网页 |
| Default Accounts | 默认账户 |
| Default Credentials | 默认凭据 |
| Defense Evasion | 防御规避 |
| Defense Impairment | 防御损害 |
| Delay Execution | 延迟执行 |
| Delete Cloud Instance | 删除云实例 |
| Deliver Malicious Application via Other Means | 通过其他方式投递恶意应用 |
| Denial of Control | 控制拒绝 |
| Denial of Service | 拒绝服务 |
| Denial of View | 视图拒绝 |
| Deobfuscate/Decode Files or Information | 去混淆/解码文件或信息 |
| Deploy Compromised Device Detection Method | 部署受损设备检测方法 |
| Deploy Container | 部署容器 |
| Detect Operating Mode | 检测运行模式 |
| Determine Physical Locations | 确定物理位置 |
| Develop Capabilities | 开发能力 |
| Device Administrator Permissions | 设备管理员权限 |
| Device Alarm | 设备告警 |
| Device Driver Discovery | 设备驱动程序发现 |
| Device Lockout | 设备锁定 |
| Device Registration | 设备注册 |
| Device Restart/Shutdown | 设备重启/关闭 |
| Digital Certificates | 数字证书 |
| Direct Cloud VM Connections | 直接云虚拟机连接 |
| Direct Network Flood | 直接网络洪泛 |
| Direct Prompt Injection | 直接提示注入 |
| Direct Volume Access | 直接卷访问 |
| Disable Crypto Hardware | 禁用加密硬件 |
| Disable or Modify Cloud Log | 禁用或修改云日志 |
| Disable or Modify Linux Audit System Log | 禁用或修改 Linux 审计系统日志 |
| Disable or Modify System Firewall | 禁用或修改系统防火墙 |
| Disable or Modify Tools | 禁用或修改工具 |
| Disable or Modify Windows Event Log | 禁用或修改 Windows 事件日志 |
| Disable or Remove Feature or Program | 禁用或移除功能或程序 |
| Discovery | 发现 |
| Disguise Root/Jailbreak Indicators | 伪装越狱/破解迹象 |
| Disk Content Wipe | 磁盘内容擦除 |
| Disk Structure Wipe | 磁盘结构擦除 |
| Disk Wipe | 磁盘擦除 |
| Distributed Component Object Model | 分布式组件对象模型（DCOM） |
| Distributed Control System (DCS) Controller | 分布式控制系统（DCS）控制器 |
| Do Not Mitigate | 不予缓解 |
| Domain Account | 域账户 |
| Domain Accounts | 域账户 |
| Domain Controller Authentication | 域控制器认证 |
| Domain Fronting | 域前置（Domain Fronting） |
| Domain Generation Algorithms | 域名生成算法（DGA） |
| Domain Groups | 域组 |
| Domain Name | 域名 |
| Domain Properties | 域属性 |
| Domain Registration | 域名注册 |
| Domain Trust Discovery | 域信任发现 |
| Domain or Tenant Policy Modification | 域或租户策略修改 |
| Domains | 域名 |
| Double File Extension | 双重文件扩展名 |
| Downgrade Attack | 降级攻击 |
| Downgrade System Image | 降级系统映像 |
| Download All | 全部下载 |
| Download New Code at Runtime | 运行时下载新代码 |
| Drive | 驱动器 |
| Drive Access | 驱动器访问 |
| Drive Creation | 驱动器创建 |
| Drive Modification | 驱动器修改 |
| Drive-By Compromise | 网页挂马攻陷 |
| Drive-by Compromise | 网页挂马攻陷 |
| Drive-by Target | 网页挂马目标 |
| Driver | 驱动程序 |
| Driver Load | 驱动程序加载 |
| Driver Metadata | 驱动程序元数据 |
| Dylib Hijacking | Dylib 劫持 |
| Dynamic API Resolution | 动态 API 解析 |
| Dynamic Data Exchange | 动态数据交换（DDE） |
| Dynamic Linker Hijacking | 动态链接器劫持 |
| Dynamic Resolution | 动态解析 |
| Dynamic-link Library Injection | 动态链接库注入 |
| ESXi Administration Command | ESXi 管理命令 |
| Electron Applications | Electron 应用 |
| Elevated Execution with Prompt | 带提示的提升执行 |
| Email Account | 邮件账户 |
| Email Accounts | 邮件账户 |
| Email Addresses | 电子邮件地址 |
| Email Bombing | 邮件轰炸 |
| Email Collection | 邮件收集 |
| Email Forwarding Rule | 邮件转发规则 |
| Email Hiding Rules | 邮件隐藏规则 |
| Email Spoofing | 邮件欺骗 |
| Embedded Payloads | 嵌入式载荷 |
| Emond | Emond |
| Employee Names | 员工姓名 |
| Encrypt Network Traffic | 加密网络流量 |
| Encrypt Sensitive Information | 加密敏感信息 |
| Encrypted Channel | 加密通道 |
| Encrypted/Encoded File | 加密/编码文件 |
| Endpoint Denial of Service | 端点拒绝服务 |
| Enterprise Policy | 企业策略 |
| Environment Variable Permissions | 环境变量权限 |
| Environmental Keying | 环境密钥（Environmental Keying） |
| Escape to Host | 逃逸到主机 |
| Establish Accounts | 建立账户 |
| Ethernet | 以太网 |
| Evasion | 规避 |
| Event Triggered Execution | 事件触发执行 |
| Evil Twin | 邪恶双胞胎（Evil Twin） |
| Exclusive Control | 独占控制 |
| Executable Installer File Permissions Weakness | 可执行安装程序文件权限弱点 |
| Execution | 执行 |
| Execution Guardrails | 执行护栏（Execution Guardrails） |
| Execution Prevention | 执行防护 |
| Execution through API | 通过 API 执行 |
| Exfiltration | 外传 |
| Exfiltration Over Alternative Protocol | 通过替代协议外传 |
| Exfiltration Over Asymmetric Encrypted Non-C2 Protocol | 通过非对称加密的非 C2 协议外传 |
| Exfiltration Over Bluetooth | 通过蓝牙外传 |
| Exfiltration Over C2 Channel | 通过 C2 通道外传 |
| Exfiltration Over Other Network Medium | 通过其他网络介质外传 |
| Exfiltration Over Physical Medium | 通过物理介质外传 |
| Exfiltration Over Symmetric Encrypted Non-C2 Protocol | 通过对称加密的非 C2 协议外传 |
| Exfiltration Over Unencrypted Non-C2 Protocol | 通过未加密的非 C2 协议外传 |
| Exfiltration Over Web Service | 通过 Web 服务外传 |
| Exfiltration Over Webhook | 通过 Webhook 外传 |
| Exfiltration over USB | 通过 USB 外传 |
| Exfiltration to Cloud Storage | 外传到云存储 |
| Exfiltration to Code Repository | 外传到代码仓库 |
| Exfiltration to Text Storage Sites | 外传到文本存储站点 |
| Exploit Protection | 漏洞利用防护 |
| Exploit Public-Facing Application | 利用面向公众的应用程序 |
| Exploitation for Client Execution | 利用漏洞实现客户端执行 |
| Exploitation for Credential Access | 利用漏洞获取凭据 |
| Exploitation for Defense Impairment | 利用漏洞损害防御 |
| Exploitation for Evasion | 利用漏洞规避 |
| Exploitation for Initial Access | 利用漏洞实现初始访问 |
| Exploitation for Privilege Escalation | 利用漏洞实现权限提升 |
| Exploitation for Stealth | 利用漏洞实现隐蔽 |
| Exploitation of Remote Services | 利用远程服务 |
| Exploits | 漏洞利用 |
| Extended Attributes | 扩展属性 |
| External Defacement | 外部篡改 |
| External Proxy | 外部代理 |
| External Remote Services | 外部远程服务 |
| Extra Window Memory Injection | 额外窗口内存注入 |
| Fallback Channels | 回退通道 |
| Fast Flux DNS | 快速通量 DNS（Fast Flux DNS） |
| Field I/O | 现场 I/O |
| File | 文件 |
| File Access | 文件访问 |
| File Creation | 文件创建 |
| File Deletion | 文件删除 |
| File Metadata | 文件元数据 |
| File Modification | 文件修改 |
| File Transfer Protocols | 文件传输协议 |
| File and Directory Discovery | 文件和目录发现 |
| File and Directory Permissions Modification | 文件和目录权限修改 |
| File/Path Exclusions | 文件/路径排除 |
| Fileless Storage | 无文件存储 |
| Filter Network Traffic | 过滤网络流量 |
| Financial Theft | 金融盗窃 |
| Firewall | 防火墙 |
| Firewall Disable | 防火墙禁用 |
| Firewall Enumeration | 防火墙枚举 |
| Firewall Metadata | 防火墙元数据 |
| Firewall Rule Modification | 防火墙规则修改 |
| Firmware | 固件 |
| Firmware Corruption | 固件损坏 |
| Firmware Modification | 固件修改 |
| Forced Authentication | 强制认证 |
| Foreground Persistence | 前台持久化 |
| Forge Web Credentials | 伪造 Web 凭据 |
| GUI Input Capture | GUI 输入捕获 |
| Gatekeeper Bypass | 绕过 Gatekeeper |
| Gather Victim Host Information | 收集受害者主机信息 |
| Gather Victim Identity Information | 收集受害者身份信息 |
| Gather Victim Network Information | 收集受害者网络信息 |
| Gather Victim Org Information | 收集受害者组织信息 |
| Generate Content | 生成内容 |
| Generate Traffic from Victim | 从受害者生成流量 |
| Geofencing | 地理围栏 |
| Golden Ticket | 黄金票据（Golden Ticket） |
| Graphical User Interface | 图形用户界面 |
| Group | 组 |
| Group Enumeration | 组枚举 |
| Group Metadata | 组元数据 |
| Group Modification | 组修改 |
| Group Policy Discovery | 组策略发现 |
| Group Policy Modification | 组策略修改 |
| Group Policy Preferences | 组策略首选项 |
| HTML Smuggling | HTML 走私（HTML Smuggling） |
| Hardcoded Credentials | 硬编码凭据 |
| Hardware | 硬件 |
| Hardware Additions | 硬件添加 |
| Hidden File System | 隐藏文件系统 |
| Hidden Files and Directories | 隐藏文件和目录 |
| Hidden Users | 隐藏用户 |
| Hidden Window | 隐藏窗口 |
| Hide Artifacts | 隐藏痕迹 |
| Hide Infrastructure | 隐藏基础设施 |
| Hijack Execution Flow | 劫持执行流程 |
| Hooking | 挂钩（Hooking） |
| Host Status | 主机状态 |
| Human User Authentication | 人工用户认证 |
| Human-Machine Interface (HMI) | 人机界面（HMI） |
| Hybrid Identity | 混合身份 |
| Hypervisor CLI | Hypervisor CLI（虚拟机监控器命令行） |
| I/O Image | I/O 映像 |
| IDE Extensions | IDE 扩展 |
| IDE Tunneling | IDE 隧道 |
| IIS Components | IIS 组件 |
| IP Addresses | IP 地址 |
| Identify Business Tempo | 识别业务节奏 |
| Identify Roles | 识别角色 |
| Ignore Process Interrupts | 忽略进程中断 |
| Image | 映像 |
| Image Creation | 映像创建 |
| Image Deletion | 映像删除 |
| Image File Execution Options Injection | 映像文件执行选项注入 |
| Image Metadata | 映像元数据 |
| Image Modification | 映像修改 |
| Impact | 影响 |
| Impair Autonomous Defenses | 损害自主防御 |
| Impair Defenses | 损害防御 |
| Impair Process Control | 损害过程控制 |
| Impersonate SS7 Nodes | 冒充 SS7 节点 |
| Impersonation | 冒充 |
| Implant Internal Image | 植入内部映像 |
| Indicator Removal | 痕迹清除 |
| Indicator Removal from Tools | 从工具中清除痕迹 |
| Indicator Removal on Host | 在主机上清除痕迹 |
| Indirect Command Execution | 间接命令执行 |
| Indirect Prompt Injection | 间接提示注入 |
| Ingress Tool Transfer | 入侵工具传输 |
| Inhibit Response Function | 抑制响应功能 |
| Inhibit System Recovery | 抑制系统恢复 |
| Initial Access | 初始访问 |
| Input Capture | 输入捕获 |
| Input Injection | 输入注入 |
| Insecure Credentials | 不安全凭据 |
| Install Digital Certificate | 安装数字证书 |
| Install Root Certificate | 安装根证书 |
| InstallUtil | InstallUtil |
| Installer Packages | 安装程序包 |
| Instance | 实例 |
| Instance Creation | 实例创建 |
| Instance Deletion | 实例删除 |
| Instance Enumeration | 实例枚举 |
| Instance Metadata | 实例元数据 |
| Instance Modification | 实例修改 |
| Instance Start | 实例启动 |
| Instance Stop | 实例停止 |
| Intelligent Electronic Device (IED) | 智能电子设备（IED） |
| Inter-Process Communication | 进程间通信 |
| Interconnection Filtering | 互连过滤 |
| Internal Defacement | 内部篡改 |
| Internal Proxy | 内部代理 |
| Internal Spearphishing | 内部鱼叉式钓鱼 |
| Internet Accessible Device | 可访问互联网的设备 |
| Internet Connection Discovery | 互联网连接发现 |
| Internet Scan | 互联网扫描 |
| Invalid Code Signature | 无效代码签名 |
| Invisible Unicode | 不可见 Unicode 字符 |
| JamPlus | JamPlus |
| JavaScript | JavaScript |
| Jump Host | 跳板主机 |
| Junk Code Insertion | 垃圾代码插入 |
| Junk Data | 垃圾数据 |
| Kerberoasting | Kerberoasting（Kerberos 票据爆破） |
| Kernel | 内核 |
| Kernel Module Load | 内核模块加载 |
| Kernel Modules and Extensions | 内核模块与扩展 |
| KernelCallbackTable | KernelCallbackTable |
| Keychain | 钥匙串（Keychain） |
| Keylogging | 键盘记录 |
| LC_LOAD_DYLIB Addition | LC_LOAD_DYLIB 添加 |
| LNK Icon Smuggling | LNK 图标走私 |
| LSA Secrets | LSA 机密 |
| LSASS Driver | LSASS 驱动程序 |
| LSASS Memory | LSASS 内存 |
| Lateral Movement | 横向移动 |
| Lateral Tool Transfer | 横向工具传输 |
| Launch Agent | 启动代理（Launch Agent） |
| Launch Daemon | 启动守护进程（Launch Daemon） |
| Launchctl | Launchctl |
| Lifecycle-Triggered Deletion | 生命周期触发的删除 |
| Limit Access to Resource Over Network | 限制通过网络访问资源 |
| Limit Hardware Installation | 限制硬件安装 |
| Limit Software Installation | 限制软件安装 |
| Limit Software/Package Installation | 限制软件/软件包安装 |
| Link Target | 链接目标 |
| Linked Devices | 关联设备 |
| Linux and Mac Permissions | Linux 与 Mac 权限 |
| ListPlanting | ListPlanting（列表植入） |
| Local Account | 本地账户 |
| Local Accounts | 本地账户 |
| Local Data Staging | 本地数据暂存 |
| Local Email Collection | 本地邮件收集 |
| Local Groups | 本地组 |
| Local Storage Discovery | 本地存储发现 |
| Location Tracking | 位置追踪 |
| Lock Bootloader | 锁定引导加载程序 |
| Lockscreen Bypass | 锁屏绕过 |
| Log Enumeration | 日志枚举 |
| Login Hook | 登录钩子 |
| Login Items | 登录项 |
| Logon Script (Windows) | 登录脚本（Windows） |
| Logon Session | 登录会话 |
| Logon Session Creation | 登录会话创建 |
| Logon Session Metadata | 登录会话元数据 |
| Loss of Availability | 可用性丧失 |
| Loss of Control | 控制丧失 |
| Loss of Productivity and Revenue | 生产力与收入损失 |
| Loss of Protection | 防护丧失 |
| Loss of Safety | 安全丧失 |
| Loss of View | 视图丧失 |
| Lua | Lua |
| MMC | MMC（微软管理控制台） |
| MSBuild | MSBuild |
| Mail Protocols | 邮件协议 |
| Make and Impersonate Token | 制造并冒充令牌 |
| Malicious Copy and Paste | 恶意复制粘贴 |
| Malicious File | 恶意文件 |
| Malicious Image | 恶意映像 |
| Malicious Library | 恶意库 |
| Malicious Link | 恶意链接 |
| Malvertising | 恶意广告 |
| Malware | 恶意软件 |
| Malware Content | 恶意软件内容 |
| Malware Metadata | 恶意软件元数据 |
| Malware Repository | 恶意软件仓库 |
| Manipulate I/O Image | 操纵 I/O 映像 |
| Manipulation of Control | 操纵控制 |
| Manipulation of View | 操纵视图 |
| Mark-of-the-Web Bypass | 绕过 Web 标记（Mark-of-the-Web） |
| Masquerade Account Name | 伪装账户名 |
| Masquerade File Type | 伪装文件类型 |
| Masquerade Task or Service | 伪装任务或服务 |
| Masquerading | 伪装 |
| Match Legitimate Name or Location | 匹配合法名称或位置 |
| Match Legitimate Resource Name or Location | 匹配合法资源名称或位置 |
| Mavinject | Mavinject |
| Mechanical Protection Layers | 机械防护层 |
| Messaging Applications | 消息应用程序 |
| Minimize Wireless Signal Propagation | 最小化无线信号传播 |
| Mitigation Limited or Not Effective | 缓解有限或无效 |
| Modify Alarm Settings | 修改告警设置 |
| Modify Authentication Process | 修改认证过程 |
| Modify Cloud Compute Configurations | 修改云计算配置 |
| Modify Cloud Compute Infrastructure | 修改云计算基础设施 |
| Modify Cloud Resource Hierarchy | 修改云资源层级 |
| Modify Controller Tasking | 修改控制器任务 |
| Modify Firmware | 修改固件 |
| Modify Parameter | 修改参数 |
| Modify Program | 修改程序 |
| Modify Registry | 修改注册表 |
| Modify System Image | 修改系统映像 |
| Modify or Spoof Tool UI | 修改或伪造工具界面 |
| Module | 模块 |
| Module Firmware | 模块固件 |
| Module Load | 模块加载 |
| Monitor Process State | 监控进程状态 |
| Mshta | Mshta |
| Msiexec | Msiexec |
| Multi-Factor Authentication | 多因素认证（MFA） |
| Multi-Factor Authentication Interception | 多因素认证拦截 |
| Multi-Factor Authentication Request Generation | 多因素认证请求生成 |
| Multi-Stage Channels | 多阶段通道 |
| Multi-factor Authentication | 多因素认证（MFA） |
| Multi-hop Proxy | 多跳代理 |
| Multicast Discovery | 组播发现 |
| Mutual Exclusion | 互斥 |
| NTDS | NTDS |
| NTFS File Attributes | NTFS 文件属性 |
| Name Resolution Poisoning and SMB Relay | 名称解析投毒与 SMB 中继 |
| Named Pipe | 命名管道 |
| Named Pipe Metadata | 命名管道元数据 |
| Native API | 原生 API |
| Netsh Helper DLL | Netsh 辅助 DLL |
| Network Address Translation Traversal | 网络地址转换穿越 |
| Network Allowlists | 网络允许列表 |
| Network Boundary Bridging | 网络边界桥接 |
| Network Communication | 网络通信 |
| Network Connection Creation | 网络连接创建 |
| Network Connection Enumeration | 网络连接枚举 |
| Network Denial of Service | 网络拒绝服务 |
| Network Device Authentication | 网络设备认证 |
| Network Device CLI | 网络设备 CLI |
| Network Device Configuration Dump | 网络设备配置转储 |
| Network Device Firewall | 网络设备防火墙 |
| Network Devices | 网络设备 |
| Network Intrusion Prevention | 网络入侵防护 |
| Network Logon Script | 网络登录脚本 |
| Network Provider DLL | 网络提供程序 DLL |
| Network Security Appliances | 网络安全设备 |
| Network Segmentation | 网络分段 |
| Network Service Discovery | 网络服务发现 |
| Network Service Scanning | 网络服务扫描 |
| Network Share | 网络共享 |
| Network Share Access | 网络共享访问 |
| Network Share Connection Removal | 网络共享连接移除 |
| Network Share Discovery | 网络共享发现 |
| Network Sniffing | 网络嗅探 |
| Network Topology | 网络拓扑 |
| Network Traffic | 网络流量 |
| Network Traffic Content | 网络流量内容 |
| Network Traffic Flow | 网络流量流向 |
| Network Trust Dependencies | 网络信任依赖 |
| Non-Application Layer Protocol | 非应用层协议 |
| Non-Standard Encoding | 非标准编码 |
| Non-Standard Port | 非标准端口 |
| OS API Execution | OS API 执行 |
| OS Credential Dumping | 操作系统凭据转储 |
| OS Exhaustion Flood | 操作系统耗尽型洪泛 |
| Obfuscated Files or Information | 混淆文件或信息 |
| Obtain Capabilities | 获取能力 |
| Odbcconf | Odbcconf |
| Office Application Startup | Office 应用程序启动 |
| Office Template Macros | Office 模板宏 |
| Office Test | Office Test |
| One-Way Communication | 单向通信 |
| Online Edit | 在线编辑 |
| Operating System Configuration | 操作系统配置 |
| Operational Databases | 运营数据库 |
| Operational Information Confidentiality | 运营信息保密性 |
| Out of Band Data | 带外数据 |
| Out-of-Band Communications Channel | 带外通信通道 |
| Outlook Forms | Outlook 窗体 |
| Outlook Home Page | Outlook 主页 |
| Outlook Rules | Outlook 规则 |
| Overwrite Process Arguments | 覆盖进程参数 |
| Parent PID Spoofing | 父进程 PID 欺骗 |
| Pass the Hash | 哈希传递（Pass the Hash） |
| Pass the Ticket | 票据传递（Pass the Ticket） |
| Passive DNS | 被动 DNS |
| Password Cracking | 密码破解 |
| Password Filter DLL | 密码过滤器 DLL |
| Password Guessing | 密码猜测 |
| Password Managers | 密码管理器 |
| Password Policies | 密码策略 |
| Password Policy Discovery | 密码策略发现 |
| Password Spraying | 密码喷洒（Password Spraying） |
| Patch System Image | 修补系统映像 |
| Path Interception by PATH Environment Variable | 通过 PATH 环境变量进行路径拦截 |
| Path Interception by Search Order Hijacking | 通过搜索顺序劫持进行路径拦截 |
| Path Interception by Unquoted Path | 通过未加引号路径进行路径拦截 |
| Peripheral Device Discovery | 外围设备发现 |
| Permission Groups Discovery | 权限组发现 |
| Permissions Request | 权限请求 |
| Persistence | 持久化 |
| Persona | 身份伪装（Persona） |
| Phishing | 钓鱼 |
| Phishing for Information | 钓鱼获取信息 |
| Plist File Modification | Plist 文件修改 |
| Pluggable Authentication Modules | 可插拔认证模块（PAM） |
| Pod | Pod |
| Pod Creation | Pod 创建 |
| Pod Enumeration | Pod 枚举 |
| Pod Modification | Pod 修改 |
| Point & Tag Identification | 点与标签识别 |
| Poisoned Pipeline Execution | 投毒的流水线执行 |
| Polymorphic Code | 多态代码 |
| Port Knocking | 端口敲门（Port Knocking） |
| Port Monitors | 端口监视器 |
| Port Scan | 端口扫描 |
| Portable Executable Injection | 可移植可执行文件注入 |
| Power Settings | 电源设置 |
| PowerShell | PowerShell |
| PowerShell Profile | PowerShell 配置文件 |
| Pre-OS Boot | 操作系统启动前（Pre-OS Boot） |
| Pre-compromise | 攻陷前 |
| Prevent Application Removal | 阻止应用程序移除 |
| Prevent Command History Logging | 阻止命令历史记录 |
| Print Processors | 打印处理器 |
| Private Keys | 私钥 |
| Privilege Escalation | 权限提升 |
| Privileged Account Management | 特权账户管理 |
| Privileged Process Integrity | 特权进程完整性 |
| Proc Filesystem | Proc 文件系统 |
| Proc Memory | Proc 内存 |
| Process | 进程 |
| Process Access | 进程访问 |
| Process Argument Spoofing | 进程参数欺骗 |
| Process Creation | 进程创建 |
| Process Discovery | 进程发现 |
| Process Doppelgänging | 进程替身（Process Doppelgänging） |
| Process History/Live Data | 进程历史/实时数据 |
| Process Hollowing | 进程镂空（Process Hollowing） |
| Process Injection | 进程注入 |
| Process Metadata | 进程元数据 |
| Process Modification | 进程修改 |
| Process Termination | 进程终止 |
| Process/Event Alarm | 进程/事件告警 |
| Program Append | 程序追加 |
| Program Download | 程序下载 |
| Program Upload | 程序上传 |
| Programmable Automation Controller (PAC) | 可编程自动化控制器（PAC） |
| Programmable Logic Controller (PLC) | 可编程逻辑控制器（PLC） |
| Project File Infection | 项目文件感染 |
| Protected Configuration | 受保护配置 |
| Protected User Data | 受保护用户数据 |
| Protocol Tunneling | 协议隧道 |
| Protocol or Service Impersonation | 协议或服务冒充 |
| Proxy | 代理 |
| Proxy Through Victim | 通过受害者代理 |
| Ptrace System Calls | Ptrace 系统调用 |
| PubPrn | PubPrn |
| Publish/Subscribe Protocols | 发布/订阅协议 |
| Purchase Technical Data | 购买技术数据 |
| Python | Python |
| Python Startup Hooks | Python 启动钩子 |
| Query Public AI Services | 查询公共 AI 服务 |
| Query Registry | 查询注册表 |
| RC Scripts | RC 脚本 |
| RDP Hijacking | RDP 劫持 |
| ROMMONkit | ROMMONkit |
| Re-opened Applications | 重新打开的应用程序 |
| Reconnaissance | 侦察 |
| Reduce Key Space | 缩减密钥空间 |
| Redundancy of Service | 服务冗余 |
| Reflection Amplification | 反射放大 |
| Reflective Code Loading | 反射式代码加载 |
| Registry Run Keys / Startup Folder | 注册表 Run 键/启动文件夹 |
| Regsvcs/Regasm | Regsvcs/Regasm |
| Regsvr32 | Regsvr32 |
| Relocate Malware | 重定位恶意软件 |
| Remote Access Hardware | 远程访问硬件 |
| Remote Access Software | 远程访问软件 |
| Remote Access Tools | 远程访问工具 |
| Remote Data Staging | 远程数据暂存 |
| Remote Data Storage | 远程数据存储 |
| Remote Desktop Protocol | 远程桌面协议（RDP） |
| Remote Desktop Software | 远程桌面软件 |
| Remote Device Management Services | 远程设备管理服务 |
| Remote Email Collection | 远程邮件收集 |
| Remote Service Session Hijacking | 远程服务会话劫持 |
| Remote Services | 远程服务 |
| Remote System Discovery | 远程系统发现 |
| Remote System Information Discovery | 远程系统信息发现 |
| Remote Terminal Unit (RTU) | 远程终端单元（RTU） |
| Rename Legitimate Utilities | 重命名合法实用工具 |
| Replication Through Removable Media | 通过可移动介质复制 |
| Reporting Message | 报告消息 |
| Resource Development | 资源开发 |
| Resource Forking | 资源分叉（Resource Forking） |
| Resource Hijacking | 资源劫持 |
| Response Content | 响应内容 |
| Response Metadata | 响应元数据 |
| Restrict File and Directory Permissions | 限制文件和目录权限 |
| Restrict Library Loading | 限制库加载 |
| Restrict Registry Permissions | 限制注册表权限 |
| Restrict Web-Based Content | 限制基于 Web 的内容 |
| Reversible Encryption | 可逆加密 |
| Revert Cloud Instance | 还原云实例 |
| Right-to-Left Override | 从右到左覆盖（Right-to-Left Override） |
| Rogue Domain Controller | 流氓域控制器 |
| Rogue Master | 流氓主站 |
| Rootkit | Rootkit |
| Routers | 路由器 |
| Run Virtual Instance | 运行虚拟实例 |
| Rundll32 | Rundll32 |
| Runtime Data Manipulation | 运行时数据操纵 |
| SAML Tokens | SAML 令牌 |
| SEO Poisoning | SEO 投毒 |
| SID-History Injection | SID 历史注入 |
| SIM Card Swap | SIM 卡交换 |
| SIP and Trust Provider Hijacking | SIP 与信任提供程序劫持 |
| SMB/Windows Admin Shares | SMB/Windows 管理共享 |
| SMS Control | SMS 控制 |
| SMS Messages | SMS 消息 |
| SMS Pumping | SMS 泵送（SMS Pumping） |
| SNMP (MIB Dump) | SNMP（MIB 转储） |
| SQL Stored Procedures | SQL 存储过程 |
| SSH | SSH |
| SSH Authorized Keys | SSH 授权密钥 |
| SSH Hijacking | SSH 劫持 |
| SSL Pinning | SSL 固定（SSL Pinning） |
| SSL/TLS Inspection | SSL/TLS 检查 |
| SVG Smuggling | SVG 走私 |
| Safe Mode Boot | 安全模式启动 |
| Safety Controller | 安全控制器 |
| Safety Instrumented Systems | 安全仪表系统 |
| Scan Databases | 扫描数据库 |
| Scanning IP Blocks | 扫描 IP 块 |
| Scheduled Job | 计划作业 |
| Scheduled Job Creation | 计划作业创建 |
| Scheduled Job Metadata | 计划作业元数据 |
| Scheduled Job Modification | 计划作业修改 |
| Scheduled Task | 计划任务 |
| Scheduled Task/Job | 计划任务/作业 |
| Scheduled Transfer | 计划传输 |
| Screen Capture | 屏幕捕获 |
| Screensaver | 屏幕保护程序 |
| Script | 脚本 |
| Script Execution | 脚本执行 |
| Search Closed Sources | 搜索封闭来源 |
| Search Engines | 搜索引擎 |
| Search Open Technical Databases | 搜索开放技术数据库 |
| Search Open Websites/Domains | 搜索开放网站/域名 |
| Search Threat Vendor Data | 搜索威胁供应商数据 |
| Search Victim-Owned Websites | 搜索受害者自有网站 |
| Security Account Manager | 安全账户管理器（SAM） |
| Security Software Discovery | 安全软件发现 |
| Security Support Provider | 安全支持提供程序（SSP） |
| Security Updates | 安全更新 |
| Securityd Memory | Securityd 内存 |
| Selective Exclusion | 选择性排除 |
| Sensor Health | 传感器健康状态 |
| Serial COM | 串行 COM |
| Server | 服务器 |
| Server Software Component | 服务器软件组件 |
| Serverless | 无服务器（Serverless） |
| Serverless Execution | 无服务器执行 |
| Service | 服务 |
| Service Creation | 服务创建 |
| Service Execution | 服务执行 |
| Service Exhaustion Flood | 服务耗尽型洪泛 |
| Service Metadata | 服务元数据 |
| Service Modification | 服务修改 |
| Service Stop | 服务停止 |
| Services File Permissions Weakness | 服务文件权限弱点 |
| Services Registry Permissions Weakness | 服务注册表权限弱点 |
| Setuid and Setgid | Setuid 与 Setgid |
| Shared Modules | 共享模块 |
| Sharepoint | SharePoint |
| Shell History | Shell 历史 |
| Shortcut Modification | 快捷方式修改 |
| Siemens Project File Format | 西门子项目文件格式 |
| Silver Ticket | 白银票据（Silver Ticket） |
| Snapshot | 快照 |
| Snapshot Creation | 快照创建 |
| Snapshot Deletion | 快照删除 |
| Snapshot Enumeration | 快照枚举 |
| Snapshot Metadata | 快照元数据 |
| Snapshot Modification | 快照修改 |
| Social Engineering | 社会工程 |
| Social Media | 社交媒体 |
| Social Media Accounts | 社交媒体账户 |
| Socket Filters | 套接字过滤器 |
| Software | 软件 |
| Software Configuration | 软件配置 |
| Software Deployment Tools | 软件部署工具 |
| Software Discovery | 软件发现 |
| Software Extensions | 软件扩展 |
| Software Packing | 软件加壳 |
| Software Process and Device Authentication | 软件过程与设备认证 |
| Space after Filename | 文件名后空格 |
| Spearphishing Attachment | 鱼叉式钓鱼附件 |
| Spearphishing Link | 鱼叉式钓鱼链接 |
| Spearphishing Service | 鱼叉式钓鱼服务 |
| Spearphishing Voice | 鱼叉式钓鱼语音 |
| Spearphishing via Service | 通过服务进行鱼叉式钓鱼 |
| Stage Capabilities | 暂存能力 |
| Standard Application Layer Protocol | 标准应用层协议 |
| Standard Encoding | 标准编码 |
| Startup Items | 启动项 |
| Static Network Configuration | 静态网络配置 |
| Steal Application Access Token | 窃取应用程序访问令牌 |
| Steal Application Specific Passwords | 窃取应用程序专用密码 |
| Steal Web Session Cookie | 窃取 Web 会话 Cookie |
| Steal or Forge Authentication Certificates | 窃取或伪造认证证书 |
| Steal or Forge Kerberos Tickets | 窃取或伪造 Kerberos 票据 |
| Stealth | 隐蔽 |
| Steganography | 隐写术 |
| Stored Application Data | 存储的应用程序数据 |
| Stored Data Manipulation | 存储数据操纵 |
| Stripped Payloads | 剥离的载荷 |
| Subvert Trust Controls | 颠覆信任控制 |
| Sudo and Sudo Caching | Sudo 与 Sudo 缓存 |
| Supply Chain Compromise | 供应链攻陷 |
| Supply Chain Management | 供应链管理 |
| Suppress Application Icon | 隐藏应用程序图标 |
| Switch | 交换机 |
| Symmetric Cryptography | 对称密码学 |
| SyncAppvPublishingServer | SyncAppvPublishingServer |
| System Binary Proxy Execution | 系统二进制代理执行 |
| System Checks | 系统检查 |
| System Firmware | 系统固件 |
| System Information Discovery | 系统信息发现 |
| System Language Discovery | 系统语言发现 |
| System Location Discovery | 系统位置发现 |
| System Network Configuration Discovery | 系统网络配置发现 |
| System Network Connections Discovery | 系统网络连接发现 |
| System Notifications | 系统通知 |
| System Owner/User Discovery | 系统所有者/用户发现 |
| System Partition Integrity | 系统分区完整性 |
| System Runtime API Hijacking | 系统运行时 API 劫持 |
| System Script Proxy Execution | 系统脚本代理执行 |
| System Service Discovery | 系统服务发现 |
| System Services | 系统服务 |
| System Settings | 系统设置 |
| System Shutdown/Reboot | 系统关闭/重启 |
| System Time Discovery | 系统时间发现 |
| Systemctl | Systemctl |
| Systemd Service | Systemd 服务 |
| Systemd Timers | Systemd 定时器 |
| TCC Manipulation | TCC 操纵（TCC Manipulation） |
| TFTP Boot | TFTP 引导 |
| Taint Shared Content | 污染共享内容 |
| Template Injection | 模板注入 |
| Temporary Elevated Cloud Access | 临时提升的云访问权限 |
| Terminal Services DLL | 终端服务 DLL |
| Theft of Operational Information | 窃取运营信息 |
| Thread Execution Hijacking | 线程执行劫持 |
| Thread Local Storage | 线程本地存储（TLS） |
| Threat Intel Vendors | 威胁情报供应商 |
| Threat Intelligence Program | 威胁情报计划 |
| Time Based Checks | 基于时间的检查 |
| Time Providers | 时间提供程序 |
| Timestomp | 时间戳篡改（Timestomp） |
| Token Impersonation/Theft | 令牌冒充/窃取 |
| Tool | 工具 |
| Traffic Duplication | 流量复制 |
| Traffic Signaling | 流量信号 |
| Transfer Data to Cloud Account | 传输数据到云账户 |
| Transient Cyber Asset | 瞬态网络资产 |
| Transmitted Data Manipulation | 传输中数据操纵 |
| Transport Agent | 传输代理 |
| Trap | 陷阱 |
| Trust Modification | 信任修改 |
| Trusted Developer Utilities Proxy Execution | 受信任开发者实用工具代理执行 |
| Trusted Relationship | 可信关系 |
| URI Hijacking | URI 劫持 |
| Udev Rules | Udev 规则 |
| Unauthorized Message | 未授权消息 |
| Uninstall Malicious Application | 卸载恶意应用 |
| Unix Shell | Unix Shell |
| Unix Shell Configuration Modification | Unix Shell 配置修改 |
| Unsecured Credentials | 不安全凭据 |
| Unused/Unsupported Cloud Regions | 未使用/不支持的云区域 |
| Update Software | 更新软件 |
| Upload Malware | 上传恶意软件 |
| Upload Tool | 上传工具 |
| Use Alternate Authentication Material | 使用替代认证材料 |
| Use Recent OS Version | 使用较新的操作系统版本 |
| User Account | 用户账户 |
| User Account Authentication | 用户账户认证 |
| User Account Control | 用户账户控制（UAC） |
| User Account Creation | 用户账户创建 |
| User Account Deletion | 用户账户删除 |
| User Account Management | 用户账户管理 |
| User Account Metadata | 用户账户元数据 |
| User Account Modification | 用户账户修改 |
| User Activity Based Checks | 基于用户活动的检查 |
| User Evasion | 用户规避 |
| User Execution | 用户执行 |
| User Guidance | 用户指南 |
| User Interface | 用户界面 |
| User Training | 用户培训 |
| VBA Stomping | VBA 踩踏（VBA Stomping） |
| VDSO Hijacking | VDSO 劫持 |
| VNC | VNC |
| Valid Accounts | 有效账户 |
| Validate Program Inputs | 验证程序输入 |
| Verclsid | Verclsid |
| Video Capture | 视频捕获 |
| Virtual Machine Discovery | 虚拟机发现 |
| Virtual Private Network (VPN) Server | 虚拟专用网络（VPN）服务器 |
| Virtual Private Server | 虚拟专用服务器 |
| Virtualization Solution | 虚拟化解决方案 |
| Virtualization/Sandbox Evasion | 虚拟化/沙箱规避 |
| Visual Basic | Visual Basic |
| Volume | 卷 |
| Volume Creation | 卷创建 |
| Volume Deletion | 卷删除 |
| Volume Enumeration | 卷枚举 |
| Volume Metadata | 卷元数据 |
| Volume Modification | 卷修改 |
| Vulnerabilities | 漏洞 |
| Vulnerability Scanning | 漏洞扫描 |
| WHOIS | WHOIS |
| WMI | WMI（Windows 管理规范） |
| WMI Creation | WMI 创建 |
| Watchdog Timers | 看门狗定时器 |
| Weaken Encryption | 弱化加密 |
| Web Cookies | Web Cookie |
| Web Credential | Web 凭据 |
| Web Credential Creation | Web 凭据创建 |
| Web Credential Usage | Web 凭据使用 |
| Web Portal Capture | Web 门户捕获 |
| Web Protocols | Web 协议 |
| Web Service | Web 服务 |
| Web Services | Web 服务 |
| Web Session Cookie | Web 会话 Cookie |
| Web Shell | Web Shell（网页后门） |
| Wi-Fi | Wi-Fi |
| Wi-Fi Discovery | Wi-Fi 发现 |
| Wi-Fi Networks | Wi-Fi 网络 |
| Windows Command Shell | Windows 命令 Shell |
| Windows Credential Manager | Windows 凭据管理器 |
| Windows Host Firewall | Windows 主机防火墙 |
| Windows Management Instrumentation | Windows 管理规范（WMI） |
| Windows Management Instrumentation Event Subscription | WMI 事件订阅 |
| Windows Permissions | Windows 权限 |
| Windows Registry | Windows 注册表 |
| Windows Registry Key Access | Windows 注册表键访问 |
| Windows Registry Key Creation | Windows 注册表键创建 |
| Windows Registry Key Deletion | Windows 注册表键删除 |
| Windows Registry Key Modification | Windows 注册表键修改 |
| Windows Remote Management | Windows 远程管理（WinRM） |
| Windows Service | Windows 服务 |
| Winlogon Helper DLL | Winlogon 辅助 DLL |
| Wireless Compromise | 无线攻陷 |
| Wireless Sniffing | 无线嗅探 |
| Wordlist Scanning | 字典扫描 |
| Workstation | 工作站 |
| Written Content | 书面内容 |
| XDG Autostart Entries | XDG 自动启动项 |
| XPC Services | XPC 服务 |
| XSL Script Processing | XSL 脚本处理 |
| vSphere Installation Bundles | vSphere 安装捆绑包 |
