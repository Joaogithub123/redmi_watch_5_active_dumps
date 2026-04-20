The 8MB .bin file contains the apps and resources of the watch, while the 16MB file is for the firmware. The chip models are: Puya PY25Q128HA (16MB) and PY25Q64HA (8MB). If you want to modify the watch, you can change apps and more using these files. I created this repo for people who bricked their watches and don't have a backup. I used a CH341A programmer and desoldered the chips from the board to get these clean dumps
WARNING:these chips have a layer of protection,if you want to flash in these chips, you can use flashrom on linux, so it can bypass the layer of protection and write what you need
To flash: sudo flashrom -p ch341a_spi -c "SFDP-capable chip" -w your_backup.bin
To erase: sudo flashrom -p ch341a_spi -c "SFDP-capable chip" -E
