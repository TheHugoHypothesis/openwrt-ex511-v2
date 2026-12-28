# Kuncy7 integration and owner upgrade — 27 December 2026

Merged c3po-tag-8021q through
[49e4a70650](https://github.com/kuncy7/openwrt-nss-edma/commit/49e4a706509decd617173cc34920e881792ba66e)
(OpenWrt main as of 21 December), 2,153 commits after the previous base.
Linux 6.18.55 to 6.18.68. Feeds are re-pinned in `feeds.conf.default`.

## Adaptations

- Kept the guarded slot1 upgrade handler next to upstream's new board handlers.
- Accepted upstream's removal of `09_mount_misc_ro`; the factory-data test now
  checks `09_mount_tp_data`.
- Kept the EX511 bound-Realtek DSA test case.
- Adapted the MAC provisioning test to upstream's `board_wlan()` helper.

## Build and offline checks

Image revision `r0+40096-922660b1b0`, profile `tplink_ex511-v2-slot1-env`,
built in an Ubuntu 24.04 container with `luci-ssl` added to the config seed and
a private BDF overlay. Slot1 upgrade, boot policy, factory data, MAC
provisioning, calibration, NSS build and image checks passed. The image is not
published because it contains the private BDF.

## Owner hardware result

Upgraded from `r0+37938-ff5b0529bb8` with `sysupgrade --no-provisioning`
(without `-c`, so the old `/etc/apk/world` was not carried over). The one-shot
`ex511_trial` was armed from the running env-control system with `fw_setenv`,
without going through stock. The new system booted, and durable
`tp_boot_idx=1` was then restored.

Verified shortly after boot: two writable partitions, PPPoE with IPv4 and IPv6,
both radios, NSS modules, sandboxed `pppd`, preserved settings, and unchanged
BOOTCONFIG, APPSBL, ART and stock rootfs.

Not verified: a reboot after restoring the durable default, a cold start,
`lan2` to `lan4`, long-term stability and throughput.
