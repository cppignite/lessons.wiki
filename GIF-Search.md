# Overview
In this lesson we will be using the GIPHY API to make a GIF Search app.

# New Concepts
### Web:
Use this component to call the API using a HTTP GET request. You will also use this component to parse the JSON response to get the GIF url.

### WebViewer:
Use this component to display the GIF url.

# Blocks
Here are some of the blocks we will be using for the app.
## IMAGE

# Let's Get Started:
### User Interface Designer:
We will need the following components
* Horizontal Arrangement
* Text Box
* Button
* Label
* WebViewer
* Web

## IMAGE
DesignerView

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
1. Initialize a variable called message to " ".


#### ScanButton Setup
1. Call the BarcodeScanner's DoScan


#### TEST
Try searching for cats. The request url and response url should look like this:

```
request url:
response url:
```

![Test QRCode](https://raw.githubusercontent.com/cppignite/lessons/master/RiddleScanner/img/qrcodeTest.png)


# External References:
# Stretch Goals
1. When the barcode scan finishes have the app speak the encrypted riddle to you.
2. When a decryption of the riddle is complete, have the app speak the decrypted riddle to you.


# External References:

1. [Barcode Scanner](http://ai2.appinventor.mit.edu/reference/components/sensors.html#BarcodeScanner)

# [APK Download](https://github.com/cppignite/lessons/raw/master/RiddleScanner/completed/RiddleScanner.apk)

![BarcodeScanner](https://raw.githubusercontent.com/cppignite/lessons/master/AmazonBooks/img/BarcodeScanner.png)
