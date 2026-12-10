# 小爱音箱 Pro LX06 开启SSH

 


照着做就能跑通：先开启 SSH，再把 root 口令换成自己的。会用 Windows、会复制命令即可。

**约定**

- `{花括号}` 是占位符，换成你自己的值。文中 IP、SN、MAC、口令均已脱敏。
- 代码块注明执行位置：**PowerShell**（电脑）、**WSL**（电脑上的 Ubuntu）、**音箱**（SSH 登录后）。
- 每步末尾有 ✅ 判据，不通过就别往下走。

## 一、30 秒原理

| 词 | 一句话 |
|---|---|
| 镜像 | 音箱系统的安装包，这里是一个 `.squashfs` 文件 |
| squashfs | 只读压缩文件系统，像刻好的光盘：能读不能改。改口令只能"解包 → 改 → 重打包" |
| A/B 双系统 | `boot0+system0`、`boot1+system1` 两套，一次只用一套，起不来自动切另一套 |
| U-Boot | 开机引导，按环境变量 `boot_part` 选系统，`boot_failcnt` 记连续失败次数 |
| 烧录窗口 | 上电后约 0.5～1 秒内芯片接受 USB 烧录指令，过了就正常开机 |
| dropbear | 精简 SSH 服务端。出厂被条件锁住，补丁负责解锁 |
| `/etc/shadow` | 存口令哈希，不存明文 |
| OTA | 官方在线升级。补丁会封死它，防止补丁被覆盖 |

分区（以设备上 `cat /proc/mtd` 为准）：

| 分区 | 大小 | 内容 |
|---|---|---|
| bootloader / tpl | 2 MB / 8 MB | 引导与底层初始化 |
| boot0 / boot1 | 各 `0x600000`（6 MB） | 内核 |
| system0 | `0x2820000`（42,074,112 字节） | 根文件系统 A |
| system1 | `0x2800000`（41,943,040 字节） | 根文件系统 B |
| data | `0x13e0000`（约 20 MB） | Wi-Fi、米家绑定、SSH 主机密钥等 |

整件事一句话：**电脑上把镜像做对 → USB 写进 system0 → 重新上电**。只写 system0、不碰 data，所以 Wi-Fi 和绑定都保留。

## 二、准备

**硬件**

- 小爱音箱 Pro **LX06**。其他型号的镜像不通用，刷错会变砖。
- Windows 10/11 电脑，以及一根**能传数据**的 Micro-USB 线（只能充电的线是头号坑）。
- 音箱和电脑在同一局域网。
- 可选：3.3V USB-TTL 串口线。系统起不来时，这是唯一的救命通道。

**软件**

| 软件 | 用途 | 获取 | 自检 |
|---|---|---|---|
| Amlogic USB Burning Tool | 提供 `update.exe` | Amlogic 官方或 open-xiaoai 文档给出的版本 | 运行 `update.exe` 有输出 |
| OpenSSH 客户端 | 登录音箱 | Windows「可选功能」 | `ssh -V` |
| WSL2 + Ubuntu | 改镜像用的 Linux 环境 | `wsl --install -d Ubuntu` | `wsl -l -v` |
| squashfs-tools、openssl | 解包/打包、生成哈希 | WSL 内 `sudo apt install -y squashfs-tools openssl` | `unsquashfs -version` |
| Git（可选） | 查看补丁源码 | git-scm.com | `git --version` |

**工作目录**（PowerShell）：

```powershell
$WORK = "D:\lx06-work"
New-Item -ItemType Directory -Force "$WORK\backup","$WORK\images","$WORK\tools" | Out-Null
```

下文的 `{WORKDIR}` 指这个目录，在 WSL 里对应 `/mnt/d/lx06-work`。另外准备两个值：`{DEVICE_IP}`（从路由器客户端列表或米家 App 网络信息里查）和 `{NEW_ROOT_PASSWORD}`（一个强随机串）。

