Welcome to the GPU wiki!<p>
关于GPU服务器的恢复过程记录<p>
因为机房停电，GPU集群有一台机器关闭后再启动执行nvidia-smi时报错。提示无法找到驱动程序。重装驱动程序时提示kernel.su无法找到。加了dkms参数后提示无法加载nvidia-krs错误。GPU集群每个节点有2块GPU，Nvidia qutro 2000和GTX1080。主板没有集成显卡。<p>
解决过程如下：<p>
1.拔掉qutro，仅留GTX1080。<p>
2.关闭UEFI启动模式，这一步至关重要。我猜因为已经安装了GPU，所以启动时只有F12选项。按F12以后出现选项，选最后一个修改UEFI模式选项。一路关闭yes就可以了。<p>
3.恢复xserver，我用的lightdm以及xfce4桌面。<p>
4.安装qutro那块显卡。<p>
5.apt install nvidia-390<p>
完成。<p>
禁用nouveau：<p>
向/etc/modprobe.d/blacklist.conf里添加blacklist nouveau这一行内容。如果不起作用，那么修改以下文件。<p>
mv /lib/modules/4.10.0-28-generic/kernel/drivers/gpu/drm/nouveau/nouveau.ko /lib/modules/4.10.0-28-generic/kernel/drivers/gpu/drm/nouveau/nouveau.ko.bak<p>
mv /lib/modules/4.13.0-37-generic/kernel/drivers/gpu/drm/nouveau/nouveau.ko /lib/modules/4.13.0-37-generic/kernel/drivers/gpu/drm/nouveau/nouveau.ko.bak<p>
4.10.0-28-generic是uname -r的结果。<p>
这次恢复过程run那个NVIDIA_***.run那个驱动文件一直不能成功。用apt install nvidia-XXX可以安装成功。<p>
