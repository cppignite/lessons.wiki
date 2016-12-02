# Overview
In this lesson, we will create a simple Pokédex using firebase, a web viewer, and some UI elements. We will scan some secret hidden codes around the campus and fill up our Pokédex!

# Let's Get Started
## User Interface Designer
First, lets set up our **Invisible Components**!

`FirebaseDB` under ***Experimental***:
* _QRCodeDB_
* _PictureDB_
* _CapturedDB_

`Barcode Scanner` under ***Sensors***:
* _QRCodeScanner_

![](https://raw.githubusercontent.com/cppignite/lessons/master/PoGo/ui(0).PNG)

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

### 1. Scanner