## 三、确认机型与版本

米家 App → 设备 → 设置 → 设备信息：确认型号是 LX06，记下固件版本（例如 1.88.221）。

- App 显示的版本可能是云端字段，和设备实际运行的不一致。能登录之后，以设备上 `cat /etc/openwrt_version`、`uname -a` 的结果为准。
- **镜像版本要和对应的 boot 内核配套**，因为 rootfs 里的 `/lib/modules` 必须和内核匹配。实测 boot0 内核构建于 2025-07-01，对应 1.88.221；boot1 构建于 2025-09-16，对应 1.94.13。往 system0 写，就选 1.88.221。

✅ 确认是 LX06，并定下要用的版本号。

## 四、打通 USB 烧录通道

烧录窗口只有上电后约 1 秒。所以顺序是：**先让脚本反复探测，再给音箱上电**。抓到之后必须在同一次连接里立刻执行读或写，所以探测和读写放在同一个脚本里。

把下面的内容保存为 `{WORKDIR}\tools\lx06.ps1`。脚本只用英文提示，避免 PowerShell 5.1 下中文乱码。

```powershell
# lx06.ps1 - catch the burn window, then identify / read / write immediately
param(
  [Parameter(Mandatory)][ValidateSet('identify','read','write')][string]$Action,
  [string]$Part, [string]$File, [string]$Size,
  [string]$Exe = 'C:\Program Files (x86)\Amlogic\USB_Burning_Tool\update.exe',
  [int]$WaitSeconds = 180
)
if ($Action -eq 'write' -and (Get-Item $File).Length -ge 0x2800000) { Write-Host '!!! image too large'; exit 1 }
Write-Host '>>> Power on the speaker now (USB already connected)'
$deadline = (Get-Date).AddSeconds($WaitSeconds); $ok = $false
while ((Get-Date) -lt $deadline) {
  $o = & $Exe identify 2>&1 | Out-String
  if ($o -match 'firmware version') { $ok = $true; break }
  Start-Sleep -Milliseconds 100
}
if (-not $ok) { Write-Host '!!! burn window not caught'; exit 2 }
Write-Host '*** CONNECTED'
switch ($Action) {
  'read'  { & $Exe mread store $Part normal $Size $File }
  'write' { & $Exe partition $Part $File }
}
```

使用（PowerShell）：

```powershell
cd {WORKDIR}\tools
Set-ExecutionPolicy -Scope Process Bypass   # 只对当前窗口生效
.\lx06.ps1 identify
```

操作顺序：音箱断电、USB 线接好 → 运行脚本 → 看到 `>>> Power on` 再插电。

✅ 出现 `CONNECTED`，重复 3 次至少成功 2 次。不行就依次排查：

1. 换一根能传数据的线；
2. 换主板后置 USB 口，别用扩展坞；
3. 上电瞬间看设备管理器里是否闪现 `WorldCup Device`（VID_1B8E）；
4. 关掉杀软的 USB 防护。

## 五、备份（改动前做一次）

每条命令都要重新上电，单独抓一次窗口：

```powershell
.\lx06.ps1 read system0 {WORKDIR}\backup\system0.img 0x2820000
.\lx06.ps1 read system1 {WORKDIR}\backup\system1.img 0x2800000
.\lx06.ps1 read boot0   {WORKDIR}\backup\boot0.img   0x600000
.\lx06.ps1 read boot1   {WORKDIR}\backup\boot1.img   0x600000
```

**`mread` 读 system0 会读不全。** 实测读到 41,943,040 字节时报 `Want read 65536 bytes, actual len 0`，会话随即断开。这不一定影响使用，因为 squashfs 的实际数据只有约 37 MB。**判断备份能不能用，要看文件系统是否完整，不看字节数**（WSL）：

```bash
unsquashfs -s system0.img | grep "Filesystem size"   # 应小于文件长度
unsquashfs -l system0.img > /dev/null && echo OK      # 能完整列出才算可用
```

