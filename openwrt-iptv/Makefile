include $(TOPDIR)/rules.mk
PKG_NAME:=luci-app-iptvhelper
PKG_VERSION:=0.5.0
PKG_RELEASE:=3
PKG_LICENSE:=MIT
include $(INCLUDE_DIR)/package.mk
define Package/luci-app-iptvhelper
  SECTION:=luci
  PKGARCH:=all
  CATEGORY:=LuCI
  SUBMENU:=3. Applications
  TITLE:=Liaoning IPTV platform and publisher
  DEPENDS:=+luci-base +rpcd +uhttpd +python3-light +python3-openssl +python3-codecs +python3-sqlite3 +python3-urllib +python3-xml +openssl-util +ip-full +rtp2httpd
endef
define Package/luci-app-iptvhelper/conffiles
/etc/config/iptvhelper
endef
define Build/Prepare
	$(INSTALL_DIR) $(PKG_BUILD_DIR)
	python3 ./build.py
endef

define Build/Compile
endef

define Package/luci-app-iptvhelper/install
	$(CP) ./build/root/. $(1)/
endef
define Package/luci-app-iptvhelper/postinst
#!/bin/sh
[ -n "$$IPKG_INSTROOT" ] && exit 0
exec /usr/bin/python3 /usr/lib/iptvhelper-app/lifecycle.py install
endef

define Package/luci-app-iptvhelper/preinst
#!/bin/sh
[ -z "$$IPKG_INSTROOT" ] && [ "$$PKG_UPGRADE" = 1 ] || exit 0
if [ -f /usr/lib/iptvhelper-app/lifecycle.py ]; then
    exec /usr/bin/python3 /usr/lib/iptvhelper-app/lifecycle.py upgrade
fi
exec /etc/init.d/iptvhelper-app stop
endef

define Package/luci-app-iptvhelper/prerm
#!/bin/sh
[ -n "$$IPKG_INSTROOT" ] && exit 0
if [ "$$PKG_UPGRADE" = 1 ] || [ "$$1" = upgrade ]; then
    if [ -f /usr/lib/iptvhelper-app/lifecycle.py ]; then
        exec /usr/bin/python3 /usr/lib/iptvhelper-app/lifecycle.py upgrade
    fi
    exec /etc/init.d/iptvhelper-app stop
fi
exec /usr/bin/python3 /usr/lib/iptvhelper-app/lifecycle.py remove
endef

$(eval $(call BuildPackage,luci-app-iptvhelper))
