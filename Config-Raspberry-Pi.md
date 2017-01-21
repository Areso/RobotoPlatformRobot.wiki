sudo nano /etc/modules<br>
  add lines, 2835 for 1st gen, 2836 for 2nd gen, 2837 for 3rd gen in first line:<br>
snd-bcm2837<br>
i2c-bcm2708<br>
i2c-dev<br>
<br>
sudo nano /etc/modprobe.d/raspi-blacklist.conf<br>
  comment with # both lines (if there are here)<br>
<br>
sudo nano /boot/config.txt, <br>
  uncomment or add following lines<br>
dtparam=i2c_arm=on<br>
dtparam=i2s=on<br>
dtparam=spi=on<br>

