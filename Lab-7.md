# Code
### For Lab 7, I used the Cordova Spinner Plugin. 

Link Here: https://github.com/Justin-Credible/cordova-plugin-spinner

Long story short, the spinner loaded using the global var SpinnerPlugin before the call to Google Search & Clarifi is called. The activityStart method is invoked, with the options argument defined earlier. After the image and tags are loaded, the activityStop method is invoked. 

![](https://github.com/noah-dev/CS5551/blob/master/Lab%207/ionic_v1_test/docs/code.PNG)

### Promises (Why is my function returning one?)
So why am I using the .then after the call to imageSearchTag? Say I did not use a promise, and instead simply placed the .activityStop after function call at the same scope. Well, the imageSearchTag fires off a promise and it will "finish" executing before the promise is fulfilled. In practice, this means the activityStop method is invoked long before the images and tags can be rendered on screen.*

From a user experience viewpoint, this is confusing - why would the spinner disappear if the images and tags aren't there yet? It should only disappear once the images and tags are loaded. 

*Or maybe not even appear if the delay is short enough. So the feature could altogether be shorted out. 

Because of how promises work, I have modified the imageSearchTag to return a promise. This way, by using promise chaining, I can prevent invoking the .activityStop until all previous promises have been fulfilled; including the ones that hit the google custom search API, Clarifi API, and render the image and tags on screen.

### List of installed Cordova Plugins

![](https://github.com/noah-dev/CS5551/blob/master/Lab%207/ionic_v1_test/docs/plugins.PNG)

# Screenshots - Load spinner appears 
### Home screen (notice "Lab 7" at top)

![](https://github.com/noah-dev/CS5551/blob/master/Lab%207/ionic_v1_test/docs/Screenshot_2017-10-10-15-04-41.png)

### Spinner screenshot

![](https://github.com/noah-dev/CS5551/blob/master/Lab%207/ionic_v1_test/docs/Screenshot_2017-10-10-15-07-35.png)

### Another spinner screenshot (Timestamp is different; was part of an earlier attempt at documenting)

![](https://github.com/noah-dev/CS5551/blob/master/Lab%207/ionic_v1_test/docs/Screenshot_2017-10-10-15-04-50.png)

### Spinner disappears after the image and tags are loaded

![](https://github.com/noah-dev/CS5551/blob/master/Lab%207/ionic_v1_test/docs/Screenshot_2017-10-10-15-07-41.png)