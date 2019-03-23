SSH over Bluetooth for Raspberry Pi
===============================================

in this document we are going to control Raspberry Pi using android with ssh and blutooth network 
so your Raspberry Pi WiFi would be free for your other purpose

## 1. Config and run SSH server
you can find a good tutorial for ssh server if use google.com (srry i have not enough time to repeat this !)

## 2. Test it over wifi
test your ssh server using wifi network
i use and recommend this client as ssh client on android:
https://play.google.com/store/apps/details?id=com.arpaplus.adminhands&hl=en_GB
after success test, disable android wifi/hotspot. (we gonna to use bluetooth only)

## 3. Setup current repository on Raspberry Pi
```
git clone https://github.com/mghayour/pi-btnap
pi-btnap/tools/install-btnap  client [mac]
```
replace [mac] with your android device bluetooth mac address. (find it in your device setting)
for me its in: `Settings > About phone > Status > Bluetooth address`

## 4. Enable Bluetooth tethering on Android device.
there is a setting inside your android device setting that enable some network over bluetooth like hotspot.
for me its in: `Settings > Wireless&Networks > More > Bluetooth tethering`.
enabling this should turn on your bluetooth 

## 5. Run btnap service on Raspberry Pi
`service btnap start`
it should connect to your android device blutooth.
for me, i can see "CONNECTED" right of "raspberrypi" bluetooth device in my android bluetooth setting.
also it shows me a notification right after success connection on RaspberryPi then the bluetooth icon become green.
maybe your deviceses have some other way to shows success connection.
Try to turn off your bluetooth and turn Bluetooth tethering again, RaspPi should reconnect to your phone automatically (give him 1minute time).

## 6. Check ssh over bluetooth
run this in your RaspPi.
`ifconfig`
in output we have "bnep0" network interface that should have an ip address.
this is ip of RaspPi in our bluetooth network.
use this ip to connect again using ssh client.
it should works!


## 7. Auto run after boot
and final step is to automatically turn on btnap service after system startup.
i found 2 solution but both of them working for me after Login passed (that its not good, i need it to starts before login, so i'm trying to fix this right now, but you can test these on your machin, let me know if you find better way)

### 7.1:
edit this file 
`/etc/rc.local`
and add `service btnap start` at the end
### 7.2
or register the service to start at startup
`systemctl enable btnap`


## Notice:
All of these could be different depends on your devices.
Here is my device info:
* Android: Xiaomi mi6, android 8.0.0, MIUI 10.2
* RaspberryPi: 3B using debian based distro



***
Hope it helps.
plz let other to know your devices info if its working for you too. (open issue for this purpose)