---
layout: default
parent: K1
title: Serial Console & Root
weight: 1
kofi: https://ko-fi.com/sparklerfish
---

# Kindle 1 Serial Console & Root

This section will cover how to get a console via the serial port, and how to obtain the root password.

## Materials

Other than the Kindle itself (duh), you will need some hardware to get the serial connection hooked up.

1. 3.3V USB to serial (UART) adapter
2. 20-pin 0.5mm pitch FFC ribbon cable
3. 20-pin 0.5mm socket to 2.54mm breakout board
4. 3 F-F dupont jumper wires
5. USB extension cable, if needed (easier than plugging the UART adapter directly into a USB port)

![The materials in 1-5 with numbers next to each piece](materials.png)

## Getting the Serial Console

1. Power off the Kindle.  Remove the back cover, then pry off the small white cover to the left of the battery.

   ![The back of the Kindle with the serial port cover popped off and circled in red](port.png)

2. Wire the adapter.

   The Kindle pinout is as follows:
    - 12: RX
    - 11: TX
    - 3/7/10: Ground
   
   Use jumper wires to connect the adapter pins to the breakout board corresponding to the Kindle pinout:
    - Adapter GND → pin 3 or 7 (I tried 10 but it resulted in a short and didn't work)
    - Adapter TXD → pin 11 (RX)
    - Adapter RXD → pin 12 (TX)

   If the adapter has adjustable voltage, ensure it is set to 3.3V.

   ![The UART adapter and wires configured as described](uart.png)
   ![The breakout board and wires configured as described](board.png)

3. Connect the ribbon cable to the Kindle and the breakout board by lifting the latch, inserting the cable pins-down, and closing the latch.

   ![The breakout board and Kindle serial port connected via the FFC](ffc.png)

4. Plug the adapter into your computer's USB port (using the extension cable, probably) and open a terminal.
   - Linux: `screen /dev/ttyUSB0 115200` or serial terminal of choice (I used `tio` -- `tio /dev/ttyUSB0`)
   - macOS: `screen /dev/cu.usbserial-* 115200`
   - Windows: PuTTY → Serial, 115200, Flow control "None"

5. Power on the Kindle.  You should see some boot logs, followed by "Welcome to Kindle" and a login prompt.

   ![Screenshot of console with boot logs and login prompt](kindle-console.png)

## Cracking the Root Password

Now that we have a console, we can pretty easily get root access thanks to Amazon oversights, which I leveraged to first crack it via brute force, and then eventually discovered the script in the firmware that sets it on first boot, and thus exposed the formula that determines what the password gets set to.

**tl;dr:** the password is generated via:

`cat /proc/usid | xargs | md5sum | awk '{ print "fiona" substr($1, 8, 4) }'`


For more details on how to brute-force, and how the password is initially set, read on!

### Brute-forcing the Password

There are several oversights that make it embarrassingly trivial to crack the K1's root password.

- The firmware ships with a `default` account with no password
- `/etc/shadow`, which contains the root password hash, is world-readable
- The root password follows the formula of `fiona`+4hex on a fast hash (MD5-crypt), which means we only have to try a maximum of 65536 possibilities

To crack it, follow these steps:

1. At the login prompt, log in as `default` user with empty password.
   ```
   kindle login: default
   Password:               <-- just press Enter (empty password)
   ```

2. The root hash is stored in `/etc/shadow` and is world-readable, so we can just `cat` it:
   ```
   [default@kindle /]$ cat /etc/shadow
   root:$1$$z6lfqTOx7QBm8c/wvCe3t.:10933:0:99999:7:::  <-- value will look something like this
   ``` 

   The part we are interested in is the `$1$$…` field (the segment after `root:` and before the next colon), which is an MD5-crypt hash with an empty salt.  In my example, this field is `$1$$z6lfqTOx7QBm8c/wvCe3t.`

3. Crack the password.  The format is 'fiona' followed by a 4-digit hex string.

    The examples shown below are using my hash from above, so replace with your own.

    **Python:**

    This will probably return pretty much instantaneously.

    ```python
    import crypt

    target = '$1$$z6lfqTOx7QBm8c/wvCe3t.'
    salt = '$1$$'

    for i in range(0x10000):
        candidate = 'fiona%04x' % i
        if crypt.crypt(candidate, salt) == target:
            print(candidate)  # -> fionab2ee
            break
    ```

    **`hashcat` equivalent:**

    This will probably take a few seconds, definitely under a minute.

    ```
    hashcat -m 500 -a 3 '$1$$z6lfqTOx7QBm8c/wvCe3t.' 'fiona?h?h?h?h'
    ```

### The Password Formula

The initial root password set at the factory is `fiona`.  However, that is changed on first boot by the init script `/etc/rc.d/rcS.d/S15rpinit` (ROT47-obfuscated).

Deobfuscating this script reveals the password formula: 'fiona' + md5 hash of the device's serial number.  It does the following:
  - computes the suffix from the serial number:
    `cat /proc/usid | xargs | md5sum | awk '{ print "fiona" substr($1, 8, 4) }'`
  - sets it as the root password:
    `echo fiona | passwd -x fionaXXXX`
  - zeroes and deletes itself:
    `dd if=/dev/zero of=$_SCRIPT … ; rm -f $_SCRIPT`

So, you can use this same process to deterministically calculate your device's root password.
