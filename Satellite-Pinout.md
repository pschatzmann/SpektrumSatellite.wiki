
<img width="441" height="225" alt="image" src="https://github.com/user-attachments/assets/cf172f52-2de4-412e-ac74-f8ff47dc4966" />

Pin | Color | Purpose
----|-------|------------------------
1   |Orange | 3.3VDC +/-5%, 20mA max
2   |Black  | GND
3   |Gray   | DATA

A Spektrum DSM satellite receiver (often called a Spektrum satellite) uses a very specific UART configuration:

## Serial settings

- Baud rate: 115200
- Data bits: 8
- Parity: None
- Stop bits: 1

```C++
Serial1.begin(115200, SERIAL_8N1);
```

## ESP32

Serial | RX Pin | TX Pin
-------|--------|--------
Serial1| GPIO9  | GPIO10
Serial2| GPIO16 | GPIO17

Maximum current per GPIO
Recommended (safe): ~12 mA per pin
Absolute maximum: ~40 mA per pin (DO NOT rely on this)