**不要相信在音箱上 `dd if=/dev/mtd4` 出来的镜像。** 实测这样得到的文件，尾部 `0x02460000～0x024ab000` 共 300 KiB 是坏的，正好是 squashfs 元数据表所在的位置。它的超级块能读，但 `unsquashfs` 会报 `File system corruption detected`。拿它回滚，system0 会挂不上。

所以**回滚源用官方发布的镜像**（见第六章），自己的备份用于留档和对比。实测首次刷机前备份出来的 system0、system1，就是原厂 1.88.221 和 1.94.13。

记录校验值：

```powershell
Get-FileHash {WORKDIR}\backup\*.img,{WORKDIR}\images\*.squashfs -Algorithm SHA256 |
  ForEach-Object { "$($_.Hash.ToLower())  $(Split-Path $_.Path -Leaf)" } |
  Set-Content {WORKDIR}\CHECKSUMS.txt
```

✅ 备份都通过了 `unsquashfs -l` 检查，校验值已存档。

## 六、获取补丁镜像

发布页：https://github.com/idootop/open-xiaoai/releases 。文件名 `<机型>_<版本>.squashfs` 是原厂包，`<机型>_<版本>_patched.squashfs` 是已打补丁的包，补丁包的 root 口令是公开默认值 `open-xiaoai`。

| 文件 | 字节数 | SHA256（取自 GitHub API 的 digest 字段） |
|---|---|---|
| LX06_1.88.221.squashfs | 37,496,763 | `eba7caf6a5c7e257d327fbff6e748e351a058ffdc2d2b704536549aa2c155ce7` |
| LX06_1.88.221_patched.squashfs | 38,449,152 | `e07f7389656bbaf52e52bb763ec317ad80f264e77919bbf1d5a3648bff38b288` |
| LX06_1.94.13.squashfs | 37,500,699 | `317a54909f12b63f22128965bf9005c06435d15f61c4202bb88c4524bf1e2ef4` |
| LX06_1.94.13_patched.squashfs | 38,453,248 | `3fbcfcd8a2130f5421d0bc3a3b22cb5a3de59b5d3678a3a14b23541aa9474225` |

**下载慢**：国内直连 GitHub，单个连接只有约 60 KB/s，还经常卡住。可以用浏览器配合代理下载，或者加上加速前缀：

```
https://gh-proxy.com/https://github.com/idootop/open-xiaoai/releases/download/LX06_1.88.221/LX06_1.88.221_patched.squashfs
```

镜像站是第三方的，无论从哪下载，**都以上表的 SHA256 为准**。另外，浏览器重复下载时，可能把完整的文件存成 `xxx.squashfs.0`，原文件名那份反而是没下完的。核对时看大小和哈希，不要只看文件名。

两条路线：

- **A（推荐）**：直接刷 `_patched` 包，先把流程跑通，再按第九章换口令。
- **B**：用仓库 `packages/client-patch` 从原厂包自己打补丁。其中 `src/patch.sh` 负责应用 `patches/*.patch`，`src/squashfs.sh` 负责打包。这样不需要信任别人做好的成品。

✅ 手上有一个镜像，并且能说清它的来源、SHA256、是否带补丁。

## 七、刷入并开启 SSH

```powershell
(Get-Item {WORKDIR}\images\LX06_1.88.221_patched.squashfs).Length   # 必须 < 41943040
(Get-FileHash {WORKDIR}\images\LX06_1.88.221_patched.squashfs).Hash  # 与第六章一致
.\lx06.ps1 write system0 {WORKDIR}\images\LX06_1.88.221_patched.squashfs
```

大小上限取 `0x2800000`（41,943,040 字节），这是项目打包脚本用的上限，比 system0 分区小，留有余量。预期输出：

```
[update]:Transfer size 0x24ab000B(36MB)
[update]:mwrite success
```

