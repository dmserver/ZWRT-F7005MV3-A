# ZWRT-Build · SG350H / F7005MV3

基于 [cheneylaw/ZWRT-Build](https://github.com/cheneylaw/ZWRT-Build) 的做法，源码实时拉 [fxfall/ZWRT](https://github.com/fxfall/ZWRT)，只用 GitHub Actions 编 **两台机器**：

| 机型 | input | Profile | 产物 |
|---|---|---|---|
| STAR SG350H（兼容 SG351 / SG350 v1.1） | `dev_star_sg350h` | `star_sg350h` | sysupgrade + itb |
| ZTE ZXHN F7005MV3 | `dev_zte_f7005mv3` | `zte_f7005mv3` | sysupgrade + itb |

本仓库不含任何上游源码，只放「怎么编」和「编哪些插件」。每次构建实时拉上游，打上本仓库的配置，产物发布到本仓库 Releases，每机型保留最近 3 次。

---

## 和上游 ZWRT-Build 的差异

| 项目 | 上游 | 本仓库 |
|---|---|---|
| 机型 | 15 台可选，默认 4 台 | **只留 SG350H + F7005MV3** |
| 内网穿透 | EasyTier、ZeroTier、Lucky、Lumen | **只编 EasyTier + Lumen** |
| 主题 | Maofan（默认）、Vantage | **两个全部不编**，用上游自带 `luci-theme-design` |
| 其余插件 | — | 与原清单一致 |

具体的清单差异：

- 内网穿透保留 `easytier` + `luci-app-easytier`（额外 feed）和 `luci-app-lumen`
- 不编 `zerotier`、`luci-app-zerotier`、`lucky`、`luci-app-lucky`（与原仓库一致，`packages.extra.conf` 里 Lucky 的源码也一并删掉）
- 移除 `luci-theme-maofan`、`luci-app-maofan`、`maofan-data`、`maofan-stun`
- 移除 `luci-theme-vantage`、`luci-app-vantage`（`packages.extra.conf` 里两条主题源码也一并删掉）

保留并启用的额外包：`luci-app-zte-iptv`、`zte-iptv-omcproxy`、`zte-iptv-msd`、`luci-app-prism`、`luci-app-ttyd`，加上机型默认的 `luci-app-zte-pon`、`luci-app-zte-sqm`、`npu-qos`、`sqm-npu-policy`、`zte-pon-tools`、`zte-core` 等。

---

## 仓库结构

```
.
├── .github/workflows/build-firmware.yml   # 唯一的构建流程
├── plugins.conf                            # 插件清单（会被拷进源码树）
├── packages.extra.conf                     # 外部插件来源（当前为空模板）
├── feeds.extra.conf                        # 额外 feed（easytier）
├── files/etc/config/luci                   # 覆盖到固件：默认 design 主题
└── README.md
```

想改插件就只动 `plugins.conf`：一行一个包名，`-` 前缀表示强制关闭。

---

## 怎么用

1. 在 GitHub 新建仓库（建议 **Public**，私有仓库跑 Actions 要扣额度），把本目录内容推上去：

   ```bash
   git init
   git add .
   git commit -m "init"
   git branch -M main
   git remote add origin https://github.com/<你的用户名>/<仓库名>.git
   git push -u origin main
   ```

2. 打开仓库 **Settings → Actions → General → Workflow permissions**，选 **Read and write permissions**，保存。
   （不开这一步，创建 Release 会 403。）

3. **Actions → Build Firmware → Run workflow**，默认已勾选两台，直接跑；只想验配置就勾 `check_only`。

首次跑要装依赖 + 拉上游 + 编两个机型，约 60~120 分钟。之后有 dl 缓存会快一些。

---

## 触发方式

**手动**：`Run workflow` 面板参数

| 参数 | 默认 | 说明 |
|---|:---:|---|
| `dev_star_sg350h` | ✅ | SG350H |
| `dev_zte_f7005mv3` | ✅ | F7005MV3 |
| `release` | ✅ | 编完创建 Release；定时触发总是创建 |
| `check_only` | ⬜ | 只验证配置不编译，约 10 分钟，用来验证包名 |
| `upstream_ref` | `master` | 上游 ref，可填分支 / 标签 / commit |

一个机型都不勾会直接报错退出，不会回落到默认两台（回落只对定时触发生效）。

**定时**：每天北京时间 **09:07** 和 **21:07** 各一次，跑两台。改间隔只动 workflow 里的 `schedule` 块：

```yaml
    - cron: '7 21 * * *'        # 每天 21:07（当前）
    - cron: '7 21 */3 * *'      # 每 3 天 21:07
    - cron: '7 21 * * 1'        # 每周一 21:07
```

`timezone` 已设 `Asia/Shanghai`，不用自己换算 UTC；分钟写 `7` 是为了避开整点拥堵；写两条是为了容错。`schedule` 只认默认分支上的 workflow 文件。

**固定上游版本**：`upstream_ref` 填 commit（如 `9c7a7060`）即可复现某次成功构建，不必 fork。

---

## 产物

命名：`immortalwrt-<版本号>-<时间戳>-zte-zx279133-<机型>-squashfs-sysupgrade.bin`，时间戳为北京时间 `yymmdd-HHMM`。

| 文件 | 用途 |
|---|---|
| `*-squashfs-sysupgrade.bin` | 系统内升级（LuCI「备份/刷写固件」或 `sysupgrade`） |
| `*-initramfs.itb` | U-Boot / 原厂工具首次刷入、救砖 |

每次 Release 还附带 `packages-<机型>.txt`（完整包清单）、`config-<机型>.txt`（.config）、`sha256sums.txt`。

保留策略：Actions artifact 30 天；Release 每机型最近 3 次；dl 缓存每机型最近 1 份。

---

## 主题说明

两份第三方主题去掉后，固件用上游自带的 **design**（`package/fxfall/luci-theme-design`，机型默认包里就有），`bootstrap` 作备用。`files/etc/config/luci` 里已把 `mediaurlbase`、`luci.themes` 指向 design，不再引用 maofan。

如果你现在跑的是 Maofan 版本、刷本固件时勾了「保留配置」：新固件首次启动时，`30_luci-theme-design` 这个 uci-defaults 会把 `luci.main.mediaurlbase` 重设回 design，页面不会白屏。万一真遇到白屏，SSH 进去执行：

```sh
uci set luci.main.mediaurlbase=/luci-static/design && uci commit luci && /etc/init.d/uhttpd restart
```

内网穿透只编 EasyTier 与 Lumen；ZeroTier、Lucky 不编，需要时把 `plugins.conf` 里对应两行的 `#` 去掉（Lucky 还要在 `packages.extra.conf` 补回源码）再编一次即可。

---

## 刷机

1. 核对文件名里的机型与设备一致
2. 备份原厂固件和当前配置（`sysupgrade -b`）
3. `squashfs-sysupgrade.bin` 系统内升级；`initramfs.itb` 走 U-Boot 救砖
4. 刷入后首次登录**立刻修改密码**

默认管理地址 `192.168.1.1`，用户 `root`，密码按上游默认（空）。

---

## 常见问题

**`::error::插件 'xxx' 在配置里不存在`**
包名拼错、所在 feed 没装，或 `upstream_ref` 太旧。先跑 `check_only` 定位。

**`::error::插件 'xxx' 存在但被关闭了`**
依赖不满足或与其它包冲突，多见于对内核版本敏感的第三方包（本仓库是 Linux 7.3）。

**`::error::机型 xxx 未生效`**
Profile 名与 `target/linux/zte/image/**/*.mk` 里的 `define Device/<名字>` 不一致，或上游删了该机型。

**Release 创建 403**
Settings → Actions → General → Workflow permissions 改成 Read and write permissions。

**构建一小时才失败在 `target/linux/install`**
镜像超出分区槽位 —— 别把大体积插件塞进 initramfs 路径。SG350H 是 211 MiB UBI，F7005MV3 是 16 MiB kernel 槽。

**上游改了 feed，缓存里是旧包**
`dl` 缓存 key 不含上游 commit，到 Actions → Caches 清一次对应机型的缓存。

---

## 致谢

源码与补丁：[fxfall/ZWRT](https://github.com/fxfall/ZWRT) · 上游基线：[ImmortalWrt](https://github.com/immortalwrt/immortalwrt) / [OpenWrt](https://github.com/openwrt/openwrt) · 构建思路：[cheneylaw/ZWRT-Build](https://github.com/cheneylaw/ZWRT-Build)

固件按「原样」提供，不对设备损坏、数据丢失负责；刷机前请自备原厂固件备份。
