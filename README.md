# 在 `GitHub Actions` 上自动集成 `Windows 10/11` 更新

本仓库基于 [`yuanpeirong/UpdateWinISO`](https://github.com/yuanpeirong/UpdateWinISO) 独立发展，使用
[`adavak/Win_ISO_Patching_Scripts`](https://github.com/adavak/Win_ISO_Patching_Scripts) 自动集成微软月度更新。

**版本号不写死**：每次构建完成后，从集成后的镜像元数据中读取真实 build 号，用于产物命名、tag 与发布标题。

**构建自持**：母盘与补丁脚本均已内置/镜像到本仓库，构建时不再依赖任何外部仓库。

| 依赖 | 存放位置 | 获取方式 |
| :--- | :--- | :--- |
| 母盘 ISO（5 个系统，15 分卷） | 本仓库 Release `Windows10ISO` / `Windows11ISO` | `mirror-masters.yml` 从上游转存 |
| 补丁脚本与清单（54 文件，26 MB） | `vendor/w10ui/` | `sync-scripts.yml` 每 3 小时同步上游 |
| 微软补丁包本体 | 微软官方 CDN | 唯一无法自行镜像的外部依赖 |

## 地址

1. 本仓库：https://github.com/LIUBANGJIAN/WinISO-AutoBuild
2. 补丁脚本（已内置，仅作来源标注）：https://github.com/adavak/Win_ISO_Patching_Scripts
3. 上游（母盘原始来源、原始流水线）：https://github.com/yuanpeirong/UpdateWinISO
4. 许可证：GPL-3.0（保留原版权声明，修改部分见提交历史）

## 构建平台

| 平台 | 母盘 ISO | 补丁清单 | 滚动 tag |
| :--- | :--- | :--- | :--- |
| Windows 10 LTSB 2016 | `cn_windows_10_enterprise_2016_ltsb_x64_dvd_9060409.iso` | `script_14393_x64.meta4` | `Windows10_LTSB_2016_Builds` |
| Windows 10 LTSC 2019 | `cn_windows_10_enterprise_ltsc_2019_x64_dvd_9c09ff24.iso` | `script_17763_x64.meta4` | `Windows10_LTSC_2019_Builds` |
| Windows 10 LTSC 2021 | `zh-cn_windows_10_enterprise_ltsc_2021_x64_dvd_033b7312.iso` | `script_19041_x64.meta4` | `Windows10_LTSC_2021_Builds` |
| Windows 11 LTSC 2024 | `zh-cn_windows_11_enterprise_ltsc_2024_x64_dvd_cff9cd2d.iso` | `script_26100_x64.meta4` | `Windows11_LTSC_2024_Builds` |

> Windows 10 22H2 消费版已于 2025-10 结束支持，本仓库不再构建。

## 版本号从哪里来

1. 从本仓库内置的 `vendor/w10ui/Scripts/` 读取当月补丁清单（`.meta4`），计算 SHA-256 指纹；
2. 若指纹与上次发布一致 → 直接跳过（不重复消耗构建资源）；
3. 从本仓库 Release 下载母盘 → `Start.cmd` 按镜像 build/arch 自动选清单并下载当月补丁 → `W10UI` 集成；
4. 对产物 `ISO\sources\install.wim`（或 `.esd`）执行 `dism /Get-WimInfo`，读取
   `Version` + `ServicePack Build`，拼成 `19044.7850` 这样的真实版本号；
5. 版本号写入文件名、Release 标题与正文，同时埋入 `<!-- BUILD=… -->` 供下次比对。

## 校验规则（任一不满足即构建失败）

| 规则 | 目的 |
| :--- | :--- |
| 版本号必须匹配 `主版本.修订号` | 防止解析异常造成错误命名 |
| 不低于入口 yml 的 `min_build` | 防止补丁未集成、产物异常偏旧 |
| 不低于上一版 build | 防止版本回退 |
| 上游 `W10UI.cmd` 版本 ≥ 10.62 | 旧脚本处理不了 2026 年下半年的补丁形态 |

## 如何调整平台

流水线逻辑集中在 `.github/workflows/_build-iso.yml`，各平台入口只传参数：

```yaml
jobs:
  build:
    permissions:
      contents: write
    uses: ./.github/workflows/_build-iso.yml
    with:
      label: LTSC 2021
      file_prefix: Windows10_LTSC2021_amd64
      target_tag: Windows10_LTSC_2021_Builds
      master_iso: zh-cn_windows_10_enterprise_ltsc_2021_x64_dvd_033b7312.iso
      master_release: Windows10ISO
      master_parts: 3
      patch_script: script_19041_x64.meta4
      min_build: '19044.7850'
```

可选参数：`master_repo`（默认上游，镜像母盘后改成自己的仓库）、`skip_if_unchanged`（默认 `true`）。

## 关于 `mycmd` / `myini`

- `mycmd/W10UI.cmd`（v10.58z）**已不再覆盖**上游脚本。旧版脚本无法正确处理 2026 年下半年起的补丁打包形态，
  会导致新补丁被静默跳过、产物停留在旧 build。该目录仅作历史存档。
- `myini/W10UI.ini` 未启用，构建使用上游预设。

## 滚动 tag 说明

`*_Builds` 系列 tag 为滚动 tag，每次成功发布会被强制移动到当前提交；按版本号命名的 tag
（如 `Windows10_LTSC2021_amd64-19044.7184`）用于留存历史构建出处。