**写入过程中绝不能断电、拔线。** 看到 `mwrite success` 后，手动断电再上电（设备上的 `reboot` 不可靠），等 40～60 秒。

登录。新版 Windows OpenSSH 默认禁用 ssh-rsa，需要显式打开：

```powershell
ssh -o HostKeyAlgorithms=+ssh-rsa -o PubkeyAcceptedAlgorithms=+ssh-rsa root@{DEVICE_IP}
```

✅ 用默认口令 `open-xiaoai` 能拿到 shell，`uname -a` 显示 `4.9.61 … aarch64`。连不上时这样查：

- 超时：IP 变了，去路由器里按 MAC 找。
- `no matching host key type`：漏了上面两个 `-o` 参数。
- `Permission denied`：刷进去的不是补丁包。
- 22 端口拒绝连接：dropbear 没起来，回滚。

不登录也能先做个预检：`Test-NetConnection {DEVICE_IP} -Port 22` 能连通，而且端口返回 `SSH-2.0-dropbear`。

## 八、补丁改了什么（逐条可验证）

四个 patch（01-ssh、02-login、03-ota、04-start）只改 shell 脚本和配置文件，不动二进制：

| 文件 | 改动 | 目的 | 验证（音箱） |
|---|---|---|---|
| `/etc/init.d/dropbear` | 删掉蓝牙模式判断、`/data/ssh_en` 开关和 enable 判断 | SSH 无条件自启 | `grep -c ssh_en /etc/init.d/dropbear` 输出 0 |
| `/etc/shadow` | 替换 root 哈希 | 可以用口令登录 | `head -1 /etc/shadow` |
| `/etc/pam.d/common-auth` | 注释掉 `libmico-pam.so`，启用 `pam_unix.so` | 走本地口令认证 | `grep -n pam_unix /etc/pam.d/common-auth`，该行没有被注释 |
| `/etc/inittab` | `ttyS0` 改为 `ash --login` | 串口免登录，用于救砖 | `grep ttyS0 /etc/inittab` |
| `/bin/ota` | `download_upgrade()`、`upgrade()` 开头直接 `return 1` | 禁用 OTA | `grep -n "no upgrade" /bin/ota` |
| `/bin/flash.sh` | `upgrade_param_check()` 开头直接 `return 1` | 堵住刷机脚本这条升级入口 | `grep -A3 upgrade_param_check /bin/flash.sh` |
| `/etc/init.d/wireless` | OTA 下载分支 `exit 3` | 堵住无线下载 | `grep -n download_fail /etc/init.d/wireless` |
| `/etc/rc.local` | 加入 `[ -f "/data/init.sh" ] && sh /data/init.sh &` | 给以后的自启脚本留入口 | `grep init.sh /etc/rc.local` |

副作用：**OTA 被永久关闭**。另外，system0 和 system1 的版本号不同是正常的，因为只刷了 system0。

✅ 上表全部符合预期，`fw_env -g boot_part` 返回 `boot0`。

## 九、把 root 口令换成自己的

**为什么只能重打包**：`mount | grep " / "` 会显示 `/dev/mtdblock4 on / type squashfs (ro…)`。根文件系统物理上就是只读的，`passwd` 会报 `Read-only file system`，运行期间没有任何办法修改。

**三条硬规则**

1. 用 **root** 身份，在 WSL 的 **Linux 目录**里操作（例如 `/root/lx06`）。不要在 `/mnt/c`、`/mnt/d` 下解包，否则设备节点 `dev/console`、文件权限和属主会丢失。
2. 打包参数**逐项照抄原镜像**，只给 `-comp` 和 `-b` 是不够的。
3. 改完要**用工具证明**只有 `etc/shadow` 变了。

以下命令在 WSL 里执行，先用 `wsl -u root` 进入 root：

