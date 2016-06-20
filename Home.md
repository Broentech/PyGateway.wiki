# Welcome to Broentech PyGateway code! 
### A Gateway software for IoT application written in Python! 

Broentech Solutions initial version of the python gateway code. This code read data from the serial interface and send it to Broentech Cloud service.
It is for example purpose only. you are free to reuse and modify it under MIT license.
It consist of three threads: 

1. First thread read and save serial data on the rawdata.brn file. The Datagram sent over the serial must be 32byte long. Read README file section to check the required fields....

2. Second thread read the rawdata.brn file converts it to json and try to send it over https. if it fails it store it as json file.

3. Third Thread read the stored json files and try to send it over the https.
It also include the token fetching functions and the Logger function.

Please Read README file for detailed instructions (It also include a Q/A section)!