
# Setting up SPDK
Setting up SPDK is doable. Do:
1. clone the SPDK repo
2. checkout to a stable version
3. follow https://spdk.io/doc/getting_started.html. It boils down to calling a script that installs all dependencies, a configure script and a make script in order.

Afterwards it is supposed to work. You can test by calling a default program that is built with SPDK.
For example `./spdk/build/examples/nvme/identify` (path might have changed, but look for an identify binary).
This should list all available NVMe devices and some general stats similar to NVMe-Cli.

There is one major challenge with using SPDK. The device you want to use, should be used in user-space. This means the kernel must unbind it.
SPDK can do this manually, but by default it unbinds ALL NVMe devices. This is generally not what you want. Therefore, explicitly specify what devices you want to use. This is not done with names like "nvme0", but with ids of the device. Remember, we are moving away from Linux, naming as well. The trid of a device can easily be retrieved with:
```bash
trid=`ls -l /sys/block/$dev/device/device | awk '{split($11,dev,"/"); print dev[4]}'`
```
$dev should be the device name, for example, nvme0.
Then you can bind with:
```bash
export PCI_ALLOWED=$trid
./spdk/scripts/setup.sh
```
The devices can be unbinded with:
```bash
./spdk/scripts/setup.sh reset
```

# Setting up fio for SPDK
Fio is an essential tool for benchmarking I/O. Fio does not come with SPDK by default and requires a plugin with SPDK itself. We have seen machines crash that use the plugin, therefore, always run within a VM. To install fio with SPDK a number of step are needed:
1. Be sure that SPDK itself is cloned recursively. There should be a DPDK directory within SPDK.
2. Clone [fio](https://github.com/axboe/fio) anywhere.
3. cd into fio directory and call `/.configure`
4. call `make -j $nprocs` in fio directory
5. (optional) install globally. Only do this when you want to use this fio version anywhere. Do this with `sudo make install`.
6. cd back to SPDK dir
7. Call `/configure` like usual, but now with an extra flag: `--with-fio=<absolute path to earlier installed fio repo>`. Do not use a relative path. This can break.
8. Call `make -j $nprocs`.

Now verify if it works. It is not enough to simply call fio to use the plugin. You need to preload it. This can be done with:
```bash
sudo LD_LIBRARY_PATH=<SPDK_DIR>/build/lib LD_PRELOAD=<SPDK_DIR>/build/fio/spdk_nvme fio
```
There should now be a `SPDK` in your listed storage engines. Try `--enghelp=spdk` as arg to fio.