# tasmota-config-iskra-MT681
working update for my bitshake tasmota reader with Iskra MT681

Needs a tasmota image with SML script enabled.

1. Download the 32c3 version: https://github.com/ottelo9/tasmota-sml-images/releases

2. Use webupdater: https://tasmota.github.io/install/

3. Connect new image to wifi... 

4. add SML script, don't forget to check "Script enable" (all online scripts did not work for me...)
```
>D
>B
=>sensor53 r
>M 1
+1,5,s,0,9600,MT681
1,77070100010800ff@1000,Total Consumed,kWh,Total_in,3
1,77070100100700ff@1,Current Consumption,W,Power_cur,0
1,77070100020800ff@1000,Total Delivered,kWh,Total_out,3
1,77070100000009ff@#,Service ID,,Meter_id,0
#
```
<img width="944" height="588" alt="Screenshot_29-Aug_08-27-11_11046" src="https://github.com/user-attachments/assets/30cf7cad-a57f-4128-8e9a-5cdcd6c46249" />

5. some additional infos: https://ottelo.jimdofree.com/stromz%C3%A4hler-auslesen-tasmota/



   
