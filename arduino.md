## Arduino Pro Mini

### UART autodetection

Clone this repo, install follow scripts in /usr/local/bin folder:

```bash
sudo install -m 0755 scripts/* /usr/local/bin
```

NOTE: check /usr/local/bin is in you PATH.

### Connect to CP2104 USB to UART Bridge Controller

| Pro Mini | CP2104 |
|----------|--------|
| GND      | GND    |
| RX       | TX     |
| TX       | RX     |
| 5V       | VCC    |
| DTR      | GRN    |