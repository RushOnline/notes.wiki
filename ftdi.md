```bash
# Old method
modprobe ftdi_sio vendor=0x192a product=0x0603

# New method
modprobe ftdi_sio
echo 192a 0603 > /sys/bus/usb-serial/drivers/ftdi_sio/new_id
```