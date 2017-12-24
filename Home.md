Welcome to the 2018-robot-code wiki!

[documentation sheet 01](docs/picon-doc01.pdf "doc1")

[documentation sheet 02](docs/picon-doc02.pdf "doc2")

[documentation sheet 03](docs/picon-doc03.pdf "doc3")

[documentation sheet 04](docs/picon-doc04.pdf "doc4")

[documentation sheet 05](docs/picon-doc05.pdf "doc5")

[documentation sheet 06](docs/picon-doc06.pdf "doc6")

[documentation sheet 07](docs/picon-doc07.pdf "doc7")

[documentation sheet 08](docs/picon-doc08.pdf "doc8")



Notes for setting up the Picon Zero and i2c on the Raspberry Pi Zero W.

```
sudo apt-get upgrade
sudo apt-get install python-smbus python3-smbus python-dev python3-dev
sudo nano /boot/config.txt <= add `dtparam=i2c1=on` and `dtparam=i2c_arm=on`
sudo nano /boot/cmdline.txt <= add `bcm2708.vc_i2c_override=1 `
sudo nano /etc/modules-load.d/modules.conf (could be raspberrypi.conf) <= add `i2c-bcm2708 (newline) i2c-dev`
sudo apt-get install i2c-tools
i2cdetect -y 1 (picon zero should show up as 22)
```
^^ these instructions are for a pi 2, I need to clean them up for the Pi Zero W