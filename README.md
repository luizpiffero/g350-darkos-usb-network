# Batlexp G350 + dArkOS — Internet over USB cable from a Windows PC

Guide by **Luiz Gustavo**.
Tested on: **Batlexp G350**, `dArkOS_G350_trixie_11172026` (one unit).

> ⚠️ **Use at your own risk.** Always back up the original DTB before replacing it.
> If the console doesn't boot, put the stock file back from a PC. No hardware risk.

## The problem

On the dArkOS G350 image, the USB OTG port never shows up on a PC as a network
device: the PC only charges the console. That's why USB gadget networking
(RNDIS/ECM) doesn't work.

**Cause:** in the Linux DTB (`rk3326-g350-linux.dtb`) the OTG PHY node is disabled.

## The fix (only 2 lines)

| Node | Property | Stock | Patched |
|---|---|---|---|
| `/syscon@ff2c0000/usb2-phy@100/otg-port` | `status` | `"disabled"` | `"okay"` |
| `/usb@ff300000` | `dr_mode` | `"otg"` | `"peripheral"` |

Nothing else in the file was changed.

### Different dArkOS version?

**Don't use my DTB.** Apply the same 2 changes to yours. On Linux (with `device-tree-compiler` installed):

```bash
fdtput -t s rk3326-g350-linux.dtb /usb@ff300000 dr_mode peripheral
fdtput -t s rk3326-g350-linux.dtb /syscon@ff2c0000/usb2-phy@100/otg-port status okay
```

## Repository contents

```
dtb/
  stock/rk3326-g350-linux.dtb               stock dArkOS file (backup / rollback)
  patched-peripheral/rk3326-g350-linux.dtb  patched: USB port in peripheral mode
  SHA256SUMS.txt                            checksums
tools/
  OTG Over Windows.sh                       USB network script (by raoni07, GPL-3.0)
```

Check the files on Windows (PowerShell): `Get-FileHash .\rk3326-g350-linux.dtb`

## 1. Apply the patched DTB (once, and again after dArkOS updates)

1. Power off the G350 and put the SD card in the PC.
2. Open the **BOOT** partition (the one with `Image`, `uInitrd`, `boot.ini`…).
3. **Back up** `rk3326-g350-linux.dtb`, then replace it with the one from `dtb/patched-peripheral/`.
   **Never touch `rg351mp-uboot.dtb`.**
4. Eject the card and power on the G350.

## 2. Install the script (once)

- Copy `tools/OTG Over Windows.sh` to the `tools` folder of the **EASYROMS** partition.
- Download it with the **Download raw file** button. Don't open/save it in Windows Notepad (that breaks the line endings).

## 3. Daily use

1. Connect the G350 **OTG port** to the PC with a **data** USB cable.
2. On the G350: **Start → Options → OTG Over Windows → Enable USB Network**.
3. On Windows: `Win + R` → `ncpa.cpl`
   - A new **Ethernet** adapter appears (*Remote NDIS based Internet Sharing*).
   - Right-click the adapter **with internet** (e.g. Wi-Fi) → **Properties** → **Sharing**.
   - Check **Allow other network users to connect…** and select that **Ethernet** adapter.
4. On the G350, in the script: **Check Status** → `IP 192.168.137.7` / `Internet: OK`.
5. Use it (Options → Update, PortMaster…).
6. When done: **Disable USB Network** → **Exit**, then unplug the cable.

## Troubleshooting

| Symptom | Fix |
|---|---|
| No internet after rebooting the PC | Uncheck and re-check Wi-Fi sharing, selecting the **Ethernet** adapter. |
| No new adapter on Windows | Make sure the patched DTB is still on the boot partition (updates may restore the stock one). Try another data cable / USB port. |
| G350 doesn't boot after swapping the DTB | Put the card in the PC and restore `dtb/stock/rk3326-g350-linux.dtb`. |

## Limitations

- With the patched DTB, the USB port works **only with a PC**. Wi-Fi dongles, flash
  drives and phones will **not** work. Restore the stock DTB to use accessories.
- Android USB tethering doesn't work on this dArkOS build (missing driver), even with the port in host mode.
- Don't enable the script's **Autostart**.
- The script starts SSH with the default `ark` / `ark` credentials. Change the password (`passwd`) if you ever use public Wi-Fi.

## Credits

- Guide, G350 diagnosis and DTB patch: **Luiz Gustavo**
- Script: [raoni07/OTG-Over-Windows](https://github.com/raoni07/OTG-Over-Windows) (GPL-3.0),
  based on SSH-over-OTG-for-ArkOS by carrothu-cn
- DTB approach: R36S community posts on r/R36S (OTG / USB gadget fixes)
- dArkOS: [christianhaitian/dArkOS](https://github.com/christianhaitian/dArkOS)

## License

`tools/OTG Over Windows.sh` is licensed under **GPL-3.0** by its authors (see link above).
The DTB files are derived from dArkOS. This guide is shared under GPL-3.0 as well.
