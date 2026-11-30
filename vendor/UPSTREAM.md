# 内置补丁脚本集

`vendor/w10ui/` 是 [adavak/Win_ISO_Patching_Scripts](https://github.com/adavak/Win_ISO_Patching_Scripts)
的完整副本（含 `W10UI.cmd`、`Start.cmd`、`Scripts/*.meta4`、`bin/` 工具链），
构建流水线默认从这里取脚本，不再在运行时克隆外部仓库。

- 同步时间：2026-11-30
- 上游分支：`master`
- 上游提交：`0fce4ae229a98603d892e61471b36959a6a6f73a`（2026-11-25）
- W10UI 版本：v10.67
- 文件数：54（约 26 MB）

## 更新方式

由 `.github/workflows/sync-scripts.yml` 每日 02:00 UTC 自动比对上游，有变化则整体覆盖并提交。
也可手动触发该工作流。构建侧如需临时验证上游最新脚本，把入口工作流的 `scripts_source`
改成 `upstream` 即可，不影响内置副本。

## 为什么必须保持同步

`Scripts/*.meta4` 是补丁清单，决定当月打哪些补丁。内置副本如果长期不更新，构建会一直
复用旧清单——指纹不变，门控会判定「无新补丁」并跳过，产物就会停留在旧版本。因此
**同步工作流是这条链路的关键环节，不要停用**。

## 许可

上游脚本集自带 `LICENSE`，随目录一并保留。修改与再分发请遵循其条款。
