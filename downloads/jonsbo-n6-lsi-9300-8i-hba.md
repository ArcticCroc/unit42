# Installing an LSI 9300-8i HBA in a Jonsbo N6 NAS

I fitted an LSI 9300-8i in Moon Base, my Jonsbo N6 NAS running HexOS on TrueNAS. Before fitting my permanent drives, I found very little information on whether SAS drives would physically fit in the N6 bays or work through the backplane. That’s why I tried a spare SAS drive alongside a SATA drive. I also wanted to see whether I could monitor the HBA temperature in Home Assistant with the case closed.

The controller detected both test drives, and the dashboard now shows its temperature. The part that took the most troubleshooting was getting StorCLI to read the card.

## Wiring the Jonsbo N6 backplane

The 9300-8i is a PCIe 3.0 x8 host bus adapter with two internal Mini-SAS HD (SFF-8643) connectors. Each connector carries four drive lanes. My card runs IT mode so TrueNAS can work with the individual drives when I set up the ZFS pool. [LSI SAS 9300-8i user guide](https://docs.broadcom.com/doc/12354877)

On my N6, each backplane bay has its own SATA-style data socket. I used a forward breakout cable with SFF-8643 at the HBA end and four 7-pin SATA-style plugs at the backplane end. Forward is the cable direction to look for when wiring from the HBA to those individual sockets. My two WD Green 240 GB boot SSDs currently occupy front bays 1 and 2 and connect to the motherboard over SATA. That leaves seven front bays available for storage. Once I find a suitable way to mount both SSDs inside the case, I’ll move them and free up those two front bays.

The backplane also needs its own power connections. Jonsbo recommends connecting all four inputs, two SATA power and two four-pin peripheral (Molex), with a separate PSU cable for each input. [Jonsbo N6 installation manual, section 13](https://www.jonsbo.com/Upfiles/down/N6%20Installation%20Manual.pdf#page=16)

## Testing one SAS and one SATA drive

I checked that TrueNAS could see the SAS controller with `lspci`, then tested the backplane with two spare 1 TB drives.

| Test drive | Interface | Result |
| --- | --- | --- |
| Seagate Constellation ES.3 | SAS | Detected through the HBA and N6 backplane |
| Seagate Barracuda 7200.12 | SATA | Detected through the HBA and N6 backplane |

Seeing both drives gave me enough confidence to move on to temperature monitoring. Full drive health, sustained read and write, and hot-swap testing are still to come.

## Getting a temperature reading in TrueNAS

StorCLI 007.2807 failed to detect my controller. Version 007.3205 found it and returned the temperature. I extracted the newer Debian package with `dpkg-deb -x` and ran the binary directly. My first extraction was under `/tmp`, which was mounted with `noexec` on this system. I moved the utility to a dataset and ran it from there.

```sh
sudo /mnt/HDDs/tools/storcli/storcli64 /c0 show temperature
```

StorCLI returned `Status = Success` and reported an ROC temperature of **63 °C**. That is the reading from the HBA controller chip. It was still showing 63 °C during a read test at roughly 125 MB/s. That gives me a baseline for this build. I’ll check it again with more drives doing sustained work and see what difference a fan aimed across the heatsink makes. Broadcom specifies a minimum airflow at a given inlet temperature, so I’m keeping that specification separate from the chip reading on my dashboard. [LSI SAS 9300-8i user guide, section 5.6](https://docs.broadcom.com/doc/12354877)

## Putting the HBA temperature on the Moon Base dashboard

Home Assistant uses a command-line sensor to connect to Moon Base over SSH with a dedicated account, a key and strict host-key checking. The account runs the StorCLI temperature query with `sudo -n` so it can complete unattended. The sensor takes the last field from the line containing `ROC temperature` and displays the number in degrees Celsius. The entity on my dashboard is `sensor.moon_base_hba_temperature`. [Home Assistant command-line integration](https://www.home-assistant.io/integrations/command_line/)

My next step is to test the four Toshiba 4 TB SAS drives I’ve bought for the permanent pool. I’ll also move StorCLI to the planned mirrored NVMe pool and verify the sensor works from its new path before taking the temporary HDD pool out of service.