```bash
mkdir -p /root/lx06 && cd /root/lx06
cp /mnt/d/lx06-work/images/LX06_1.88.221_patched.squashfs base.squashfs
sha256sum base.squashfs                       # 必须是 e07f7389…b288

unsquashfs -s base.squashfs                   # 按下表确定打包参数
rm -rf orig rootfs verify
unsquashfs -d orig   base.squashfs >/dev/null # 对照组
unsquashfs -d rootfs base.squashfs >/dev/null # 修改组
head -1 orig/etc/shadow    # root:$1$open-xia$nLuyH2rHYhdlW4Oy4DiqV0:18128:0:99999:7:::（即 open-xiaoai）
grep -F '/data/init.sh' orig/etc/rc.local     # 基线里必须已有这一行

read -rs PW; echo                             # 静默输入新口令：不回显、不进 history
HASH=$(openssl passwd -1 -salt open-xiaoai "$PW"); unset PW
sed -i "1s|^root:[^:]*:|root:${HASH}:|" rootfs/etc/shadow
head -1 rootfs/etc/shadow                     # root:$1$open-xia$<22位>:18128:0:99999:7:::
diff -rq --no-dereference orig rootfs         # 只应输出 etc/shadow 一行

mksquashfs rootfs new.squashfs -comp xz -b 131072 -noappend \
  -all-root -always-use-fragments -no-xattrs -no-exports

unsquashfs -s new.squashfs                    # 除时间和大小外，与基线一致
stat -c %s new.squashfs                       # 必须 < 41943040
unsquashfs -d verify new.squashfs >/dev/null
sums() { (cd "$1" && find . -type f -print0 | sort -z | xargs -0 sha256sum); }
diff <(sums orig) <(sums verify)              # 只应有 ./etc/shadow 不同
diff <(unsquashfs -lls base.squashfs | awk '{$4=$5="";print}') \
     <(unsquashfs -lls new.squashfs  | awk '{$4=$5="";print}') && echo "listing identical"
sha256sum new.squashfs
cp new.squashfs /mnt/d/lx06-work/images/LX06_1.88.221_patched_newpw.squashfs
```

`unsquashfs -s` 的输出和 `mksquashfs` 参数的对应关系：

| `unsquashfs -s` 输出 | `mksquashfs` 参数 |
|---|---|
| `Compression xz` | `-comp xz` |
| `Block size 131072` | `-b 131072` |
| `Always-use-fragments option is specified` | `-always-use-fragments` |
| `Xattrs are not stored` | `-no-xattrs` |
| `Filesystem is not exportable via NFS` | `-no-exports` |
| `Number of ids 1`（全部属于 root） | `-all-root` |

如果输出里还有 `Dictionary size`、`Filters` 之类的压缩器选项，也要照样带上。如果本机的 mksquashfs 和原镜像不兼容，就用仓库里的 `Dockerfile` 搭环境（Alpine + squashfs-tools），**不要换压缩算法硬凑**。

实测结果（基线 1.88.221_patched）：新镜像 38,449,152 字节，和基线一样大；1349 个文件中只有 `etc/shadow` 变了，673 个软链接和 1 个设备节点全部一致。

**刷入与验证**：按第七章把 `_newpw` 镜像写入 system0，断电后重新上电，然后检查：

- 新口令能登录；
- 旧口令 `open-xiaoai` **必须**被拒绝（`Permission denied`），只验证新口令不够；
- `grep init.sh /etc/rc.local` 那一行还在，`/data` 下的原有内容、Wi-Fi 和米家绑定都保持；
- SSH 不会提示主机密钥变化，因为密钥存在 `/data` 里。

**回滚**：把原版 `_patched.squashfs`（哈希已核对）按第七章刷回 system0。不要用设备上 dd 出来的镜像。U-Boot 还有 `boot_failcnt` 机制，起不来时会自动切到另一套系统。

## 十、验收清单

