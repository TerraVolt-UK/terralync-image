# TerraLync OS Image

Pre-built Raspberry Pi OS images with TerraLync dashboard pre-installed.

## Download

Download the latest OS image from the [Releases](https://github.com/TerraVolt-UK/terralync-image/releases) page.

## Flashing Instructions

### Windows
1. Download [Raspberry Pi Imager](https://www.raspberrypi.com/software/)
2. Insert SD card into your computer
3. Open Raspberry Pi Imager
4. Click "Use custom image" and select the downloaded `.img` file
5. Select your SD card
6. Click "Write"

### macOS/Linux
```bash
# Find your SD card device (e.g., /dev/sdX or /dev/diskX)
sudo dd if=terralync-os-v1.0.0.img of=/dev/sdX bs=4M status=progress
sudo sync
```

## First Boot

1. Insert the flashed SD card into your Raspberry Pi
2. Connect Pi to your network (ethernet or configure WiFi via the `wifi-setup` AP)
3. Power on the Pi
4. Wait 2-3 minutes for first boot
5. Access TerraLync at `http://terralync.local` or your Pi's IP address

## WiFi Setup (if not using ethernet)

On first boot, the Pi creates a WiFi access point:
- **SSID**: `TerraLync-Setup`
- **Password**: `terralync123`

Connect to this AP, then navigate to `http://192.168.4.1` to configure your home WiFi.

## Updates

TerraLync updates automatically from the private repository. No manual intervention required.

## Support

For issues with the TerraLync dashboard, please contact TerraVolt UK support.

## Version History

- **v1.0.0** (2024-04-09): Initial release with TerraLync 1.0.0
  - Multi-inverter dashboard
  - Scheduler with charge/discharge slots
  - Historian with data export
  - OTA update system
