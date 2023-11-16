1.Capture various Wi-Fi traffic as per the below instructions:

a. Open Wi-Fi (No Password) -Personal

![image](https://github.com/SantoshKumarP1412/Network_Fundamentals/assets/140537888/9c671955-07a0-43d3-a1dd-6a4986fd0fde)

Secuity reason was we where able to moniter all the users that connect to open source network.

![image](https://github.com/SantoshKumarP1412/Network_Fundamentals/assets/140537888/f4336a28-1a75-4e15-b608-7e7d6f1285d9)

b. Wi-Fi with WPA2 –Personal (As an insider)

a. Analyse the Wi-Fi header parameters for each of the traffic files captured.
Probe Request

![image](https://github.com/SantoshKumarP1412/Network_Fundamentals/assets/140537888/398687d1-69f7-4034-a779-334a6abf451c)

Probe Response

![image](https://github.com/SantoshKumarP1412/Network_Fundamentals/assets/140537888/3dd51b15-1a64-41b1-a4ba-74ea6deb8558)

Authentication Request

![image](https://github.com/SantoshKumarP1412/Network_Fundamentals/assets/140537888/87b61535-89ec-41cf-888a-313a11977a6b)

Authentication Response

![image](https://github.com/SantoshKumarP1412/Network_Fundamentals/assets/140537888/dbf37c05-25e7-4ff4-b90e-d92d225a5129)

Association Request

![image](https://github.com/SantoshKumarP1412/Network_Fundamentals/assets/140537888/79b98f1c-812c-4e05-b6c5-63eeb24e5656)

Association Response

![image](https://github.com/SantoshKumarP1412/Network_Fundamentals/assets/140537888/882d3d9e-44b6-4f51-9a09-ec485386023a)

b. Capture the 4-way handshake of wpa2 and analyze the various keys transmitted during the process.
 
The below screenshot will give the information of 4 way handshake which has EAPOL protocol.
![image](https://github.com/SantoshKumarP1412/Network_Fundamentals/assets/140537888/99363999-50a8-4c54-8c42-cf69da08b608)



c. Wi-Fi with WPA2 –Personal (As an outsider)

a. Analyse the Wi-Fi header parameters for each of the traffic files captured.
b. Capture the 4-way handshake of wpa2 and analyze the various keys transmitted during the process. 

As we are an outsider we will not be able capture handshake of Wpa2


c. After capturing the traffic as an outsider, with the available information, try to identify the Wi-Fi header details.
Beacon Frame


![image](https://github.com/SantoshKumarP1412/Network_Fundamentals/assets/140537888/e1375acf-e4e3-432a-a712-ed331c0026cb)

d. Analyse the difference between key exchanges in wpa2 and wpa3.
e. Capture other devices' traffic in open Wi-Fi and try to find its risks.
f. Mark your observations on the difference between wpa2 personal and wpa2 enterprise on the protocol level using the traffic captured.
g. Add your further observations on the traffic that can lead to a leak of sensitive information from this captured traffic.
d. Wi-Fi with WPA3 –Personal
e. Wi-Fi with WPA2 –Enterprise

2.Analyse the given parameters for each of the traffic files captured:

b. Capture the 4-way handshake of wpa2 and analyze the various keys transmitted during the process. 

As we are an outsider we will not be able to capture the handshake process.

c. After capturing the traffic as an outsider, with the available information, try to identify the Wi-Fi header details.
Beacon Frame

![image](https://github.com/SantoshKumarP1412/Network_Fundamentals/assets/140537888/cf628faf-9ee6-4fe7-91a9-3f8b4bb7462f)

Probe Request

![image](https://github.com/SantoshKumarP1412/Network_Fundamentals/assets/140537888/199fcb14-44e6-4e34-ba0a-438a9e07936d)

Probe Response

![image](https://github.com/SantoshKumarP1412/Network_Fundamentals/assets/140537888/10820507-ceed-40aa-90fb-854598b8914f)

Acknowledgement
![image](https://github.com/SantoshKumarP1412/Network_Fundamentals/assets/140537888/aaea6e34-de3f-45aa-9f19-6aef35ce862e)

Client making HTTPS request using Web Browser

![image](https://github.com/SantoshKumarP1412/Network_Fundamentals/assets/140537888/7e38cd9d-8e91-4dc9-9b03-528fb8786f62)

Wi-Fi with WPA2 – Enterprise

a. Analyse the Wi-Fi header parameters for each of the traffic files captured.

Beacon Frame

![image](https://github.com/SantoshKumarP1412/Network_Fundamentals/assets/140537888/53567819-60ee-4316-b7bd-525618b76143)
Probe Response

![image](https://github.com/SantoshKumarP1412/Network_Fundamentals/assets/140537888/5f298418-fbab-4c9d-a6bc-6eafb62556df)
Acknowledgement
![image](https://github.com/SantoshKumarP1412/Network_Fundamentals/assets/140537888/f6b16a13-5c8c-4b3f-bd3e-cd343ac3af23)
Authentication
![image](https://github.com/SantoshKumarP1412/Network_Fundamentals/assets/140537888/f8ce533b-4b58-409b-8436-fd5e12584057)

Request Identity

![image](https://github.com/SantoshKumarP1412/Network_Fundamentals/assets/140537888/21013c8e-7dac-4c64-9dec-31ed259ecae9)

Response Identity

![image](https://github.com/SantoshKumarP1412/Network_Fundamentals/assets/140537888/7884b088-ca96-44b3-ba65-941034d9e764)

4 Way handshake

![image](https://github.com/SantoshKumarP1412/Network_Fundamentals/assets/140537888/00534197-95fb-4862-bd30-08c6ab86ec95)

Start
![image](https://github.com/SantoshKumarP1412/Network_Fundamentals/assets/140537888/404aba67-318a-473d-be16-53a10dc6a4df)

f. Mark your observations on the difference between wpa2 personal and wpa2 enterprise on the protocol level using the traffic captured.

The main difference between WPA2-Personal and WPA2-Enterprise is the credentials that are used.

WPA2-Personal

![image](https://github.com/SantoshKumarP1412/Network_Fundamentals/assets/140537888/82e22663-e553-4315-b0c7-c39b82cbdf6c)

WPA2-Enterprise

![image](https://github.com/SantoshKumarP1412/Network_Fundamentals/assets/140537888/39cac914-664f-4097-8ef4-fa6086567902)






3.Perform wardriving using Wigile (Mobile application)and record your observations on various technical and sensitive details related to Wi-Fi which are available public.
[3. WigleWifi_20231116102324.csv](https://github.com/SantoshKumarP1412/Network_Fundamentals/files/13380946/3.WigleWifi_20231116102324.csv)


We are able to see the latitude and longitude location of the Access Point.

We are also able to see the Channel in which the Access Point is broadcasting the beacons.

We are able to see the AuthMode and MAC address of the Access Point.

The KML file was imported to Google Earth and the location of the different access points were seen in the map

![image](https://github.com/SantoshKumarP1412/Network_Fundamentals/assets/140537888/2294d545-d47c-453a-83f0-4b1dbc38f91e)