| # | 检查项 | 方法 | 预期 |
|---|---|---|---|
| 1 | 烧录通道 | `.\lx06.ps1 identify` | `CONNECTED` |
| 2 | 回滚源 | 官方 `_patched` 镜像 | SHA256 与第六章一致 |
| 3 | 刷写 | 刷写输出 | `mwrite success` |
| 4 | 口令 | `ssh root@{DEVICE_IP}` | 新口令能进，旧口令被拒 |
| 5 | 内核 | `uname -a` | `4.9.61 … aarch64` |
| 6 | 补丁 | 第八章表格逐条检查 | 全部符合 |
| 7 | 启动分区 | `fw_env -g boot_part` | `boot0` |
| 8 | 数据 | `ls /data`、Wi-Fi、米家 | 保持不变 |
| 9 | 原生功能 | 喊唤醒词 | 正常应答 |

## 十一、安全提醒

- 22 端口对整个内网开放，而且只靠口令这一重认证。口令要用强随机串，只存放在密码管理器里。
- 串口 `ttyS0` 免登录，物理上能接触到设备就能拿到 root。
- OTA 已关闭，以后不会再收到官方安全更新。
- dropbear 主机密钥是首次启动时生成的，存在 `/data/etc/dropbear/`，每台设备都不同，重刷 system0 也不会变。想重新生成，就删掉这个文件，再执行 `/etc/init.d/dropbear restart`。
- 文档、截图、聊天记录里不要出现真实口令、SN、MAC 或 IP。

## 附录 A：踩坑清单

1. **USB 线只能充电**：识别不到设备时第一个怀疑它。
2. **顺序**：先运行脚本，再给音箱上电，窗口只有约 1 秒。探测和读写要放在同一次连接里；只要有一次读写失败，这次会话就断了，需要重新上电。
3. **`mread` 读不全 system0**：用 `unsquashfs -l` 判断镜像能不能用，不看字节数。
4. **设备上 `dd /dev/mtd4` 的镜像**：实测尾部元数据损坏，不能用于回滚。
5. **版本**：以设备上看到的版本为准，App 只作参考；rootfs 的版本要和 boot 内核配套。
6. **下载**：GitHub 慢就用代理或 gh-proxy，以 SHA256 为准；浏览器可能把完整的文件存成 `.0` 后缀。
7. **解包位置和身份**：在 `/mnt/*` 下解包或不用 root 解包，会丢失设备节点和权限。
8. **打包参数**：只给 `-comp`、`-b` 不够，`unsquashfs -s` 显示的所有选项都要照抄。
9. **`diff -r` 比较设备节点会误报**，因为它会比较时间属性。复核时用逐文件 sha256 加 `unsquashfs -lls` 清单比对。
10. **shadow 首行格式**是 `root:$1$…:18128:0:99999:7:::`，只替换第二个字段。不要在 Windows 下编辑 shadow，CRLF 会破坏这个文件。
11. **MD5 crypt 的盐最多 8 个字符**：`-salt open-xiaoai` 实际生效的是 `open-xia`。
12. **口令里有 `$`、`%` 等特殊字符**：用单引号包起来，或者用 `read -rs` 交互输入。
13. **Windows OpenSSH** 需要加 `+ssh-rsa` 相关参数。
14. **只验证新口令不够**，旧口令也必须登录失败。
15. **`pkill -f 关键字` 会误杀自己**：当前这条命令的命令行里也含有那个关键字，SSH 会话和 `wsl -e bash -c` 都会中招。改用 `pkill -x 进程名`，或者先用 `ps` 查 PID 再杀。
16. **设备上的限制**：
    - 不要用 `set -u`，会和 `jshn.sh` 冲突；
    - 没有 `jq`、`python`、`lua`、`sftp`、`base64`；
    - 通过 dropbear 的 `exec_command` 传大段 heredoc 会被截断；
    - `arecord` 会报设备被占用；
    - `reboot` 不可靠。

## 附录 B：给其他 agent 的任务书（可直接复制）

