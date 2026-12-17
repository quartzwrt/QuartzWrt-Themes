# QuartzWrt-Themes (`themes` feed)

<p align="center">
  <strong>QuartzWrt 的第三方 LuCI 主题源</strong><br>
  Vantage · 7Dollar · Aurora · 整仓镜像 · 版本锁定
</p>

<p align="center">
  <img src="https://img.shields.io/badge/feed-themes-3DDC84" alt="themes feed">
  <img src="https://img.shields.io/badge/themes-not%20preinstalled-6E6E73" alt="not preinstalled">
</p>

本仓库是 QuartzWrt 的 `themes` Feed：收录经许可核对的上游 LuCI 主题，整仓镜像、版本锁定，并随 QuartzWrt 的签名 apk 源发布。**主题不预装**，用户按需安装。

QuartzWrt 自有主题 [Quartz](https://github.com/quartzwrt/QuartzWrt-Packages/tree/main/luci/theme/luci-theme-quartz) 在 `quartz` Feed，不在这里。

## 收录

| 主题 / 应用 | 上游 | 许可证 |
| :--- | :--- | :--- |
| `luci-theme-vantage` + `luci-app-vantage` + `luci-app-vantage-aps` + `luci-app-vantage-tailscale` + `luci-app-vantage-traffic` | [anothaDev/luci-theme-vantage](https://github.com/anothaDev/luci-theme-vantage) | GPL-3.0-or-later |
| `luci-theme-7dollar` | [itsmaiGe/luci-theme-7dollar](https://github.com/itsmaiGe/luci-theme-7dollar) | Apache-2.0 |
| `luci-theme-aurora` + `luci-app-aurora-config` | [eamonxg/luci-theme-aurora](https://github.com/eamonxg/luci-theme-aurora) | Apache-2.0 |

锁定 commit、排除项与避撞规则见 [`docs/FORKS.md`](docs/FORKS.md)。Vantage 当前按 **6 个包**收录（含 tailscale / traffic / updater 扩展）。

## 范围与边界

- 只收录许可证清晰、上游仍在维护、与基座已有主题不冲突的主题。
- 第三方主题与 Quartz Dashboard / QuartzModem 等页面的兼容性以实际安装结果为准；不承诺所有插件页面完全一致。
- 主题不预装，按需安装；卸载或切换主题后按 LuCI 菜单缓存规则刷新。

## 使用

固件已接入 QuartzWrt 软件源：

```sh
apk update
apk add luci-theme-vantage      # 或 luci-theme-7dollar / luci-theme-aurora (+ luci-app-aurora-config)
```

安装后在 LuCI → 系统 → 语言和界面选择主题。

### Dashboard 门控

安装 `luci-app-vantage` 后，`luci-app-dashboard` 的 `zzz-quartz-dashboard-gate.json` 会按当前主题切换落地页：

- Quartz 主题 → `admin/dashboard`（QuartzWrt Dashboard）
- Vantage 主题 → `admin/dashboard-vantage`（Vantage 概览）
- 7Dollar 自带 Home / Devices / Apps 入口

切换主题时由 `quartz-dashboard-gate` 触发器刷新菜单缓存，不需要手动清缓存。

## 结构

```text
themes/<名>/                 # 上游整仓镜像（包目录 + LICENSE / NOTICE）
scripts/sync-mirrors.sh      # 整仓镜像，排除 .git
docs/FORKS.md                # 上游 / 锁定 / 许可证 / 排除 / 同步节奏
.github/workflows/sync-upstreams.yml  # 每周同步并开 PR（审查后合并）
```

## 同步与准入

- 只收录**许可证清晰**、上游仍在维护、与基座已有主题不冲突的主题。
- 上游整仓镜像到 `themes/<名>/`；不直接改镜像目录，适配走补丁或本 Feed 的应用包。
- 每周同步 workflow 只开 PR，不自动合并；合并前核对许可证、包名、菜单与 dashboard 门控。
- 同名主题若基座已提供，不重复收录。

## 相关仓库

| 仓库 | 说明 |
| :--- | :--- |
| [QuartzWrt-Builder](https://github.com/quartzwrt/QuartzWrt-Builder) | 固件构建与发布 |
| [QuartzWrt-Packages](https://github.com/quartzwrt/QuartzWrt-Packages) | Quartz 自有主题、Dashboard、daemon、app-api |
| [QuartzWrt-ThirdParty](https://github.com/quartzwrt/QuartzWrt-ThirdParty) | 社区插件与受控 Fork |
| [QuartzWrt-Themes](https://github.com/quartzwrt/QuartzWrt-Themes) | 本仓库：第三方主题源 |
| [QuartzWrt-App](https://github.com/quartzwrt/QuartzWrt-App) | Flutter 移动端 |

官网：<https://quartzwrt.org>

## 许可证

本仓库未单独声明根许可证；`themes/` 下各主题保留上游许可证（GPL-3.0-or-later / Apache-2.0），分发时请一并保留 `LICENSE` / `NOTICE`。
