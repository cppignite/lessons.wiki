# Overview
In this lesson we will be making an Android Twitter client that will allow us to post images from the phone's camera.

<img src="https://raw.githubusercontent.com/cppignite/lessons/master/GIFSearch/img/completed_screenshot.png" width="300">

# New Concepts
### Twitter:
Use this component to interact with Twitter. You can post images and/or messages.

### Camera:
Use this component to launch the camera app on your phone and take pictures for use in App Inventor 2.

### Notifier:
Use this component to initiate popup alerts on the phone. We will use this to tell the user that the twee

# Blocks
Here are some of the blocks we will be using for the app.
![BlocksToUse](https://raw.githubusercontent.com/cppignite/lessons/master/GIFSearch/img/blocks_to_use.png)

# Let's Get Started:
### User Interface Designer:
We will need the following components
* Horizontal Arrangement
* Buttons
* TextBox
* Image
* Camera
* Twitter
* Notifier

![DesignerView](https://raw.githubusercontent.com/cppignite/lessons/master/GIFSearch/img/designer_view.png)

# JSON (JavaScript Object Notation)
This is an example of a response when using a HTTP GET request on the GIPHY API.
```
{
  "data": {
    ...
    "type": "gif",
    "id": "hcrezmYwSLNGE",
    "url": "http:\/\/giphy.com\/gifs\/cat-sunglasses-hcrezmYwSLNGE",
    "image_original_url": "http:\/\/media1.giphy.com\/media\/hcrezmYwSLNGE\/giphy.gif",
    "image_url": "http:\/\/media1.giphy.com\/media\/hcrezmYwSLNGE\/giphy.gif",
    ...
  },
  "meta": {
    "status": 200,
    "msg": "OK"
  }
}

```

### Logic :
#### Variables Setup
1. Initialize 4 variables, GIF_response, GIF_response_data, GIF_response_data_image_url, GIF_request_URL, all to " ". 

#### SearchButton Setup
1. Set GIF_request_URL to the joined GIPHY API Base URL, and the keyword that the user searched.
2. Set the GIF_request_URL Label's text to the GIF_request_URL variable. (so you can double check the GIF_request_URL)
```
This is the GIPHY API Base URL
http://api.giphy.com/v1/gifs/random?api_key=dc6zaTOxFJmzC&rating=pg&tag=
```


#### TEST
Try searching for cats. The request url should look like this:
```
http://api.giphy.com/v1/gifs/random?api_key=dc6zaTOxFJmzC&rating=pg&tag=cats
```

#### SearchButton Setup Part 2
1. Set Web1's URL to the GIF_request_URL.
2. Call Web1.Get

#### Extracting the GIF from response
1. Inside the 'when Web1.GotText block...
2. Set the GIF_response variable to the JsonTextDecode of the responseContent
3. Set the GIF_response_data variable to the 'look up in pairs' key:'data' result of the pairs in the GIF_response variable.
4. Set the GIF_response_data_image_url variable to the 'look up in pairs' key:'data' result of the pairs in the GIF_response_data variable.
5. Set the GIF_image_URL Label's text to the GIF_response_data_image_url
6. Call the WebViewers GoToUrl using the GIF_response_data_image_url

# External References:

# [APK Download](https://github.com/cppignite/lessons/raw/master/GIFSearch/completed/GIFSearch.apk)

