include $(TOPDIR)/rules.mk

PKG_NAME:=nanomq
PKG_VERSION:=0.25.6
PKG_RELEASE:=1

PKG_SOURCE_PROTO:=git
PKG_SOURCE_URL:=https://github.com/emqx/nanomq.git
PKG_SOURCE_VERSION:=$(PKG_VERSION)
PKG_SOURCE_SUBDIR:=$(PKG_NAME)-$(PKG_VERSION)
PKG_SOURCE:=$(PKG_NAME)-$(PKG_VERSION).tar.gz
PKG_MIRROR_HASH:=skip

# NanoMQ依赖NanoNNG子模块,需要递归拉取
PKG_SOURCE_SUBMODULES:=nng

CMAKE_INSTALL:=1
PKG_BUILD_PARALLEL:=1

include $(INCLUDE_DIR)/package.mk
include $(INCLUDE_DIR)/cmake.mk

define Package/nanomq
  SECTION:=net
  CATEGORY:=Network
  TITLE:=NanoMQ MQTT Broker with WebSocket
  URL:=https://nanomq.io/
  DEPENDS:=+libpthread +librt +libatomic
endef

define Package/nanomq/description
  NanoMQ is a lightweight and blazing-fast MQTT broker for IoT edge,
  with built-in WebSocket support.
endef

# 只编broker核心+WebSocket,关掉用不上的(省体积)
CMAKE_OPTIONS += \
	-DBUILD_NANOMQ_CLI=OFF \
	-DBUILD_CLIENT=OFF \
	-DBUILD_QUIC_CLI=OFF \
	-DENABLE_RULE_ENGINE=OFF \
	-DENABLE_JWT=OFF \
	-DNNG_ENABLE_TLS=OFF \
	-DCMAKE_BUILD_TYPE=Release

define Package/nanomq/install
	$(INSTALL_DIR) $(1)/usr/bin
	$(INSTALL_BIN) $(PKG_INSTALL_DIR)/usr/local/bin/nanomq $(1)/usr/bin/nanomq
	$(INSTALL_DIR) $(1)/etc/nanomq
	$(INSTALL_CONF) $(PKG_BUILD_DIR)/etc/nanomq.conf $(1)/etc/nanomq/nanomq.conf
endef

$(eval $(call BuildPackage,nanomq))
