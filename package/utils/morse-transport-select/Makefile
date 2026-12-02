#
# Copyright 2025 Morse Micro
#
# This is free software, licensed under the GNU General Public License v2.
#

include $(TOPDIR)/rules.mk

PKG_NAME:=morse-transport-select
PKG_VERSION:=1.0
PKG_RELEASE:=1

PKG_LICENSE:=GPL-2.0
PKG_MAINTAINER:=Morse Micro <info@morsemicro.com>

include $(INCLUDE_DIR)/package.mk

define Package/morse-transport-select
  SECTION:=utils
  CATEGORY:=Utilities
  TITLE:=Morse Micro WM8108 SPI/USB transport selection
  DEPENDS:=+kmod-morse
endef

define Package/morse-transport-select/description
  Selects the host transport for a WM8108 module that exposes both SPI and
  USB interfaces. USB is preferred whenever a module is present on the USB
  bus; otherwise the SPI interface is bound. The decision is enforced through
  the SPI device driver_override so that it survives Morse module reloads.
endef

define Build/Compile
endef

define Package/morse-transport-select/install
	$(INSTALL_DIR) $(1)/lib/preinit
	$(INSTALL_BIN) ./files/lib/preinit/85_morse_transport_select $(1)/lib/preinit/

	$(INSTALL_DIR) $(1)/etc/init.d
	$(INSTALL_BIN) ./files/etc/init.d/morse-transport-select $(1)/etc/init.d/
endef

$(eval $(call BuildPackage,morse-transport-select))
