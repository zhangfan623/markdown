# xuanwu 工具分析

## 一、项目概述

该项目是 EBS (Elastic Block Storage) 存储系统的运维管理工具集 (`ebstools`) 的一部分，位于 `xuanwu/tools/xuanwu/src/` 目录下。使用 Go 语言编写，属于玄武 (xuanwu) 存储集群的部署、配置、监控和升级自动化运维工具。

- **项目路径**: `xuanwu/tools/xuanwu/src/`
- **语言**: Go
- **核心依赖**:
  - `github.com/dongleiw/dssh` — 远程 SSH 执行库，提供批量命令执行、文件传输、进程/端口检测等能力
  - `ezone.ksyun.com/ezone/storage-sre/utils.git/builtin_log_wrapper` — 统一日志封装
  - `ezone.ksyun.com/ezone/storage-sre/utils.git/eagles` — Eagles 监控告警 API 客户端
  - `github.com/pborman/getopt/v2` — 命令行参数解析
  - `xuanwulib` — 玄武集群库，提供集群元信息查询 (CMS IP、账号、IDC 等)
  - `gopkg.in/yaml.v2` — YAML 配置解析

---

## 二、main.go 分析

### 2.1 文件职责

`main.go` 是整个 `xuanwu` CLI 工具的入口文件，负责：
1. 定义命令树结构（`Cmd` 类型）和所有子命令
2. 初始化日志、加载配置
3. 解析命令行参数并分发到对应的 handler 回调函数

### 2.2 核心数据结构

```go
type Cmd struct {
    name     string           // 命令名称
    help     string           // 帮助说明
    callback func([]string)   // 叶子节点的回调函数
    sub_cmds []*Cmd           // 子命令列表
}
```

**设计模式**: 树形命令结构。每个 `Cmd` 节点要么是**中间节点**（有 `sub_cmds`，无 `callback`），要么是**叶子节点**（有 `callback`，无 `sub_cmds`）。`Check()` 方法在启动时验证这一不变式。

### 2.3 命令树结构

```
xuanwu (root)
├── init                    # 初始化
│   ├── basic               # 基础初始化（时间同步、账号创建、zeus/falcon-agent安装等）
│   └── tabletserver        # 格式化数据盘、调整内核参数
├── install                 # 安装
│   ├── tabletserver
│   ├── tools
│   ├── zk                  # ZooKeeper
│   ├── ebsmaster           # ★ EBS Master
│   ├── kylinmaster
│   ├── snapshotserver
│   ├── monitor_logs
│   ├── falcon_agent
│   └── zeus_agent
├── conf                    # 上传配置
│   ├── tabletserver
│   ├── tools
│   ├── ebsmaster           # ★ EBS Master
│   ├── kylinmaster
│   └── snapshotserver
├── acl                     # 白名单管理
│   └── tabletserver
├── monitor                 # 部署监控
│   ├── tabletserver
│   ├── ebsmaster           # ★ EBS Master
│   ├── kylinmaster
│   └── snapshotserver
├── expand                  # 扩容
│   └── tabletserver
├── noc                     # NOC 操作
│   └── expandtab           # 机器迁移到线上节点
├── upgrade                 # 升级
│   ├── tabletserver
│   ├── tools
│   ├── kylinmaster
│   ├── gateway
│   ├── ebsmaster           # ★ EBS Master
│   └── snapshot
├── check                   # 检查
│   ├── conf
│   ├── proc
│   ├── noc
│   ├── mlnx_cx5_driver
│   └── nvme_fw
├── get                     # 获取
│   └── conf
├── sla                     # SLA 相关
│   ├── generate_internal_sla
│   └── generate_user_sla
└── op                      # 操作
    ├── set-active-rw       # 设置/取消整机切从
    └── test                # 测试
```

（★ 标记的命令对应的 handler 实现在 `ebsmaster.go` 中）

### 2.4 main() 函数执行流程

