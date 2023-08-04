* Let’s begin our exploration of HTTP by downloading a very simple HTML file - one that is very short and contains no embedded objects. Do the following:

1. Start up your web browser. 
2. Start the Wireshark packet sniffer, as described in the Introductory lab (but don’t yet begin packet capture). Enter “http” (just the letters, not the quotation marks) in the display-filter-specification window, so that only captured HTTP messages will be displayed later in the packet-listing window. (We’re only interested in the HTTP protocol here, and don’t want to see the clutter of all captured packets).
3. Wait more than one minute (we’ll see why shortly), and then begin Wireshark packet capture.
4. Enter the following into your browser
http://gaia.cs.umass.edu/wireshark-labs/HTTP-wireshark-file1.html
Your browser should display a very simple, one-line HTML file.
         Congratulations. You've downloaded the file http://gaia.cs.umass.edu/wireshark-labs/HTTP-wireshark-file1.html!
5. Stop Wireshark packet capture.

![image](https://github.com/SantoshKumarP1412/Network_Fundamentals/assets/140537888/992c80ec-3f8e-44c2-8eda-c84e071b8b18)


1. Is your browser running HTTP version 1.0 or 1.1? What version of HTTP is the server running?

As per the screenshot : HTTP Version is 1.1, Both are running in HTTP 1.1

![image](https://github.com/SantoshKumarP1412/Network_Fundamentals/assets/140537888/09ba01bd-f3cf-4c70-baf0-7fc225434c81)

2. What languages (if any) do your browser indicate that it can accept to the server? 

As per the screenshot : Accept Language: en-GB
![image](https://github.com/SantoshKumarP1412/Network_Fundamentals/assets/140537888/519665b8-b605-4638-827d-213ceee4251c)

3. What is the IP address of your computer? Of the gaia.cs.umass.edu server?

As per screenshot:
Source Address: 2409:40f4:10f9:608:c134:59d:2f13:ba13
Destination Address: 64:ff9b::8077:f50c

![image](https://github.com/SantoshKumarP1412/Network_Fundamentals/assets/140537888/b83053fe-5a69-42de-992a-fcdd3d98c227)

4. What is the status code returned from the server to your browser?

As per screenshot:  HTTP/1.1 200 OK (text/html) 
![image](https://github.com/SantoshKumarP1412/Network_Fundamentals/assets/140537888/7537df04-f53e-4423-8bae-2f44565da9a9)

5. When was the HTML file that you are retrieving last modified at the server?

As per screenshot: Last Modified: Fri, 04 Aug 2023 05:59:02 GMT

![image](https://github.com/SantoshKumarP1412/Network_Fundamentals/assets/140537888/9c624c71-e860-41fa-955b-b366212e2393)

6. How many bytes of content are being returned to your browser?

As per screenshot: Content length: 128
![image](https://github.com/SantoshKumarP1412/Network_Fundamentals/assets/140537888/8d51d8f1-2f35-4fd0-9f0f-f5ce00a4335f)

7. By inspecting the raw data in the packet content window, do you see any headers within the data that are not displayed in the packet-listing window? If so, name one.


