# celrpi-creator

Creating CentOS Stream 10 Userland OS Image for Raspberry Pi 4 and 5.

## Examples

### Execution Environment

- CentOS Stream 10 (x86_64)
- Environment constructed with standard partition configuration
- podman installed

#### Change SELinux to Permissive

```
setenforce 0
```

#### Execute qemu-user-static

```
podman run --rm --privileged docker.io/tonistiigi/binfmt --install arm64
```

#### Build celrpi-creator

```
podman build -t celrpi-creator:el10 container/
```

#### Build the CentOS Stream 10 Userland OS Image

```
mkdir release
podman run --privileged --rm -it \
-v /lib/modules:/lib/modules:ro \
-v /dev:/dev \
-v $PWD/release:/release \
-v $PWD/kickstart:/BUILDDIR/kickstart \
-t celrpi-creator:el10 \
celrpi-creator --config kickstart/csu10rpi-minimal-ks.cfg --name CentOS-Stream-10-Userland-rpi-minimal
```

