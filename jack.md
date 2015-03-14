jackd CAN run duplex on Digitex GNX4:

```
jackd -d alsa -P hw:GNX4,0 -C hw:GNX4,1 -r 44100
```