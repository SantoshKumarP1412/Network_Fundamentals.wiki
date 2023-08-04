===================================================================================================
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

No, As the content displayed in the webpage is similar to the content present in the line based header, we can say that all headers  are displayed and none of them are encrypted
![image](https://github.com/SantoshKumarP1412/Network_Fundamentals/assets/140537888/92280113-4cec-45bd-bdb7-1dfcc056d389)

8. Inspect the contents of the first HTTP GET request from your browser to the server. Do you see an “IF-MODIFIED-SINCE” line in the HTTP GET?

No.
![image](https://github.com/SantoshKumarP1412/Network_Fundamentals/assets/140537888/325854ec-b14a-45ff-a66e-7c5d38e3a03c)

9. Inspect the contents of the server response. Did the server explicitly return the contents of the file? How can you tell?

Yes can see the content in Line based text data

![image](https://github.com/SantoshKumarP1412/Network_Fundamentals/assets/140537888/8cb44192-7dfc-4335-a6cb-eb9a0405d3de)

10. Now inspect the contents of the second HTTP GET request from your browser to the server. Do you see an “IF-MODIFIED-SINCE:” line in the HTTP GET? What information follows the “IF-MODIFIED-SINCE:” header?

Yes, information is Fri, 04 Aug 2023 05:59:02 GMT\r\n

![image](https://github.com/SantoshKumarP1412/Network_Fundamentals/assets/140537888/711e110f-977a-4e1b-b310-27a3ac66501a)

11. What is the HTTP status code and phrase returned from the server in response to this second HTTP GET? Did the server explicitly return the file’s contents? Explain.

The status code and phrase returned from the server is HTTP/1.1 304 Not Modified. The server didn’t return the contents of the file since the browser loaded it from its cache.
![image](https://github.com/SantoshKumarP1412/Network_Fundamentals/assets/140537888/d8983ad1-9577-4800-b4e6-7fe35d807661)

12. How many HTTP GET request messages did your browser send? Which packet number in the trace contains the GET message for the Bill or Rights?

There is 1 HTTP GET request sent by browser
![image](https://github.com/SantoshKumarP1412/Network_Fundamentals/assets/140537888/7d51673f-5757-4291-a25c-0925d85ff3c5)

13. Which packet number in the trace contains the status code and phrase associated with the response to the HTTP GET request?

Packet number is 23 & 304 Not Modified.
![image](https://github.com/SantoshKumarP1412/Network_Fundamentals/assets/140537888/08172b66-15f9-49c2-95d5-2add2070719d)

14. What is the status code and phrase in the response?

Status Code : 304 & Not Modified
![image](https://github.com/SantoshKumarP1412/Network_Fundamentals/assets/140537888/c75a286a-700e-4e8f-9dcb-b94ca5e2b826)

15. How many data-containing TCP segments were needed to carry the single HTTP response and the text of the Bill of Rights?

![image](https://github.com/SantoshKumarP1412/Network_Fundamentals/assets/140537888/54a9c72d-34eb-46d0-9f74-3a58173ee042)

16. What is the server’s response (status code and phrase) in response to the initial HTTP GET message from your browser?

Status: 401 & Pharse: Unauthorized 

![image](https://github.com/SantoshKumarP1412/Network_Fundamentals/assets/140537888/0c87f452-81d7-4691-9414-a77f9ae006a5)

17. When your browser sends the HTTP GET message for the second time, what new field is included in the HTTP GET message?

![image](https://github.com/SantoshKumarP1412/Network_Fundamentals/assets/140537888/cf80afa1-1022-4bfe-9a76-e3fe5a7234b3)