```
main()
  │
  ├── 1. log.Init()                          → 初始化日志
  ├── 2. g_root_cmd.Check()                  → 校验命令树不变式
  ├── 3. os.Executable() → g_curdir           → 获取可执行文件所在目录
  ├── 4. rand.Seed()                         → 初始化随机数种子
  ├── 5. 读取环境变量 CONFCHECK              → 控制是否跳过配置检查
  ├── 6. dssh.Initialize(true)               → 初始化 SSH 库
  ├── 7. g_cfg.Load("../conf/conf.yaml")     → 加载 YAML 配置
  ├── 8. log.SetLogLevel_str(g_cfg.Log_level)→ 设置日志级别
  ├── 9. parse_cmd(os.Args[1:])             → 解析命令行，返回回调函数
  └── 10. callback(args)                     → 执行对应 handler
```

### 2.5 命令解析机制 `parse_cmd()`

- 递归遍历命令树，逐个匹配 `os.Args` 中的命令名
- 找到叶子节点 → 返回其 `callback` 和剩余参数
- 未找到 → 打印 usage 并返回 `nil, nil`（后续 `main()` 中 `os.Exit(1)`）

### 2.6 关键全局变量

| 变量 | 类型 | 用途 |
|------|------|------|
| `g_curdir` | string | 可执行文件所在目录，所有相对路径的基准 |
| `g_disable_conf_check` | bool | 是否禁用配置一致性检查（受 `CONFCHECK=false` 环境变量控制） |
| `g_cfg` | *Config | 全局配置实例，从 `conf.yaml` 加载 |
| `g_root_cmd` | Cmd | 命令树根节点 |

---

## 三、ebsmaster.go 分析

### 3.1 文件职责

`ebsmaster.go` 实现了 EBS Master 组件的全生命周期管理操作，包括：
- **安装** (`ebsmaster_install`)
- **配置上传** (`ebsmaster_upload_conf`)
- **监控部署** (`MonitorEbsmaster`)
- **升级** (`EbsmasterUpgrade`，含 active/shadow 切换逻辑)
- **告警屏蔽** (`block_alarm_ebsmaster`)

### 3.2 关键常量

```go
const g_ebsmaster_port_re = "9290|9291|9292"
var g_ebsmaster_port_array = []int{9290, 9291, 9292}
```

EBS Master 使用三个端口 (9290, 9291, 9292)，这三个端口的状态用于判断节点是 **active** 还是 **shadow**：
- 三个端口都存在 → **active** 节点
- 三个端口都不存在 → **shadow** 节点
- 部分端口存在 → **异常状态**，直接报错

### 3.3 核心函数详解

#### 3.3.1 `ebsmaster_install(version, ips)` — 安装

```
执行流程:
  1. is_idc()              → 校验目标 IP 在正确机房
  2. is_time_correct(0.5)   → 校验时间同步（偏差 < 0.5s）
  3. ProcExistErrOnFalse()  → 确认 ebs_master 进程不存在
  4. BackupPath()           → 备份已有安装目录
  5. download_from_scm()    → 从 SCM 下载 xuanwu-ebs 包
  6. runs_and_log()         → 解压、移动到安装目录、创建日志目录
  7. generate_server_ini()  → 生成 server.ini（注入 region/az 信息）
```

安装目录: `/home/{account}/ebs/master/`

#### 3.3.2 `ebsmaster_upload_conf(account, idc, default_conf_dir, ips)` — 上传配置

```
执行流程:
  1. is_idc()              → 校验机房
  2. is_time_correct()     → 校验时间
  3. ProcExistErrOnFalse() → 确认进程不存在
  4. upload_file()         → 上传 ebsmaster.conf → master.conf
```

#### 3.3.3 `ebsmaster_has_active(ips)` — 检查 Active 节点

使用 `dssh.PortExistErrOnFalse` 检查是否有节点持有全部三个端口 (9290/9291/9292)。如果没有任何 active 节点，返回错误。

#### 3.3.4 `ebsmaster_upgrade_shadow(account, version, ip, upgrade_dir)` — 升级 Shadow 节点

这是单节点升级的核心流程：

```
执行流程:
  1. ProcExistErrOnFalse()        → 确认 ebs_master 进程存在
  2. download_from_scm()          → 从 SCM 下载新版本包
  3. 备份旧文件:
     - master.conf → master.conf.old
     - ebs_master  → ebs_master.old
     - control     → control.old
  4. rm ebs_master + control stop → 删除可执行文件并停止进程
  5. sleep 10 + control check     → 确认进程已停止
  6. 替换文件:
     - master.conf.new → conf/master.conf
     - 新 bin/* → bin/
  7. control start + check        → 启动并验证
  8. 连续 120s 持续检测进程存活   → 确保新版本稳定运行
```

