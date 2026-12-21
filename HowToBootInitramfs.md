# RAM-Booting Custom Linux 7.3.10 on KAON AR2140

Booting from RAM via Broadcom CFE lets you test custom kernels and Device Trees safely without modifying or erasing the router's NAND flash.

## Prerequisites
* **Serial Console:** 3.3V TTL UART connected to the 5-pin board header (`VCC - GND - TX - RX - GND` from left to right with LEDs on top) at **115200 baud, 8N1**.
* **Network Setup:** PC Ethernet connected to an AR2140 LAN port with a static IP of `192.168.1.100` (subnet `255.255.255.0`).
* **Files in TFTP Folder:**
  * `zImage` (compiled ARMv7 Linux kernel with embedded initramfs)
  * `ar2140-mainline.dtb` (or `ar2140-live.dtb`)

## 1. Start TFTP Server (Windows PowerShell)
Install `tftpy` once if needed (`py -m pip install tftpy`), then run the TFTP server from the folder containing your `zImage` and `.dtb` files:

```powershell
py -c "from tftpy import TftpServer; TftpServer('.').listen('192.168.1.100', 69)"
```

## 2. Boot from CFE Serial Console
Power on the router and press a key within 1 second to interrupt autoboot and reach the `CFE>` prompt, then run:

```text
loadb n 0x01000000 192.168.1.100:zImage
ldt 192.168.1.100:ar2140-mainline.dtb
ba r "mem=512M console=ttyAMA0,115200 earlyprintk rdinit=/init"
go 0x01000000
```

> **Note:** `ldt` may return status `-1` even when the DTB transfers and loads properly—proceed directly to `ba` and `go`. Use `0x01000000` (16 MB) as the load address so larger kernels with embedded initramfs do not overlap with the DTB in RAM.
