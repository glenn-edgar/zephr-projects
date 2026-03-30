# XIAO MG24 Board Overlays

Project-specific devicetree and Kconfig overrides for the Seeed XIAO MG24.

The upstream board definition lives in the Zephyr tree at `zephyr/boards/seeed/xiao_mg24/`.

## Files

- `xiao_mg24.overlay` — Devicetree overlay for custom peripheral configuration
- `xiao_mg24.conf` — Kconfig overrides applied on top of the board defconfig

## Usage

Pass the overlays when building an app:

```bash
west build -p always -b xiao_mg24 apps/<app> -- \
  -DDTC_OVERLAY_FILE=$(pwd)/boards/xiao_mg24/xiao_mg24.overlay \
  -DOVERLAY_CONFIG=$(pwd)/boards/xiao_mg24/xiao_mg24.conf
```

## Board Specs

| Feature | Value |
|---------|-------|
| SoC | Silicon Labs EFR32MG24 (Cortex-M33, 78 MHz) |
| RAM | 256 KB |
| Flash | 1536 KB |
| Console | USART0 via USB-C bridge |
| Wireless | BLE 5.3, 802.15.4 (Thread/Zigbee/Matter) |
