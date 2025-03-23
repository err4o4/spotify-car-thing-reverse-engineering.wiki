
Based on notes-superbird

Get buildroot 2024.02.4

    git clone https://github.com/buildroot/buildroot.git
    cd buildroot
    git checkout 2024.02.4
    cd ../
Get kernel 6.6.43 tarball

    wget https://github.com/alexcaoys/linux-superbird-6.6.y/archive/refs/tags/6.6.43_20240801.tar.gz

Get notes-superbird

    git clone https://github.com/alexcaoys/notes-superbird.git
    cp notes-superbird/buildroot/config_buildroot_sway_overskride buildroot/.config
    cd buildroot

Edit buildroot .config 

    nano buildroot/.config

Comment out `overskride` (bluetooth UI) and all requred libs for that. `bluetoothctl` is much simplier and reliable

    # BR2_PACKAGE_OVERSKRIDE=y
    # BR2_PACKAGE_LIBGTK4=y
    # BR2_PACKAGE_LIBGTK4_WAYLAND=y
    # BR2_PACKAGE_LIBADWAITA=y
    # BR2_PACKAGE_GRAPHENE=y

Add correct paths for rootfs overlay, kernel tarball and kernel config

    BR2_ROOTFS_OVERLAY="../notes-superbird/buildroot/rootfs_overlay"
    BR2_LINUX_KERNEL_CUSTOM_TARBALL_LOCATION="file:///$(realpath ../6.6.43_20240801.tar.gz)"
    BR2_LINUX_KERNEL_CUSTOM_CONFIG_FILE="../notes-superbird/config_linux_20240729"


Save config, run `make menuconfig` and exit with save. It should correctly update .config



Manually apply patch for sway
Edit package/sway/Config.in

    nano package/sway/Config.in

Before

    config BR2_PACKAGE_SWAY
    	bool "sway"
    	depends on BR2_PACKAGE_SYSTEMD # is required by the sd-bus provider
    	depends on !BR2_STATIC_LIBS # wlroots
    	depends on BR2_TOOLCHAIN_HAS_THREADS # pango, wlroots
    	depends on BR2_PACKAGE_HAS_LIBEGL # wlroots
    	...

After

    config BR2_PACKAGE_SWAY
    	bool "sway"
    	depends on !BR2_STATIC_LIBS # wlroots
    	depends on BR2_TOOLCHAIN_HAS_THREADS # pango, wlroots
    	depends on BR2_PACKAGE_HAS_LIBEGL # wlroots
    	...

Remove

    if BR2_PACKAGE_SWAY_SWAYBAR
    
    config BR2_PACKAGE_SWAY_SWAYBAR_TRAY
    	bool "swaybar tray"
    	help
    	  Enable support for swaybar tray
    
    endif # BR2_PACKAGE_SWAY_SWAYBAR

Before 

    comment "sway needs systemd, udev, EGL w/ Wayland backend and OpenGL ES support"
    	depends on !BR2_PACKAGE_SYSTEMD || \
    		!BR2_PACKAGE_HAS_UDEV || \
    		!BR2_PACKAGE_HAS_LIBEGL || \
    		!BR2_PACKAGE_HAS_LIBEGL_WAYLAND || \
    		!BR2_PACKAGE_HAS_LIBGLES

After

    comment "sway needs udev, EGL w/ Wayland backend and OpenGL ES support"
    	depends on !BR2_PACKAGE_HAS_UDEV || \
    		!BR2_PACKAGE_HAS_LIBEGL || \
    		!BR2_PACKAGE_HAS_LIBEGL_WAYLAND || \
    		!BR2_PACKAGE_HAS_LIBGLES

Edit package/sway/sway.mk

    nano package/sway/sway.mk
Before

    SWAY_DEPENDENCIES = systemd host-pkgconf wlroots json-c pcre cairo pango
    SWAY_CONF_OPTS = \
    	-Dwerror=false \
    	-Dzsh-completions=false \
    	-Dfish-completions=false \
    	-Dman-pages=disabled \
    	-Dsd-bus-provider=libsystemd

After

    SWAY_DEPENDENCIES = host-pkgconf wlroots json-c pcre cairo pango
    SWAY_CONF_OPTS = \
    	-Dwerror=false \
    	-Dzsh-completions=false \
    	-Dfish-completions=false \
    	-Dman-pages=disabled

Before

    ifeq ($(BR2_PACKAGE_SWAY_SWAYBAR_TRAY),y)
    SWAY_CONF_OPTS += -Dtray=enabled
    else
    SWAY_CONF_OPTS += -Dtray=disabled
    endif

After

    ifeq ($(BR2_PACKAGE_SYSTEMD),y)
    SWAY_DEPENDENCIES += systemd
    SWAY_CONF_OPTS += -Dtray=enabled -Dsd-bus-provider=libsystemd
    else
    SWAY_CONF_OPTS += -Dtray=disabled
    endif

Make build 

    make -j`nproc`
