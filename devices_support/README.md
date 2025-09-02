# Below you can find a list with information about ZigBee devices support

|Image | Manufacturer  | Device Model  | Device Link    | What Works                                | What Doesn't Work   | Notes         |
| - | ------------- | ------------- | -------------  | -------------                             | -------------       | ------------- |
|<img src="./images/eWeLink.SNZB-02P.jpg?raw=true" width=100px/>| eWeLink       | SNZB-02P      |                | Temperature<br>Humidity<br>Battery |                     |               |
|<img src="./images/eWeLink.MS01.png?raw=true" width=100px/>| eWeLink  | MS01  |                |Battery<br>Motion detection|                     |                     | |
|<img src="./images/_TZ3000_abci1hiu.TS0044.webp?raw=true" width=100px/>|_TZ3000_abci1hiu|TS0044|https://moeshouse.com/products/zigbee-4-gang-scene-remote?variant=39876548657233|Button commands|Battery level is not detected correctly|Requires SLZB-OS v2.9.5 or higher|
|<img src="./images/_TZ3000_wzmuk9ai.TS011F.png?raw=true" width=100px/>|_TZ3000_wzmuk9ai|TS011F| |ON/OFF|Does not support voltage, current, and power reporting|Requires development of pooling functionality|
|<img src="./images/_TZ3000_8yhypbo7.TS0203.png?raw=true" width=100px/>|_TZ3000_8yhypbo7|TS0203| |Battery<br>Door status (closed/open)| | |
|<img src="./images/_TZ3000_itnrsufe.TS0201.png?raw=true" width=100px/>|_TZ3000_itnrsufe|TS0201| |Temperature<br>Humidity<br>Battery| |Drains battery quickly|
|<img src="./images/LUMI.lumi.weather.webp?raw=true" width=100px/>|LUMI|lumi.weather|https://www.aliexpress.com/item/1005007471041068.html|Temperature<br>Humidity<br>Pressure<br>Battery||Battery is supported from SLZB-OS 2.9.5|
|<img src="./images/eWeLink.CK-BL702-AL-01(7009_Z102LG03-1).png?raw=true" width=100px/>|eWeLink|CK-BL702-AL-01(7009_Z102LG03-1)|https://www.aliexpress.com/item/1005007183053442.html|ON/OFF<br>Brightness<br>Color<br>Color temperature|Touchlink||
|<img src="./images/_TZ3000_kqvb5akv.TS0001.png?raw=true" width=100px/>|_TZ3000_kqvb5akv|TS0001| |ON/OFF<br>Voltage<br>Crrent<br>Power| | |
|<img src="./images/_TZ3000_abrsvsou.TS004F.png?raw=true" width=100px/>|_TZ3000_abrsvsou|TS004F|https://www.aliexpress.com/item/1005007475312050.html|Battery<br>Button commands||Requires SLZB-OS v2.9.5 or higher.|
|<img src="./images/_TZE204_d7lpruvi.TS0601.png?raw=true" width=100px/>|_TZE204_d7lpruvi|TS0601|https://www.aliexpress.com/item/1005006861229185.html|Date/Time sync<br>Temperature<br>Humidity<br>Battery||Requires SLZB-OS v2.9.5 or higher|
|<img src="./images/LUMI.lumi.sensor_wleak.aq1.png?raw=true" width=100px/>|LUMI|lumi.sensor_wleak.aq1|https://www.aliexpress.com/item/1005006209143082.html|Flood<br>Battery||Requires SLZB-OS v2.9.3 or higher.<br>Battery is supported from SLZB-OS 2.9.5|
|<img src="./images/eWeLink.SNZB-01P.png?raw=true" width=100px/>|eWeLink|SNZB-01P|https://sonoff.tech/products/sonoff-zigbee-wireless-switch-snzb-01p|Long press, short, double.<br>Battery||Requires SLZB-OS v2.9.5|
|<img src="./images/eWeLink.SNZB-04P.png?raw=true" width=100px/>|eWeLink|SNZB-04P|https://sonoff.tech/products/sonoff-zigbee-door-window-sensor-snzb-04p|Open/close state.<br>Battery|Tamper||
|<img src="./images/Tuya_ZG227C.webp?raw=true" width=100px/>|_TZE200_qoy0ekbd<br>_TZE200_bjawzodf<br>_TZE200_bq5c8xfe<br>_TZE200_znbl8dj5<br>_TZE200_zl1kmjqx|TS0601|https://www.aliexpress.com/item/1005007470026786.html|Temperature<br>Humidity<br>Battery|Coordinator-side C/F unit conversion is not supported|SLZB-OS v2.9.9+<br>Model ZG227C manufactured by Tuya|
|<img src="./images/HOBEIAN.TS0044.png?raw=true" width=100px/>|HOBEIAN|TS0044|https://www.aliexpress.com/item/1005008089845233.html|Button commands<br>Battery|||