**安全机制**:
- 每步都有错误检查，失败立即返回
- 备份旧文件以便回退
- 120 秒持续观察防止新版本崩溃

#### 3.3.5 `ebsmaster_switch_to_shadow(account, ip, ips)` — Active 切换为 Shadow

当需要升级一个 active 节点时，先将其切换为 shadow：

```
执行流程:
  1. 检查端口状态:
     - 全部端口有 → 是 active，继续切换
     - 全部端口无 → 已是 shadow，直接返回 nil
     - 部分端口有 → 异常，报错退出
  2. control stop && sleep 3 && control start  → 重启触发主备切换
  3. 等待最多 15s，直到 ebsmaster_has_active(ips) 成功 → 新 active 已选出
  4. 再等待 60s，持续检测所有节点进程存活 → 确保新 active 稳定
```

#### 3.3.6 `GetEbsmasterIpShadowFirst()` — 获取 IP 列表（Shadow 优先）

```
执行流程:
  1. 从 CMS 获取 ebsmaster IP 列表
  2. 检查每个 IP 的端口状态
  3. 排序：shadow 节点（无端口）排在前面，active 节点（有端口）排在后面
  4. 部分端口存在的节点 → 报错
```

**设计意图**: 升级时先升级 shadow 节点，再升级 active 节点（需要先切换），最大限度减少服务中断。

#### 3.3.7 `block_alarm_ebsmaster(ip)` — 屏蔽告警

升级期间通过 Eagles API 屏蔽该节点的监控告警，避免升级过程中的告警风暴：

屏蔽的监控指标：
- `proc.num/name=ebs_master`
- `net.port.listen/port=9290|9291|9292`
- `ebs.master.FATAL/user=ebs|work`
- `ebs.master.ERROR/user=ebs|work`

屏蔽时长：当前时间前 100s 到后 600s（共 700s 窗口）。

#### 3.3.8 `EbsmasterUpgrade(session, version)` — 升级编排（核心）

这是 EBS Master 升级的主入口，编排整个升级流程：

```
执行流程:
  1. GetEbsmasterIpShadowFirst()                    → 获取 IP 列表（shadow 优先）
  2. 前置检查:
     - master.conf.new 文件必须存在（用户需提前上传）
     - 所有节点 ebs_master 进程必须存活
     - 必须有 active 节点存在
  3. 串行升级每个节点:
     for each ip:
       a. block_alarm_ebsmaster(ip)                → 屏蔽告警
       b. ebsmaster_switch_to_shadow(account, ip)  → 如是 active 则切换为 shadow
       c. ebsmaster_upgrade_shadow(...)             → 升级该节点
  4. 任一步骤失败 → 立即终止，返回错误
```

**升级策略**: 串行升级，逐节点进行，保证集群始终有 active 节点对外服务。

#### 3.3.9 `MonitorEbsmaster(ips)` — 监控部署

```
执行流程:
  1. is_online_ebsmaster(ips)                      → 校验 IP 属于集群
  2. 遍历 ../monitor/ebsmaster/ 下的目录
  3. 上传所有监控脚本到 /data/apps/monitor/ebs/ebsmaster/
  4. 读取 cron.tpl，替换 [WORK_ACCOUNT] 占位符
  5. 写入 /etc/cron.d/ebsmaster.crontab（root 权限）
```

### 3.4 Handler 函数（CLI 入口）

| Handler | 命令 | 参数 | 功能 |
|---------|------|------|------|
| `handler_install_ebsmaster` | `xuanwu install ebsmaster` | `-c` 集群, `-v` 版本, `-z/-h/-H` IP来源 | 安装 EBS Master |
| `handler_conf_ebsmaster` | `xuanwu conf ebsmaster` | `-c` 集群, `-z/-h/-H` IP来源 | 上传配置 |
| `handler_monitor_ebsmaster` | `xuanwu monitor ebsmaster` | `-c` 集群, `-z/-h/-H` IP来源 | 部署监控 |
| `handler_upgrade_ebsmaster` | `xuanwu upgrade ebsmaster` | `-c` 集群, `-s` session, `-v` 版本 | 升级 |

