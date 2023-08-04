## Analyzing Web application protocol

1. Start up your web browser. 

2. Start the Wireshark packet sniffer, as described in the Introductory lab (but don’t yet begin packet 
capture). Enter “http” (just the letters, not the quotation marks) in the display-filter-specification 
window, so that only captured HTTP messages will be displayed later in the packet-listing window. 
(We’re only interested in the HTTP protocol here, and don’t want to see the clutter of all captured 
packets).
 
3. Wait more than one minute (we’ll see why shortly), and then begin Wireshark packet capture. 

4. Enter the following into your browser
http://gaia.cs.umass.edu/wireshark-labs/HTTP-wireshark-file1.html
Your browser should display a very simple, one-line HTML file. 

5. Stop Wireshark packet capture.

![image](https://github.com/adithya-9801/Assignment_3/assets/103358857/cd3eb63b-091d-4813-88d5-847bfff11679)

![image](https://github.com/adithya-9801/Assignment_3/assets/103358857/2f648027-6db7-4794-a369-c1072e165fcc)


## By looking at the information in the HTTP GET and response messages, answer the following questions.

1. Is your browser running HTTP version 1.0 or 1.1? What version of HTTP is the server running?

`The browser runs on HTTP version 1.1 and the browser can be identified by the keyword 'get' `

`The server also runs on HTTP version 1.1, the server can be identified by the keyword 'OK'`

![image](https://github.com/adithya-9801/Assignment_3/assets/103358857/497b5cc4-4951-4be4-83ad-4cf73cbc3a78)


![image](https://github.com/adithya-9801/Assignment_3/assets/103358857/fd6dd442-e663-4b45-a77f-973b652edd68)



2. What languages (if any) do your browser indicate that it can accept to the server?

    _Accept-language: en-us_

![image](https://github.com/adithya-9801/Assignment_3/assets/103358857/743616b6-0441-4d89-b1ca-66ed8926a22f)


3. What is the IP address of your computer? Of the gaia.cs.umass.edu server? 

![image](https://github.com/adithya-9801/Assignment_3/assets/103358857/6b4026e3-2535-491e-9d5a-7a850424962d)


4. What is the status code returned from the server to your browser?
 