```
任务：把 LX06 补丁镜像里 /etc/shadow 首行 root 的哈希换成新口令，输出一个可以写入 system0 的新镜像。
除这一处外，什么都不改。

输入
- 基线：{WORKDIR}/images/LX06_1.88.221_patched.squashfs
  SHA256 必须等于 e07f7389656bbaf52e52bb763ec317ad80f264e77919bbf1d5a3648bff38b288，不一致就停止。
  下载地址：https://github.com/idootop/open-xiaoai/releases
- 新口令：{NEW_ROOT_PASSWORD}（只用来生成哈希，不要写进任何文件或日志）

环境
- 使用 WSL2 Ubuntu，以 root 身份，在 Linux 目录（不是 /mnt/*）里操作。
- 用 apt 安装 squashfs-tools 和 openssl。
- 如果 mksquashfs 与原镜像不兼容，改用仓库 packages/client-patch/Dockerfile 搭建的环境。

步骤
1. 运行 unsquashfs -s，按输出逐项确定 mksquashfs 参数（-comp、-b、-always-use-fragments、
   -no-xattrs、-no-exports、-all-root），不要用默认值代替。
2. 解包两份，分别作为 orig 和 rootfs。确认基线已经包含以下内容，缺任何一项就停止：
   - rc.local 里的 /data/init.sh 那一行
   - /bin/ota 的 download_upgrade 直接 return 1
   - pam_unix 已启用
   - dropbear 无条件自启
3. 执行 HASH=$(openssl passwd -1 -salt open-xiaoai "$PW")，再执行
   sed -i "1s|^root:[^:]*:|root:${HASH}:|" rootfs/etc/shadow。
   确认首行等于 root:$HASH:18128:0:99999:7:::，并且文件里没有 CR。
4. 用 mksquashfs 打包：-noappend 加上第 1 步确定的全部参数。
5. 复核：
   - 新镜像的超级块属性与基线一致；
   - 字节数小于 41,943,040；
   - 解包后逐文件计算 sha256 与 orig 对比，只允许 ./etc/shadow 不同；
   - unsquashfs -lls 清单去掉日期列后与基线完全一致。

交付
- 新镜像
- 两个镜像的字节数和 SHA256
- 变更摘要：改了哪个文件、哪一行（哈希可以打码）

禁止
- 改 boot_part
- 碰 boot0、boot1、system1
- 删除 /data 下的任何内容
- 恢复 OTA
- 增加或删除文件
- 更换压缩算法
- 把明文口令写进镜像或日志
```

## 附录 C：来源

| 项目 | 位置 |
|---|---|
| 项目主页 | https://github.com/idootop/open-xiaoai |
| 发布页 | https://github.com/idootop/open-xiaoai/releases |
| 补丁 | 仓库 `packages/client-patch/patches/`（01-ssh / 02-login / 03-ota / 04-start，以及 `LX06/` 下的机型补丁） |
| 打补丁 / 打包脚本 | 仓库 `packages/client-patch/src/patch.sh`、`src/squashfs.sh` |
| 构建环境 | 仓库 `packages/client-patch/Dockerfile` |
| WSL 安装 | https://learn.microsoft.com/windows/wsl/install |

设备侧关键路径：

```
/etc/shadow              root 口令哈希（只读）
/etc/init.d/dropbear     SSH 启动脚本
/etc/rc.local            自启入口（含 /data/init.sh 那一行）
/data/etc/dropbear/      SSH 主机密钥（每台设备首次启动时生成）
/bin/ota                 升级程序（已禁用）
/dev/mtd4                system0 分区
```


---

> 作者: [0x5c0f](https://tools.0x5c0f.cc)  
> URL: https://blog.0x5c0f.cc/posts/other/%E5%B0%8F%E7%88%B1%E9%9F%B3%E7%AE%B1-pro-lx06-%E5%BC%80%E5%90%AFssh/  