所有 handler 遵循统一模式：
1. 定义 getopt 参数选项
2. 参数不足时打印 usage 退出
3. 解析参数
4. 校验必填参数
5. 获取 IP 列表（从 zonefile / hostfile / 单个 IP）
6. 创建 Cluster 实例
7. 调用 Cluster 方法执行操作
8. `assert_err()` 检查错误

### 3.5 Cluster 结构体与 ebsmaster 的关系

`Cluster` 结构体（定义在 `cluster.go`）封装了集群元信息，ebsmaster.go 中的函数通过它获取：
- `GetAccount()` — 运维账号名
- `GetIdc()` — 机房标识
- `GetRegion()` / `GetAz()` — 地域/可用区
- `GetCMSEbsMasterIp()` — 从 CMS 获取 ebsmaster IP 列表

Cluster 层的薄封装方法：
- `Cluster.InstallEbsmaster(version, ips)` → `self.ebsmaster_install(version, ips)`
- `Cluster.UploadConfsOfEbsmaster(ips)` → `ebsmaster_upload_conf(...)`
- `Cluster.MonitorEbsmaster(ips)` → 直接实现
- `Cluster.EbsmasterUpgrade(session, version)` → 直接实现

---

## 四、架构关系图

```
┌─────────────────────────────────────────────────────────────────┐
│                         main.go                                 │
│  ┌───────────────┐    ┌──────────────┐                         │
│  │   Cmd Tree    │───▶│  parse_cmd()  │──▶ callback(args)       │
│  └───────────────┘    └──────────────┘                         │
│         │             main() 初始化:                             │
│         │             - log / dssh / config                      │
│         │                                                       │
│    命令树引用的 handler 函数                                      │
└─────────┼───────────────────────────────────────────────────────┘
          │
          ▼
┌─────────────────────────────────────────────────────────────────┐
│                      ebsmaster.go                               │
│                                                                  │
│  Handler 函数 (CLI 入口)           核心业务函数                    │
│  ┌──────────────────────┐        ┌──────────────────────┐        │
│  │handler_install_ebsmaster│     │ ebsmaster_install()   │        │
│  │handler_conf_ebsmaster   │────▶│ ebsmaster_upload_conf│        │
│  │handler_monitor_ebsmaster│     │ MonitorEbsmaster()   │        │
│  │handler_upgrade_ebsmaster│     │ EbsmasterUpgrade()   │        │
│  └──────────────────────┘        └──────────┬───────────┘        │
│                                              │                   │
│              ┌───────────────────────────────┤                   │
│              ▼                               ▼                   │
│  ┌─────────────────────┐    ┌──────────────────────────┐         │
│  │ ebsmaster_upgrade   │    │ ebsmaster_switch_to      │         │
│  │ _shadow()           │    │ _shadow()                │         │
│  └─────────────────────┘    └──────────────────────────┘         │
│              │                               │                   │
│              ▼                               ▼                   │
│  ┌─────────────────────┐    ┌──────────────────────────┐         │
│  │ download_from_scm() │    │ ebsmaster_has_active()   │         │
│  │ (remote.go)         │    │ GetEbsmasterIpShadowFirst│        │
│  └─────────────────────┘    └──────────────────────────┘         │
│                              │                                   │
│              ┌───────────────┤                                   │
│              ▼               ▼                                   │
│  ┌─────────────────┐  ┌──────────────────┐                       │
│  │block_alarm_     │  │ dssh (SSH 库)     │                       │
│  │ebsmaster()      │  │ - ProcExist       │                       │
│  │ (eagles API)    │  │ - PortExist        │                       │
│  └─────────────────┘  │ - SudoRuns         │                       │
│                        │ - BackupPath       │                       │
│                        └──────────────────┘                       │
│                                                                   │
│  依赖: cluster.go (Cluster结构体) → xuanwulib (集群元信息)          │
│        remote.go (download_from_scm, runs_and_log 等辅助函数)      │
│        cfg.go (Config 全局配置)                                   │
└───────────────────────────────────────────────────────────────────┘
```

