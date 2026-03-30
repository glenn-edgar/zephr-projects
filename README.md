# zephr-projects

Zephyr RTOS projects targeting various boards and processors.

## Structure

```
boards/          Board-specific configs and overlays
libs/            Shared libraries
  chain-tree/    Chain tree behavior tree framework (C)
  s-expression/  S-expression behavior tree framework (C)
apps/            Applications combining libs + board targets
```

## Building

Requires an activated Zephyr workspace (e.g. `source ~/zephr/activate.sh`).

```bash
# Build hello_world for XIAO MG24
west build -p always -b xiao_mg24 apps/hello_world

# Build with board overlay from this repo
west build -p always -b xiao_mg24 apps/hello_world -- \
  -DDTC_OVERLAY_FILE=$(pwd)/boards/xiao_mg24/xiao_mg24.overlay \
  -DOVERLAY_CONFIG=$(pwd)/boards/xiao_mg24/xiao_mg24.conf

# Flash
west flash
```

## Requirements

- [Zephyr RTOS](https://docs.zephyrproject.org/) workspace with west
- Zephyr SDK with appropriate toolchain for your target board

## License

MIT
