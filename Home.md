# CNC build notes

## 3.3v -> 5v shifters
- http://www.ti.com/product/SN74LV4T125
- https://www.adafruit.com/product/735
- https://codeandlife.com/2012/04/06/level-shifting-101/
- http://www.hobbytronics.co.uk/mosfet-voltage-level-converter
- https://www.amazon.co.uk/dp/B07DK6QGHG/ YF08E
- https://www.ti.com/store/ti/en/p/product/?p=CD4504BE (good)

# Provisional Part list

- Arduino Due https://www.amazon.co.uk/dp/B019SXN9WA/
- g2core https://github.com/synthetos/g2
- Custom Shield TBD
- 4x TB6600 standalone https://www.amazon.co.uk/dp/B07QH68B9Q/
- 4x NEMA23 2.8A https://www.amazon.co.uk/dp/B01N232M45/ 1.26NM
- WorkBee Mechanical frame screw driven 500x750 https://www.aliexpress.com/item/32910234018.html
- Makita RT0701C + mount TBD https://www.amazon.co.uk/Makita-RT0700CX4-240-Router-Trimmer/
- Schmitt trigger/inverter 3.3v for debouncing https://www.nexperia.com/products/analog-logic-ics/asynchronous-interface-logic/schmitt-triggers/74LVT14D.html

# Misc parts

- Level shifter array x6 http://www.ti.com/product/CD4504B
- Bidirectional shifter x4 http://www.ti.com/product/TXB0104
- Bidirectional shifter L->H x4 https://www.ti.com/store/ti/en/p/product?p=CD40109BE

# PWM control
- https://www.infineon.com/cms/en/product/power/mosfet/12v-300v-n-channel-power-mosfet/irfz44n/


https://www.pinterest.co.uk/pin/328270260332034392/?lp=true

# How to build g2core for ArduinoDue + gShield
```
git clone --recursive https://github.com/synthetos/g2.git
cd g2/g2core
git pull --tags
git checkout 101.03
BOARD=gShield make
sudo apt install bossa-cli
stty -F /dev/ttyACM0 speed 1200 cs8 -cstopb -parenb 
bossac -r backup_arduino.bin -p ttyACM0 
stty -F /dev/ttyACM0 1200 hup #clears flash
stty -F /dev/ttyACM0 9600 # prevents further clear
# bossac  --port=ttyACM0  -U true -e -w -v -i -b -R ./bin/gShield/g2core.bin
bossac  --port=ttyACM0  -U true -e -w -v -i -b -R ./bin/itadinantaWorkBee-itadinantaWorkBee/g2core.bin

```

- https://github.com/synthetos/g2/wiki/Adding-and-Revising-Boards
- https://github.com/synthetos/g2/wiki/Configuring-0.99-Motors
```
$xam=1
$yam=1
$zam=1
$1pm=3
$2pm=3
$3pm=3
$4pm=3
$4ma=0
```

# gShield driver specs:

- 2.5 Amps per winding
- 12-30 Input Voltage
- Open Pin Pass Through
- 8x Microstepping
- Screw Down Terminal Voltage Input
- Hardware 3x Axis (x,y,z)
- 3x Robust TI DRV8818 Stepper Drivers

# Related projects for reference

- http://www.hobbycncaustralia.com.au/Instructions/iI74JK02ToEStop.htm
- https://github.com/cmcgrath5035/G2core-DUE-External-Interfaces/blob/master/Wiki%20Work/Due-pinout_tinyG2_0.2.svg
- https://github.com/synthetos/g2/wiki/G2core-on-DUE---External-Interfaces
- https://www.synthetos.com/topics/a-new-shield-for-testing-tinyg2/#post-9584
- https://github.com/labsud/GTwo

# PWM drivers
- http://jenswilly.dk/2012/11/dc-motor-drive-from-3-3-v-mcu/