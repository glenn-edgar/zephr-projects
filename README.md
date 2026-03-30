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

## Requirements

- [Zephyr RTOS](https://docs.zephyrproject.org/) workspace with west
- Zephyr SDK with appropriate toolchain for your target board

## License

MIT
