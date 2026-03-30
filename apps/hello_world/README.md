# Hello World

Minimal Zephyr application that prints the board name over the console UART.

## Build

```bash
source ~/zephr/activate.sh
cd ~/zephr-projects
west build -p always -b xiao_mg24 apps/hello_world
```

## Flash and Monitor

```bash
west flash
screen /dev/ttyACM0 115200
```

Expected output: `Hello World! xiao_mg24/efr32mg24b220f1536im48`
