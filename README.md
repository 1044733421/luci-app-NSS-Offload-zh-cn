# NSS 硬件加速 LuCI 简体中文语言包（自制！！！不保证兼容！）

适用于小米 AX3000T 高通版（RD03v2，IPQ5018）的 ADCDS OpenWrt 定制固件中的
**状态 → NSS Offload** 页面。该页面来自独立的 LuCI 应用 `luci-app-nss`，不是
OpenWrt 官方基础中文包的一部分。

本语言包按 ADCDS `openwrt-xiaomi-ax3000t-rd03v2` **v2.1.4** 镜像里的
`luci-app-nss 26.297.66141~06157bb` 制作，翻译了该版本页面和“概览”卡片里的
全部 68 条界面文案。只改界面显示，不修改 NSS 驱动、防火墙或网络配置。

把 Offload 译作中文 OpenWrt 社区更常用的“硬件加速”。`NSS`、`ECM`、`REO`、
`GMAC`、`DSA`、`VLAN`、`SQM`、`nsstbl`、`wifili`、`ath11k` 等技术标识保留原样。

## 交付文件

| 文件 | 用途 |
| --- | --- |
| `luci-i18n-nss-zh-cn-1.0.0-r1.apk` | 推荐。可直接安装的 LuCI 语言包（未签名） |
| `nss.zh-cn.lmo` | 编译后的 LuCI 翻译目录，可用于不经过 apk 的手动安装 |
| `source/po/zh_Hans/nss.po` | 可编辑的简体中文翻译源文件；也可提交给上游构建 |
| `SHA256SUMS.txt` | 校验值 |

## 为什么单独装语言包

`luci-i18n-base-zh-cn` 只翻译 LuCI 基础界面，并不包含第三方应用 `luci-app-nss`
的文案。该应用源码里有波兰语 `po/pl/nss.po`，但没有简体中文。因此先确保系统
已启用简体中文，再补装本语言包即可；不需要重新刷机。

如果路由器其余界面也还是英文，可先安装官方基础中文包，并把界面语言设为简体中文：

```sh
apk update
apk add luci-i18n-base-zh-cn
```

随后在 LuCI 的 **系统 → 语言和界面**（不同主题的菜单名可能略有差异）选择
**简体中文 (Simplified Chinese)**，保存并应用。也可以用 SSH：

```sh
uci set luci.main.lang='zh_cn'
uci commit luci
```

## 安装 APK（推荐）

下面的地址 `192.168.1.1` 是该 RD03v2 固件的默认 LAN 地址；请按你的实际地址替换。
在电脑的 PowerShell / 终端里把语言包传到路由器（首次连接会询问主机密钥和 root 密码）：

```powershell
scp .\luci-i18n-nss-zh-cn-1.0.0-r1.apk root@192.168.1.1:/tmp/
```

然后登录路由器安装：

```sh
ssh root@192.168.1.1
apk add --allow-untrusted /tmp/luci-i18n-nss-zh-cn-1.0.0-r1.apk
```

这个包是我在本地生成并自行命名的非官方语言包，**没有 OpenWrt/ADCDS 的仓库私钥
签名**，所以只对这一次命令加 `--allow-untrusted`。如果固件的 apk 只认
`--allow-unsigned`，改用：

```sh
apk add --allow-unsigned /tmp/luci-i18n-nss-zh-cn-1.0.0-r1.apk
```

安装后刷新 LuCI（建议 `Ctrl+F5` 强制刷新）。如果菜单标题仍然显示英文，清掉
LuCI 的临时缓存并重新加载 `rpcd`，或者直接重启一次路由器：

```sh
rm -rf /tmp/luci-indexcache* /tmp/luci-modulecache
/etc/init.d/rpcd restart
```

确认已安装：

```sh
apk info -e luci-i18n-nss-zh-cn
ls -l /usr/lib/lua/luci/i18n/nss.zh-cn.lmo
```

正常情况下，**状态 → NSS Offload** 会显示为 **状态 → NSS 硬件加速**，页面标题、
状态徽标、表头、说明文字以及“概览”里的 NSS/ECM/温度项目都会变为中文。

## 如果 APK 不能安装：只放 LMO 文件

APK 的作用只是把下面这一个文件装到正确位置，因此也可以手动复制：

```powershell
scp .\nss.zh-cn.lmo root@192.168.1.1:/tmp/
```

```sh
mkdir -p /usr/lib/lua/luci/i18n
cp /tmp/nss.zh-cn.lmo /usr/lib/lua/luci/i18n/nss.zh-cn.lmo
chmod 644 /usr/lib/lua/luci/i18n/nss.zh-cn.lmo
rm -rf /tmp/luci-indexcache* /tmp/luci-modulecache
/etc/init.d/rpcd restart
```

## 卸载恢复

APK 安装：

```sh
apk del luci-i18n-nss-zh-cn
rm -rf /tmp/luci-indexcache* /tmp/luci-modulecache
/etc/init.d/rpcd restart
```

手动安装：删除 `/usr/lib/lua/luci/i18n/nss.zh-cn.lmo`，然后清缓存并重启
`rpcd`。本语言包没有改动任何 UCI 配置，卸载后无需恢复配置。

## 兼容性与注意

- 这是正常 LuCI 语言包，仅增加一个 `.lmo` 翻译文件，不需要重启内核或重刷固件。
- 它适配的是上述 `luci-app-nss` 版本的 68 条 msgid。若以后升级固件，页面新增的
  字符串可能仍为英文；已有字符串的译文仍可正常使用。可先用
  `apk list -I luci-app-nss` 查看当前版本，差异较大时以新版本的
  `po/templates/nss.pot` 更新 `source/po/zh_Hans/nss.po` 后重新编译。
- 从 LuCI 的“软件包”页面上传一个来源不受信任的本地包时，浏览器界面可能不接受
  未签名包；使用上面的 `apk add` 命令更可靠。
- 翻译源文件采用 GPL-2.0-only，与 `luci-app-nss` 的许可证一致。如果希望长期
  随固件安装，可把 `source/po/zh_Hans/nss.po` 放到源码树的
  `package/nss/luci-app-nss/po/zh_Hans/nss.po`，OpenWrt 的 `luci.mk` 会按标准流程
  生成名为 `luci-i18n-nss-zh-cn` 的翻译包。
