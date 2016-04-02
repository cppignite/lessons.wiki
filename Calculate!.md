# Overview
In this lesson, we will be creating a simple calculator using buttons and math procedures. We will allow the user to enter a series of numbers and operations and evaluate the result as the information is entered.

# New Concepts
### Numbers and Text:
To the left are blocks hold written text and to the right are blocks that represent numerical values.
![NumbersAndText](https://raw.githubusercontent.com/cppignite/lessons/master/Calculator/img/NumbersAndText.png)


### Global Variables: 
 This block is used to create global variables. It takes in any type of value as an argument. Clicking on name will change the name of this global variable. Global variables are used in all procedures or events so this block will stand alone. Global variables can be changed while an app is running and can be referred to and changed from any part of the app.
![GlobalVariables](https://raw.githubusercontent.com/cppignite/lessons/master/Calculator/img/GlobalVariables.png)

### Math:
Yeah its weird...I know. But we do have to teach the computer how to do math. Math blocks allow us to make various mathematical calculations within our app. This includes everything from adding and subtracting to comparing two values to determine which one is larger.
![Math](https://raw.githubusercontent.com/cppignite/lessons/master/Calculator/img/Math.png)

### Procedures:
An App Inventor procedure collects a sequence of blocks together into a group. You can then use the sequence of blocks repeatedly by calling the procedure. If the procedure has arguments, you specify the arguments by using name blocks. When you create a procedure, App Inventor automatically generates a call block and places it in the My Definitions drawer. You use the call block to invoke the procedure by its name. Remember, procedure names in app inventor must be unique so the phone can distinguish between them.
![Procedures](https://raw.githubusercontent.com/cppignite/lessons/master/Calculator/img/ProcedureCreation.gif)


# Let's Get Started
### User Interface Designer:
You can create a simple layout using a 3x5 TableArrangement, feel free to style it however suits your fancy (simply changing the background, and button size can yield similar results to the image on the right). We will also need a label which will display our result and a reset button to clear the calculator.
![LayoutBoth](https://raw.githubusercontent.com/cppignite/lessons/master/Calculator/img/LayoutBoth.png)


Be sure to rename your buttons so we don’t have to go back and forth when were editing in block mode. Luckily if we add them in the correct order, most of them will be named for us.
### Block Logic Editor: 
Before we go over the steps to complete this project, we must understand how the calculator will work. We will keep track of three values using global variables: the value the user typed before the operator, the last operator the user typed, and the current value the user is typing. We will need to set up several procedures and call them when their respective button is pressed.

If the user presses a number, the number should be added to the end of the CurrentValue. There a couple of math concepts we need to understand here. When the user clicks on a number button, the entire value should shift the entire number to the left by one digit and add our new number as the right most digit. For example, if our current value is 244 and the user presses 2 the new value should be 2442. This can be accomplished mathematically by multiplying the current number by 10 and adding the pressed number to the result. 

If the user presses equals, we want to compute the operation they enter setting the current value to the result. 

If the user presses an operator, we want to compute the result using the old value, the new value, and the operator. We want to set the CurrentValue to 0, set the OldValue to the result, and set the operator to the new operator the user just entered.

Using the tools provided:

1. Create 3 procedures (NumberClick, OperatorClick, and Compute)
2. Link your UI to your procedures with calls to .click
3. Display the current value in the Label at the top of the screen
4. Allow the user to clear the calculator with the clear button

# External References:
1. [Variables](http://appinventor.mit.edu/explore/ai2/support/blocks/variables.html)
2. [Math](http://appinventor.mit.edu/explore/ai2/support/blocks/math.html)
3. [Procedures](http://appinventor.mit.edu/explore/ai2/support/concepts/procedures.html)

# Stretch Goals:
1. Create a Quadratic Formula Calculator. Using Math operations and number inputs create a calculator which solves the quadratic equation.
2. Implement negative numbers. Currently the calculator only works with an input of positive numbers. How could we allow negative numbers?
3. Implement the parenthesis operators. This one will require some work and additional research. See pages like [this](http://stackoverflow.com/questions/9785553/how-does-a-simple-calculator-with-parentheses-work), and [this](http://www.paulgriffiths.net/program/c/calc1.php) for more info.

# [APK Download](https://github.com/cppignite/lessons/raw/master/Calculator/completed/calc.apk)