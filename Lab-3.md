# Lab 3 - Noah
Per class requirements, here is the wiki write up. Below is a demo showing off the social login & mashup. The social login pulls in info from my Google account using the Google+ API. The mashup uses the YouTube Data API and Google Translate API. 
![demo](https://github.com/noah-dev/CS5551/blob/master/Lab%203/docs/demo.gif)
# Social Login
Pulling data from social accounts like Facebook, Google, or Twitter usually involves OAuth. OAuth authenticates requests and allows sharing of protected data upon authentication, such as username & email. While it is normal to use a back-end, a client-only approach using Implicit Grant is workable. 
![login](https://github.com/noah-dev/CS5551/blob/master/Lab%203/docs/login.png)
Google offers a very straight forward approach to integrating a Google sign into the page; a JS library, a div element, and some high-level JS code does the trick (See the angular "con_login" controller within app.js). A lot of the heavy lifting has already been done by the Google devs. As shown above, I am able to pull in my Google account information. As shown by the network inspector to the right, an XHR request for the OAuth was fired off. (Last item on the list)
# Mash Up
Using a set of two different services, the page will translate the queried text and use it find the top trending video on YouTube. This is fairly straightforward; after the user clicks the button, the controller reads in the text from the input. A pair of XHR requests are sent off to hit YouTube & Google translate endpoints. Their parameters vary a bit, but they both contain the input text. 
![login](https://github.com/noah-dev/CS5551/blob/master/Lab%203/docs/mashup.png)
In Angular, this is implemented using the $http method, which is a promise. A promise can be consumed when it is ready, and in this app that means navigating through the JSON response to pick out the relevant data (translation, title, etc.) As shown in the network inspector, we have two XHR requests; one for each of the API endpoints. An extra request comes in from the YouTube video thumbnail being shown. 
# Design
All good web apps need good user experience. To save time and maximize value, a bootstrap template was pulled in from the official bootstrap site. It was extensively modified to suit this app's needs. A orange on dark color scheme was chosen. Once the basic template was pulled in, a set of mock-ups were created. 
![mockup_login](https://github.com/noah-dev/CS5551/blob/master/Lab%203/docs/mockup_login.PNG)
![mockup_mashup](https://github.com/noah-dev/CS5551/blob/master/Lab%203/docs/mockup_mashup.PNG)

Noteworthy UX features include:
* When the user navigates to a different page, the navbar highlights the corresponding button. 
* A scroll-window was added for the mashup to keep it concise.