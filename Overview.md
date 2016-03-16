**Presenting: Office Space Cadets Hackathon Project**

Team Members: Lee Esner, Rosemary Kaskowitz, BJ Self, Matt Todd

**Goal:** Create a team pairing station and report that provides information about pairing. 

Features: Each person has an RFID that is associated with them. When they place their token on the TPS it indicates that they are entering a pairing session. 
The TPS sends the RFID tag information for the pair to the server as well as gives a local indicator (light) that they are members in the pair and the TPS is working. The TPS communicates to the server via a Rest API. The Put call response contains the Photo and Name corresponding to the RFID.

On the server the RFID tag is used as a key to look up the photo and name of the person associated with the tag, and it returns the photo, and logs names and start, end, and duration of the pairing session.

**Rules of the pair:** If two people’s RFID tags are detected then a pairing session begins.
If one person leaves the pair and returns within 10 minutes (future configuration item) then there is not a new session, just a continuation of the original. 
If one or both people leave the pair at the same time – the session ends.

**Using the Report:**
Access the webpage at http://osc-backend.herokuapp.com/ to see data for pairs

**Adding new users** If an unknown tag is detected from the TPS but is a valid format a guest avatar is returned with unknown please register. The user can go to the server admin page to update users in the database

**What's included:**

`Two RFID Tag Readers RC522 `

`Uno to read RFID from the tag readers and send by pair to the Raspberry Pi`

`Raspberry Pi to provide power to Uno and Tag Readers, and communicate with the Uno via USB`

`Uno code is C++ `

`Pi code is Python`
`Server code is Ruby'
'Data is held in MySQL`







