# Overview
In this lesson, we will be creating an app that reads temperature data from a server and displays the data in real-time to simulate a thermostat. We will allow the user to manually manipulate the data with the use of buttons as well.

# Let's Get Started
## User Interface Design
First, we set the AlignHorizontal property of the screen to be 'Center' so that everything will be centered (this step is optional).

![](https://s31.postimg.org/sx405y21n/Capture.png)

Next, we insert a button, followed by a HorizontalArrangement (which can be found under the 'Layout' section of the 'Palette' panel). Then we'll add 2 more buttons inside of that horizontal arrangement. Finally, we'll add a FirebaseDB component (found under the 'Experimental' section of the 'Palette' panel) by dragging it into the screen.



Now we rename the buttons so that we won't get confused about their purpose later on. Rename Button1 to 'TempLabel', Button2 to 'DecreaseButton', and Button3 to 'IncreaseButton'. To rename the components, simply click on the component and then click the 'Rename' button.



Now it's time to configure the properties of the components so that the display is more user-friendly. The properties of each component can be found under the 'Properties' panel after clicking on a component. First we'll start by changing the Height and Width properties of the TempLabel button to both be 'Fill parent'. Then let's uncheck the Enabled box (this will be explained later), set the FontSize to 20, and check the FontBold box. Next we'll change the Text property of the TempLabel to say "Temperature". For the DecreaseButton and IncreaseButton, set the FontSize to 20, set the font to be bold, but leave the Enabled box checked. These buttons won't need to be resized either. After doing all of this, your screen should look like this.




## Block Logic Editor