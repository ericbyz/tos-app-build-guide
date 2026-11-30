# TOS 7 应用构建步骤 — 提炼版

> 工作目录 `Z:\business\company\twm`。本文档整合官方开发指南与本工作区实际打包经验,
> 自包含,可直接作为每波新应用的开工手册。
> 详细规范:`docs/tos-guide/tos-app-pkg-tools/TOS 7 Application Development Guide/`(20 章)。
> 参考手感仓:`tos-app-dufs`(单二进制模板)、`tos-app-homebridge`(最新,含 unpack_check 增强 + lang 端口回归检查)、`tos-app-frp`(双二进制 + config 模板种子)。
> 本手册仓随附工具:`tools/tdp_submit.py`(开发者平台提交)+ `template/scripts/`(打包脚本模板,来源与适配点见 `template/README.md`)。

---

## 一、总览:五个里程碑

| # | 里程碑 | 产出物 |
|---|--------|--------|
| 1 | 选题与引脚 | `UPSTREAM` 文件(版本+tag+sha256)、许可证确认 |
| 2 | 打包仓库搭建 | build.sh + scripts/* + DEBIAN/* + config.ini + .lang + 图标 |
| 3 | 双架构构建与校验 | `build/output/<app>_{x86_64,aarch64}.deb` + sha256 |
| 4 | VM 部署验收 | service active、端口可达、浏览器级交互通过、截图留档 |
| 5 | 发布提交 | GitHub 公开仓 + Release 双 deb;开发者平台提交审核 |

官方 Quick Start 五步(注册开发者账号 → 选应用类型 → 选模板 → 本地测试 → 提交审核)
对应上面 2→5;平台入口:<https://developer.terra-master.com>。

---

## 二、开工前决策(每仓必答)

1. **应用类型**:原生二进制 / Python 脚本 → **Deb 应用**;复杂依赖 / 多容器 → Docker 应用。
   ⚠️ TOS 不预装 Node.js / Java / Go —— Node 前端用 Go 静态编译(`CGO_ENABLED=0` + `go:embed`)
   或纯静态站 + nginx 托管;脚本用系统预装 Python 3.10。
2. **上游引脚**:官方有双架构静态二进制直接引;没有则本地交叉编译(参考 gatus:
   `C:\Users\byz\tools\go\bin\go.exe`,aarch64 用 `GOOS=linux GOARCH=arm64`)。
   大文件缓存放 `.upstream-cache/`(git-ignored),sha256 写死在 `UPSTREAM`。
3. **许可证合规**:确认上游 License,写入 `UPSTREAM` / `README` / `NOTICE`
   (Apache-2.0 / AGPL-3.0 等需附带版权与 changelog,见 build.sh 的
   `usr/share/doc/<app>/copyright` 段)。
4. **端口登记**:查已注册端口表,分配新端口并保持全局唯一
   (已注册:15280、18231、18233-18246;18240/18241 被 wallloop 内置占用禁用)。
   `.lang` 描述里出现的端口必须与 config.ini 一致(validate.py 有回归检查)。
5. **查重刷新**:提交前刷新查重快照(机制见 `docs/TNAS开源应用调研报告.md` 第十四节),
   确认选题未被平台收录。
6. **App ID 全局唯一(平台级,先到先得)**:
   - `id` 在**整个平台**全局唯一,不只限自己账号;重复 ID 直接拒绝
     (审核标准第 6 条:提交前先在平台搜索确认,§16.2)
   - 字符规则:小写字母/数字/连字符,字母开头,≤50 字符(§8.4.2)
   - 禁用通用系统词:`docker`/`bin`/`var`/`api`/`usr`/`root`/`admin`/`system`/`service` 等
   - **不得以 `tos` 开头**——平台保留 `tos` 前缀给 nginx 路由/命令命名空间,
     派生名(`nginx/<app_id>.conf`、`location /<app_id>/`)同受约束(§8.4.3 规则 8)
   - **创建后不可修改**,起名一次定终身
   - 推荐格式:`开发者前缀-应用名`(如 `eric-frp`)或反向域名(如 `com-eric-frp`);
     裸上游名(`frp`/`dufs`/`rclone`)撞车概率高
   - API 层三种冲突(POST /v1/apps,agent-api §6.2):`409 300602`(自己已注册)/
     `409 300603`(同 id 已用于其他 kind)/ **`409 300604`(已被其他开发者注册,
     永久无法再注册——先到先得,无申诉通道)**

---

## 三、打包仓库结构(以 tos-app-frp 为例)

```
tos-app-<app>/
├── UPSTREAM                    # 上游引脚:UPSTREAM_VERSION / UPSTREAM_TAG / UPSTREAM_REPO / sha256
├── config.ini                  # JSON 格式(无注释/无尾逗号/双引号),含 version + platform
├── <app>.lang                  # 多语言文件(26 locale 覆盖;name/auth/descript 每语言非空)
├── build.sh                    # 双架构构建入口
├── DEBIAN/
│   ├── control                 # Package/Version/Architecture/Depends 等
│   ├── postinst                # 安装后:种子配置、权限(chmod 640 + chown root:<appuser>)
│   ├── prerm / postrm          # 卸载前/后清理
├── images/icons/<app>.svg      # SVG 图标(必须 SVG 格式)
├── init.d/<app>.service        # systemd unit
├── packaging-extras/           # 配置模板(postinst 首装种子到 /etc/<app>/)
├── scripts/
│   ├── fetch_upstream.sh       # 下载+sha256 校验(curl 失败回退 gh release download)
│   ├── build_deb.py            # 无 dpkg-deb 环境的纯 Python 打包兜底
│   ├── unpack_check.py         # ar 结构/control tar/ROOT/ELF 机器号校验
│   ├── validate.py             # config.ini 规则 + lang 26 locale + 端口一致性
│   ├── bump_upstream.sh        # 版本升级联动 config.ini
│   └── unpack_check.py 按 app 裁剪(静态包跳过 ELF 检查,改验入口文件存在)
└── build/output/               # 产物:<app>_<platform>.deb + .sha256
```

> 上表 `scripts/*` 的可运行模板随本手册仓提供:`template/scripts/`
> (取自 tos-app-homebridge / tos-app-frp,哪些通用、哪些每应用要改,见 `template/README.md`)。

---

## 四、build.sh 构建流程(逐段说明)

```bash
./build.sh              # 双架构 x86_64 + aarch64(强制,每仓必出两枚 deb)
./build.sh x86_64       # 单架构
```

1. **解析引脚** — 读 `UPSTREAM` 得版本与 tag;校验 `config.ini` version 与引脚一致,
   不一致直接报错退出(提示跑 `scripts/bump_upstream.sh`)。
2. **下载上游** — `scripts/fetch_upstream.sh` 输出 `FETCHED_X64/FETCHED_A64`,
   sha256 循环校验至通过。
3. **staging 组装**(每平台独立目录 `build/<platform>/staging/`):
   - 应用载荷解包到 `usr/local/<app>/bin/`(注意 `--strip-components` 与 `--wildcards`)
   - `config.ini` / `<app>.lang` / `images/icons/<app>.svg` / `init.d/*.service` 各就各位
     ⚠️ config.ini 在 `usr/local/<appid>/` 下,**不在 deb 根目录**
   - Debian 文档:`usr/share/doc/<app>/copyright` + `changelog.gz`(lintian 与再分发义务)
   - per-platform 元数据:config.ini 注入 `platform`;control 注入
     `Architecture: amd64/arm64`(x86_64→amd64,aarch64→arm64)
   - maintainer 脚本 postinst/prerm/postrm 以 755 装入
4. **打包** — `dpkg-deb --build --root-owner-group`;无 dpkg-deb 时回退
   `scripts/build_deb.py`。产出 `.deb` + `.sha256` 到 `build/output/`。
5. **自检** — `scripts/unpack_check.py` 复核包结构后才算构建成功。

---

## 五、提交前校验清单

- [ ] `config.ini` 是合法 JSON(无注释、无尾逗号、双引号),version 与 UPSTREAM 一致
- [ ] `.lang` 覆盖 26 locale(可超集;未翻译语言填英文可接受;
      `name`/`auth`/`descript` 每语言非空,空白与标点占位不放行)
- [ ] 图标为 SVG,路径 `/images/icons/<appid>.svg`
- [ ] systemd unit:`User=` 非 root;省略 `Restart=`、`MemoryDenyWriteExecute`、`Requires=`;
      必带 `NoNewPrivileges` / `ProtectSystem=strict` / `ReadWritePaths`;专用系统用户
- [ ] 版本号合法(4.2 规范,数值可比较)且 config.ini 与 DEBIAN/control 一致、数值递增
- [ ] unpack_check.py / validate.py 全部通过
- [ ] 全部脚本/配置 LF 行尾(见第六节坑 1)
- [ ] 真机或 VM 走完 安装→启动→停止→卸载 全流程

---

## 六、高频坑位(违反即返工)

| # | 坑 | 解法 |
|---|-----|------|
| 1 | **CRLF 行尾**:Windows 编辑的脚本到 TOS 报 `bad interpreter` | 提交前 `grep -rl $'\r' *.sh *.py *.ini *.lang *.service *.conf` 排查,`sed -i 's/\r$//'` 转换 |
| 2 | **Node.js 依赖**:TOS 不预装,`node: command not found` | Go 静态编译(CGO_ENABLED=0)或系统 Python 3.10 或纯静态站 |
| 3 | **postinst 种子引用**漏子目录前缀 | 引用 `packaging-extras/` 下的文件必须带子目录前缀(scrutiny 先例) |
| 4 | **config.ini 位置**放错 | 在 `usr/local/<appid>/config.ini`,不是 deb 根 |
| 5 | **Git Bash on Windows** | MSYS 路径改写用 `MSYS2_ARG_CONV_EXCL`/`MSYS2_ENV_CONV_EXCL` 精确前缀;sha256sum 的 `*` 前缀改用 python hashlib;heredoc 嵌套改用 Write 工具 |
| 6 | **Go JIT 实机崩**(go2rtc 先例) | systemd 省略 `MemoryDenyWriteExecute` |
| 7 | **tar 管道 SIGPIPE**(pipefail 下 head 截断) | 完整读取 `tar -tzf` 到变量再取首个路径段 |
| 8 | **平台元数据错配** | config.ini `platform` 与 control `Architecture` 必须随构建目标联动写入 |

---

## 七、VM 部署验收(每应用最低门槛)

环境:`vm/runbook.md` 有全部坑位;paramiko SFTP + SSH(端口 9222;凭据见内部 runbook,不写入公开仓)。

1. `dpkg -i` 后:**service active**、端口 **netstat 可见**、外部 **curl 200**。
2. 浏览器级验收(IAB):页面加载 + 关键交互一遍
   (静态页验一个功能点;Gatus 加一个 monitor;listmonk 登录向导;frps dashboard 显示)。
   ⚠️ Angular 应用 locator click 会超时,改用 CUA 坐标点击。
3. `systemctl restart` 后端口/服务恢复。
4. 截图留档进 runbook 对应波次的"实测记录"。

静态应用(无二进制)额外接线:nginx conf.d + system_app_data 三件套 + /usr/www 图标,
抄自家静态仓(excalidraw / drawdb)。

---

## 八、发布与提交

### 8.1 GitHub
```bash
git init && git commit
gh repo create ericbyz/tos-app-<app> --public --source . --push
gh release create <tag> build/output/<app>_x86_64.deb build/output/<app>_x86_64.deb.sha256 \
                       build/output/<app>_aarch64.deb build/output/<app>_aarch64.deb.sha256
```
命名建议:`<app>_<arch>.deb`(平台自动从 Release 拉取,无需手动上传到平台)。

### 8.2 开发者平台(工具:本仓 `tools/tdp_submit.py`,token 在 `~/.tdp_curlrc`)
```bash
python tdp_submit.py apps                       # 列出现有应用实体
python tdp_submit.py ensure-apps gatus frp      # 创建缺失实体(deb, 双架构各一)
python tdp_submit.py submit <app> x86_64 <tag>  # 两段式:创建任务→轮询→confirm
python tdp_submit.py releases <app_uuid>        # 查看 Release 资产
```
submit 内置:任务状态轮询、失败步骤诊断(advice)、平台字段回读校验
(platform 不匹配自动 cancel)、confirm 后进入审核。

审核通过后应用上架 TOS App Center。

---

## 九、官方文档索引

| 章节 | 内容 |
|------|------|
| 02 架构策略 | Deb vs Docker 选型;非预装依赖处理 |
| 03 Quick Start | 五步发布流程 |
| 04 包规范 | config.ini / .lang / 图标 / 版本号(4.2)/ CRLF 规范(4.6) |
| 06 开发环境 | 无 TNAS 硬件时用 Ubuntu 22.04 VM 或远程测试设备 |
| 08 Deb 开发 / 09 Docker 开发 | 分类型细节 |
| 10 权限模型 / 11 签名 | systemd 权限与包签名 |
| 13 本地测试 / 14 CI/CD | 测试与流水线 |
| 15 发布流程 / 16 审核标准 | Release 命名与审核要点 |
| 19 FAQ | 常见问题 |