---

## 五、设计特点与代码质量评价

### 5.1 优点

1. **命令树模式**: `main.go` 使用树形 `Cmd` 结构组织命令，扩展性好，新增命令只需在树中添加节点并实现 handler。
2. **错误链式传播**: 所有函数采用 `if err == nil { ... }` 模式串联，任何步骤失败都会立即终止，避免错误累积。
3. **Active/Shadow 机制**: EBS Master 采用主备高可用架构，升级时先切换再升级，保证服务连续性。
4. **Shadow 优先升级**: `GetEbsmasterIpShadowFirst()` 将 shadow 节点排在前面，减少不必要的切换操作。
5. **升级期间告警屏蔽**: `block_alarm_ebsmaster()` 避免升级过程中产生误告警。
6. **前置校验完备**: 安装/升级前检查机房归属、时间同步、进程状态、配置文件存在性等。
7. **120秒持续观测**: 升级后连续检测进程存活，确保新版本稳定。

### 5.2 潜在改进点

1. **回滚机制不完整**: `ebsmaster_upgrade_shadow` 虽然备份了旧文件，但没有在升级失败时自动回滚的代码路径。handler 的 usage 中提到"失败回滚"，但实际实现中失败直接 `return err`，需人工介入回滚。
2. **`is_idc()` 被禁用**: `remote.go` 中 `is_idc()` 函数直接 `return nil`（TODO），机房校验实际未生效。
3. **硬编码端口和路径**: 端口号 (9290/9291/9292)、安装目录等硬编码在代码中，不同集群如果使用不同端口需要修改源码。
4. **错误信息不够具体**: 多处使用 `fmt.Errorf("execute failed")` 等泛化错误，定位问题时信息不足。
5. **`ebsmaster_upload_conf` 中注释不匹配**: 注释写"上传tabletserver.conf"，实际上传的是 `ebsmaster.conf`。
6. **`block_alarm_ebsmaster` 屏蔽窗口**: 屏蔽时长 700s（前100s+后600s），如果升级耗时超过 600s，后续节点升级时告警可能已恢复。

### 5.3 安全性评价

- **无敏感信息泄露**: 代码中不含明文密码或密钥。
- **SSH 公钥硬编码**: `remote.go` 中 `create_account` 函数硬编码了 `pubkey_ebs` 和 `pubkey_lijin4` 两个 SSH 公钥，属于运维工具的常见做法，但建议从配置文件加载。
- **sudo 权限**: 多处使用 `dssh.SudoRuns` 以 sudo 执行命令，依赖 SSH 免密 sudo 配置。

---

## 六、文件间依赖关系

```
main.go
  ├── 引用 → cfg.go         (g_cfg, Config 结构体)
  ├── 引用 → cluster.go     (new_cluster, Cluster 结构体)
  ├── 引用 → handlers.go    (handler_init_basic, handler_install_*, 等)
  └── 引用 → ebsmaster.go   (handler_install_ebsmaster, handler_conf_ebsmaster,
                              handler_monitor_ebsmaster, handler_upgrade_ebsmaster)

ebsmaster.go
  ├── 引用 → cluster.go     (Cluster 结构体, is_online_ebsmaster)
  ├── 引用 → remote.go      (download_from_scm, runs_and_log, run_and_log,
                              is_idc, is_time_correct, generate_server_ini)
  ├── 引用 → utils.go       (get_ips_from_zonefile_or_hostfile_or_hosh,
                              assert_err, upload_file, write_to_remotefile)
  ├── 引用 → cfg.go         (g_cfg)
  └── 引用 → xuanwulib      (Cluster, 通过 cluster.go 间接使用)
```

---

## 七、总结

`main.go` 是 xuanwu 运维工具的入口和命令路由中心，通过树形命令结构将 40+ 个运维操作组织成清晰的层次。`ebsmaster.go` 专注于 EBS Master 组件的安装、配置、监控和升级管理，其中最复杂的是升级流程——采用 **active/shadow 主备切换 + 串行逐节点升级** 策略，在保证服务可用性的前提下完成版本更新。整体代码结构清晰、错误处理链式传播、前置校验完备，是典型的存储系统运维自动化工具实现。