
### 1. 虚拟机生命周期、状态与控制台

* **查看虚拟机列表与状态**
* `virsh list --all`：列出所有虚拟机（`running` 运行中、`shut off` 已关机、`paused` 暂停），加 `--uuid` 可同时显示 UUID。
* `virsh dominfo <vm>`：查看虚拟机名称、UUID、OS 类型、CPU 核数、内存大小、状态及是否开启开机自启（`Autostart`）。
* `virsh domstate <vm>`：仅输出当前状态（如 `running`、`shut off`），适合在脚本中做状态判断。


* **启动、关机与重启**
* `virsh start <vm>`：启动已关机虚拟机（若配置了 ISO 且启动项包含 `cdrom`，会按启动顺序引导）。
* `virsh shutdown <vm>`：发送 ACPI 关机信号，让系统正常卸载文件系统并关机；若虚拟机内安装了 `qemu-guest-agent`，响应通常更可靠。
* `virsh destroy <vm>`：直接断开虚拟机电源（等同拔电源线），仅在系统卡死、无响应或 `shutdown` 长时间无效时使用。
* `virsh reboot <vm>`：重启虚拟机（优先走系统正常重启流程，卡死时可先 `destroy` 再 `start`）。
* `virsh autostart <vm>` / `virsh autostart --disable <vm>`：开启或取消宿主机开机时自动启动该虚拟机。


* **串口控制台与连接退出**
* `virsh console <vm>`：连接虚拟机串口控制台，适合排查无图形界面或网络未通时的系统启动问题；通常按 `Ctrl + ]` 退出回到宿主机终端。



### 2. XML 配置编辑、定义与清理（含删磁盘参数）

* **在线编辑与导入导出**
* `virsh edit <vm>`：打开当前虚拟机的 XML 定义，保存退出时 `libvirt` 会自动校验 XML 格式。多数设备/启动项修改需要**完全关机后再 `virsh start**` 才会生效；运行中执行 `edit` 不会自动热插拔硬件。
* `virsh dumpxml <vm> > /root/<vm>.xml`：导出完整 XML 配置用于备份或迁移到另一台 KVM 宿主机（注意核对磁盘路径、桥接网卡名称、MAC 地址与 UUID 是否冲突）。
* `virsh define /root/<vm>.xml`：根据 XML 文件注册或更新虚拟机配置。


* **取消定义与删除关联磁盘镜像**
* `virsh undefine <vm>`：仅删除虚拟机 XML 配置定义，**默认不会删除磁盘镜像文件**（如 `.qcow2` / `.img`）。
* `virsh undefine <vm> --storage vda`：取消定义虚拟机并同时删除指定的磁盘/存储卷（多个磁盘可用逗号分隔，如 `--storage vda,vdb`）。
* `virsh undefine <vm> --remove-all-storage`：取消定义虚拟机并删除所有关联的存储卷/磁盘镜像（仅删除虚拟机配置里关联的存储，不会顺带删除挂载在光驱上的 ISO 镜像文件）。
* 若虚拟机带有快照，通常需要先删除快照或加上 `--snapshots-metadata`（必要时可先用 `virsh domblklist <vm>` 核对磁盘路径与目标名）。



### 3. 磁盘与 ISO 光盘管理（区分 `--live` 与 `--config`）

* **参数含义**
* `--live`：作用于当前正在运行的虚拟机，立即生效，但重启后会恢复原配置。
* `--config`：写入持久 XML 配置，下次启动时生效。
* 多数情况下希望“当前立刻生效且重启后也保留”，可同时带上 `--live --config`（前提是设备/驱动支持在线变更）。


* **常用命令**
* `virsh domblklist <vm>`：查看磁盘与光驱的目标设备名（如 `vda`、`sda`）及当前绑定的镜像路径。
* `virsh domblkinfo <vm> <dev>`：查看指定磁盘/光驱的容量、已分配大小等块信息。
* `virsh change-media <vm> <dev> /path/to/file.iso --insert --live --config`：向已有光驱设备插入或替换 ISO。
* `virsh change-media <vm> <dev> --eject --live --config`：弹出光驱中的 ISO。
* `virsh attach-disk <vm> /path/to/file.iso <dev> --type cdrom --mode readonly --live --config`：为没有光驱设备的虚拟机挂载只读光驱（`<dev>` 需避开已有设备名，如 `sda` 或 `sdb`）。



### 4. 虚拟网络与网卡检查

* `virsh net-list --all`：查看 `libvirt` 管理的虚拟网络（如 `default`）是否处于 `active` 状态及是否开机自启。
* `virsh domiflist <vm>`：查看虚拟机网卡接口名称、类型（如 `network` 或 `bridge`）、源名称（如网桥名或虚拟网络名）、型号（如 `virtio`）和 MAC 地址。
* `virsh domifaddr <vm>`：查询虚拟机网卡 IP 地址（依赖虚拟机内运行 `qemu-guest-agent` 或 `libvirt` DHCP 租约信息；静态 IP 或旁路由环境下有时为空，直接登录虚拟机看 `ip a` 更准）。

### 5. 快照管理（以 QCOW2 等支持快照的镜像为例）

* `virsh snapshot-create-as <vm> <snap_name> --description "说明"`：在变更系统或升级前创建快照。
* `virsh snapshot-list <vm>`：列出该虚拟机的所有快照名称、创建时间与状态。
* `virsh snapshot-revert <vm> <snap_name>`：将虚拟机回滚到指定快照状态。
* `virsh snapshot-delete <vm> <snap_name>`：删除不再需要的快照，释放链式镜像占用。

### 6. 宿主机服务状态与故障排查命令

* `systemctl status libvirtd`（部分新版本发行版为 `virtqemud` / `libvirt-guests`）：确认宿主机虚拟化守护进程是否正常运行。
* `journalctl -u libvirtd -n 50 --no-pager`（或对应 `virtqemud` 服务）：查看启动失败、权限不足（如 ISO/镜像文件权限问题）或设备挂载报错日志。