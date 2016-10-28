# Overview
In this lesson we will be performing string manipulation. This will allow us to change each character of a string into some other character, allowing us to encrypt/decrypt our string.

# New Concepts
### Procedures
Sometimes we want to reuse code over multiple places. Although we could copy and paste code blocks, it is not the ideal way to reuse code because it makes our code look more complicated than it really is. Procedures allow us to only use code blocks once and reuse them wherever we want with one block.

![Procedure](https://github.com/cppignite/lessons/blob/master/FirebaseChat/img/procedure.png)

### String Manipulation
We will need to use several blocks to be able to perform certain operations with our text strings.

* Join - allows us to put two text strings and combine them into one. e.g "Te"+"xt" = "Text"
![Concatenate](https://github.com/cppignite/lessons/blob/master/FirebaseChat/img/concatenate.png)
* Starts at - allows us to find where a certain character starts in a text string. For example, if we had the text string "Text", 'T' would be at position 1, 'e' would be at position 2, 'x' would be at position 3, 't' would be at position 4. If we wanted to know the position of "T', we would get the number 1.'

![Index_Of](https://github.com/cppignite/lessons/blob/master/FirebaseChat/img/index_of.png)
* Length - This gives us the length of the string. So, if we had the string "Text", the length would be 4 because it has 4 characters.

![Length](https://github.com/cppignite/lessons/blob/master/FirebaseChat/img/length.png)
* Segment - This allows us to cut the string from some position of a certain length. In this block example, we would take the "Text" string and cut the string starting at 1, which means our segment will start at 'T' since 'T' is in position 1. The second part of this segment block is to cut a certain length and in our example, we want our cut string to be of length 1. So since 'T' is in position 1 and of length 1, our new cut string is 'T'.

![Substring](https://github.com/cppignite/lessons/blob/master/FirebaseChat/img/substring.png)


# Let's Get Started!
### User Interface Designer:
We will need  a text box, two buttons, a ListView, a Firebase component, and a Clock component.
![DesignerView](https://raw.githubusercontent.com/cppignite/lessons/master/FirebaseChat/img/DesignerView.png)

### Firebase Properties
In the Designer view, under Firebase Properties, use these values for FirebaseURL and ProjectBucket.

FirebaseURL:
`https://cpp-ignite.firebaseio.com/`

ProjectBucket:
`Chat_App`

![FirebaseProperties](https://raw.githubusercontent.com/cppignite/lessons/master/FirebaseChat/img/FirebaseProperties.png)

### Logic :
#### SendButton Setup
1. Create an event handler for the SendButton (SendButton .Click)
2. Use the Firebase StoreValue block to store the Text from the MessageBox as the value. For the tag, use the SystemTime from the clock component.
3. After the Firebase StoreValue, reset the MessageBox to " " so the user can enter the next message. The " " block can be found under Text.

#### MessagesList Setup
1. Initialize a list to store the messages to an empty list.
2. Inside a Firebase DataChanged block, add the message Value to the list variable you initialized in step 1(hover your mouse over 'value' to find the 'get value' block). Note: be sure to add the new messages to the start of the list, not the end (hint: use index 1)
![ListInsert](https://raw.githubusercontent.com/cppignite/lessons/master/FirebaseChat/img/ListInsert.png)
3. Set the MessageList to the message variable. This will ensure that the UI actually updates with the new messages.

#### TEST
You should be able to send and receive messages.

# Stretch Goals:
1. Make your app play a sound every time you send or receive a message.
2. Make you app speak the new incoming messages.
3. Instead of just showing the message, show the system time, then the message in the format TIME: MESSAGE

# External References:

# [APK Download](https://github.com/cppignite/lessons/raw/master/FirebaseChat/completed/FirebaseChat.apk)
