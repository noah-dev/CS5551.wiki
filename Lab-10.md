# Lab 10

## Android

The android app will accept a currency (e.g. "EUR", "CAD", etc.) and show the exchange rate to USD.

### Demo

![](https://github.com/noah-dev/CS5551/blob/master/Lab%2010/docs/watch_demo.gif)

### Main Activity

Based heavily on the lab source code, this app rips out the weather API and replaces it with the fixer.io API: http://fixer.io/

Send a get request to the fixer.io endpoint and get back the current list of exchange rates. Once the response comes back, read it in as a string and parse it as a JSON object. From there, wade through the JSON to get the desired data; the variable `s` is set by the user (e.g."EUR", "CAD", etc.)

```java
JSONObject asJson = new JSONObject(response);
result = asJson.getJSONObject("rates").getString(s);
```

![](https://github.com/noah-dev/CS5551/blob/master/Lab%2010/docs/MainActivity00.PNG)

![](https://github.com/noah-dev/CS5551/blob/master/Lab%2010/docs/MainActivity01.PNG)

### Layout

![](https://github.com/noah-dev/CS5551/blob/master/Lab%2010/docs/Layout00.PNG)

## Heroku

Deployed online: https://classlab9.herokuapp.com/

See lab 9 wiki: https://github.com/noah-dev/CS5551/wiki/Lab-9