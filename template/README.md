# 打包工具模板(scripts/ + tools/)

本目录收录主手册(根目录 README.md)提到的全部工具,开新仓时把
`template/scripts/` 整目录拷进 `tos-app-<app>/scripts/` 即可。

## 来源与通用性

| 文件 | 取自 | 通用性 |
|------|------|--------|
| `scripts/build_deb.py` | tos-app-homebridge | ✅ 通用:纯 Python ar/tar 打包,无 dpkg-deb 环境的兜底 |
| `scripts/fetch_upstream.sh` | tos-app-homebridge | ✅ 通用:逻辑全部由 `UPSTREAM` 引脚文件驱动(仅头注释带应用名,可顺手改) |
| `scripts/unpack_check.py` | tos-app-homebridge | ✅ 通用:ar 结构 / control tar / ROOT / ELF 机器号校验,按参数传入 app/platform/version |
| `scripts/make_lang.py` | tos-app-homebridge | ✅ 通用:生成/校验 26 locale 的 `.lang` 文件 |
| `scripts/validate.py` | tos-app-homebridge | ⚠️ **半通用**:config.ini 规则 + lang 覆盖 + 端口一致性等主体检查通用;尾部含应用专属断言(种子路径、service ExecStart 等),**每个应用按需增删** |
| `scripts/bump_upstream.sh` | tos-app-frp | ⚠️ **半通用**:UPSTREAM/config.ini/DEBIAN control 三处版本联动通用;中间 `ASSET_x86_64`/`ASSET_aarch64` 的 sed 是 frp 的资产命名,按上游实际命名改写 |
| `tools/tdp_submit.py` | 本工作区 tools/ | ✅ 通用:开发者平台 Agent API 封装(apps / ensure-apps / submit / releases);token 读 `~/.tdp_curlrc`;`GH_OWNER` 常量按账号改 |

## 每应用适配清单

1. `validate.py`:删掉模板尾部的 homebridge 专属断言,换成自己应用的种子路径 / service 检查
2. `bump_upstream.sh`:改 `ASSET_*` 两行 sed,匹配上游 release 资产命名
3. `tdp_submit.py`:改 `GH_OWNER`(以及如需,`BASE` 保持官方 API 地址不动)
4. 新应用首次使用前跑一遍:`bash -n scripts/*.sh && python -m py_compile scripts/*.py`

## 权威参考仓

模板永远是快照;最新演进以 [ericbyz/tos-app-homebridge](https://github.com/ericbyz/tos-app-homebridge) 为准
(任务卡钦定参考手感:unpack_check 增强 + lang 端口回归检查都在该仓)。
