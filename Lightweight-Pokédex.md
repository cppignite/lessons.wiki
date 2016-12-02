# Overview
In this lesson, we will create a simple Pokédex using firebase, a web viewer, and some UI elements. We will scan some secret hidden codes around the campus and fill up our Pokédex!

#Concepts
* Database I/O
* Sequential Task
* ListView
* String Manipulation

# Let's Get Started
## User Interface Designer
First, let's set up our **Invisible Components**!

`FirebaseDB` under ***Experimental***:
* _QRCodeDB_: `https://ignitepgo.firebaseio.com/QRCode`
* _PictureDB_: `https://ignitepgo.firebaseio.com/Pictures`
* _CapturedDB_: `https://ignitepgo.firebaseio.com/Captured/[YOUR_TEAM_NAME]`

`Barcode Scanner` under ***Sensors***:
* _QRCodeScanner_

![](https://raw.githubusercontent.com/cppignite/lessons/master/PoGo/ui(zero).PNG)

Next, we set the properties of the **screen** to be:
* _AlignHorizontal_: `Center`
* _Sizing_: `Responsive`

Now, insert a **Button** from ***User Interface*** with:
* _Text_: `Scan`
* _FontSize_: `18`
* _Width_: `fill parent`

Next, we insert **Vertical Arrangement** with _Height_: `30%` from ***Layout***.

Then we put a **Label** with _FontSize_: `18` and **ListView** inside from ***User Interface***.

![](https://raw.githubusercontent.com/cppignite/lessons/master/PoGo/ui(1).PNG)

Now, we put another **Button** with:
* _Width_: `fill parent`
* _Enabled_: `false`
* _FontSize_: `16`
* _Text_: `Capture!`

Now we put another **Label** from ***User Interface*** with:
* _Width_: `fill parent`
* _FontSize_: `18`
* _Text_: `[blank]` 

Finally we put a **Web Viewer** from ***User Interface*** with:
* _height_: `250px`
* _width_: `250px`
* _homeURL_: `about:blank` 

![](https://raw.githubusercontent.com/cppignite/lessons/master/PoGo/ui(2).PNG)

## Block Logic Editor
First, we will have 5 **Global Variables**:
* _QRCodeList_: `List`
* _capturedList_: `List`
* _QRCode_: `String`
* _groupName_: `[YOUR GROUP NAME HERE]`
* _pokemonName_: `String`

![](https://raw.githubusercontent.com/cppignite/lessons/master/PoGo/blocks(1).PNG)

### 1. QRCode Scanner
We want the app to scan the QRCode when we press the Scan **Button**.
```
    if (Scan Button Pressed) {
        doScan();
    }
```
Then when the scan is finished, we want to use the results to *query* the _QRCodeDB_ when:
```
    if (in list already) { //already have this Code in the list
        showMessage("You already caught this!");
    } else if (result is not empty) { //if the user didnt cancel
        queryDB();
    } else {
        //do nothing.
    }
```

![](https://raw.githubusercontent.com/cppignite/lessons/master/PoGo/blocks(2).PNG)

### 2. DataBases
After we get results from _QRCodeDB_, we will:
* Show the name of the Pokemon
* Using the name, *query* the image of the Pokemon from _PictureDB_
* _Enable_ the capture **Button**


![](https://raw.githubusercontent.com/cppignite/lessons/master/PoGo/blocks(3).PNG)


After we get results from _PictureDB_:
1. Decode the *URL*
2. Go to the page using _PictureViewer_
```
    encoded URL from DB: goo.gl|[******]
    correct URL: https://goo.gl/******
```

![](https://raw.githubusercontent.com/cppignite/lessons/master/PoGo/blocks(4).PNG)
 
### 3. Capture Button
Now we can click on the capture **Button**!
When it's clicked:

* we add the Pokemon to the list of captured Pokemon!
* we add the QRCode to the list of QRCode so we don't catch it again.
* we store our score
* we update the list on the screen
* we reset the picture, the name and the button.

```
    if (capture button clicked) {
        capturedList.add(pokemonName);
        QRCodeList.add(QRcode);
        storeScore();
        updateListView();
        reset();
    }
```

![](https://raw.githubusercontent.com/cppignite/lessons/master/PoGo/blocks(5).PNG)

### 4. When we pick something from the **ListView**:
We want to show the picture and the name again

```
    if(an item is selected in the list) {
        showPicture();
        showName();
    }
```

![](https://raw.githubusercontent.com/cppignite/lessons/master/PoGo/blocks(6).PNG)
