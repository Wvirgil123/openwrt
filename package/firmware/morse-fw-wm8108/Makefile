#
# Copyright 2025 Morse Micro
#
# This is free software, licensed under the GNU General Public License v2.
#
# The BCF binaries installed by this package are distributed by Quectel for
# the FGH200M module and are not part of this repository.
#

include $(TOPDIR)/rules.mk

PKG_NAME:=morse-fw-wm8108
PKG_VERSION:=1.0
PKG_RELEASE:=1

PKG_LICENSE:=Proprietary
PKG_MAINTAINER:=Morse Micro <info@morsemicro.com>

include $(INCLUDE_DIR)/package.mk

define Package/morse-fw-wm8108
  SECTION:=firmware
  CATEGORY:=Firmware
  TITLE:=Quectel FGH200M board configuration files for WM8108
  DEPENDS:=+morse-board-config
endef

define Package/morse-fw-wm8108/description
  Installs the Quectel FGH200M BCF files used by a WM8108 module.  The files
  are installed under their own names, and preinit points bcf_default.bin and
  bcf_boardtype_0205.bin at them, so morse-board-config keeps owning those
  paths and other boards are unaffected.
endef

# The binaries are supplied by Quectel and are not in the repository. Check
# them before anything is built, so a missing file fails here instead of at
# the end of a long image build.
define Build/Prepare
	@for f in bcf_default.bin bcf_boardtype_0205.bin; do \
		[ -f ./files/lib/firmware/morse/$$$$f ] || { \
			echo "ERROR: morse-fw-wm8108 needs the Quectel FGH200M BCF files:"; \
			echo "  files/lib/firmware/morse/bcf_default.bin"; \
			echo "  files/lib/firmware/morse/bcf_boardtype_0205.bin"; \
			exit 1; }; \
	done
endef

define Build/Compile
endef

define Package/morse-fw-wm8108/install
	@for f in bcf_default.bin bcf_boardtype_0205.bin; do \
		[ -f ./files/lib/firmware/morse/$$$$f ] || { \
			echo "ERROR: morse-fw-wm8108 needs the Quectel FGH200M BCF files:"; \
			echo "  files/lib/firmware/morse/bcf_default.bin"; \
			echo "  files/lib/firmware/morse/bcf_boardtype_0205.bin"; \
			exit 1; }; \
	done
	$(INSTALL_DIR) $(1)/lib/firmware/morse
	$(INSTALL_DATA) ./files/lib/firmware/morse/bcf_default.bin \
		$(1)/lib/firmware/morse/bcf_wm8108_default.bin
	$(INSTALL_DATA) ./files/lib/firmware/morse/bcf_boardtype_0205.bin \
		$(1)/lib/firmware/morse/bcf_wm8108_0205.bin

	$(INSTALL_DIR) $(1)/lib/preinit
	$(INSTALL_BIN) ./files/lib/preinit/81_morse_wm8108_bcf $(1)/lib/preinit/
endef

$(eval $(call BuildPackage,morse-fw-wm8108))
