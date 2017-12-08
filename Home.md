# Todo List
* Uses two tildes(~~Done~~) to scratch the done item.
* Strong emphasis, aka bold, with **asterisks** or __underscores__ to represent the ongoing item.
* The ongoing items should put on open issues.

### Base Requirements 
* Your server must be implemented using Node.js, Express, and MongoDB.
* You may use open source JavaScript libraries.
* You may use open source CSS libraries.
* Access to the web application should be controlled using token-based authentication.
* The web application should use responsive design to be viewable on desktops, tablets, and smartphones.
* Your server’s endpoints must use RESTful APIs. Each endpoint must have accompanying documentation that describes the behavior, the expected parameters, and responses.

### Requirements (ECE 413 and 513)
* The IoT device should aggregate the amount of UV exposure.
* The IoT device should transmit the aggregated UV exposure and current location to the server at least once every 10 minutes. If the WiFi connection is not available, the IoT device should locally store the data for up to 24 hours and submit the data when later connected.
* A user should be provided with an alert both on the IoT device and the web application. The specific alerts can be defined by your group.
... * an alert on the IoT device.
... * __an alert on the web application.__ ---> Billy
* ~~__A user must be able to create an account, using an email address as the username and a strong password, and register at least one device with their account.__~~ ---> Billy 11/22
* ~~__A user should be able to update any of their account information.__~~ ---> Billy 11/23
* ~~__A user should be able to replace a device with a new device in their account.__~~ ---> Billy 11/26
* ~~__The server should require an APIKEY from the IoT device or post UV exposure and GPS location.__~~ ---> Billy 11/30
* ~~__The web application should have a navigation menu.__~~ ---> Billy 12/7
* The web application should allow a user to specify when they have applied sunscreen. The aggregated UV exposure should account for the application of sunscreen, including the type of sunscreen used.
* ~~__The web application should include a weather forecast including UV index for at least the next three days.  Your server should use a third-party API to acquire this information.__~~ ---> Billy 12/7
* A user should be provided with an alert both on the IoT device and the web application. The specific alerts can be defined by your group.
* The web application should allow a user to view their own UV exposure in a visually appealing format.
* ~~__The web application should allow a user to view UV data within their area.__~~ ---> Billy 12/6 Google Map
* ~~__The web application should provide educational information to the user (e.g., health tips, news article).__~~ ---> Billy 12/8
* ~~__You may use additional third-party APIs.__~~ ---> Billy 12/6 Google Map

### Requirements (ECE 513 Only)
* ~~__Your server must support both HTTP and HTTPS.__~~ ---> Billy 11/14
* ~~__The web application must use email verification when a user creates an account.__~~ ---> Billy 12/4
* __You must implement a public third-party API that allows users to request average UV exposure by at least two different methods (e.g., ZIP code).__ ---> chien hsun processing
* The public API should require an APIKEY, which must be unique to users. API users may be distinct from SunSmart users.
* A web page for the public API should provide details for how to use the API, and provide a method for a user to request an APIKEY.