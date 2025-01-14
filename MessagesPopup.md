# Messages popup
![alt text](img/Message_Popup.png)

<p>
To display a message it is necessary to create a <code>Message</code> object, 
by default the messages will be displayed with position <code>Pos.BOTTOM_RIGHT</code>. Message required the params <code>title</code>, <code>MessageType</code> and <code>duration</code> for be displayed, by optional could add <code>context</code>, if you want to show a message with more information.
</p>

```java
// Full Message.
Message exampleMessage = new Message(
        "Title",
        "Context",
        MessageType.SUCCESS, // Message.INFO, Message.WARNING, Message.ERROR
        10  // Duration seconds
);

// Message without context.
Message simpleMessage = new Message(
        "Title",
        MessageType.SUCCESS, // Message.INFO, Message.WARNING, Message.ERROR
        10  // Duration seconds
);

fxPopup.add(exampleMessage);
fxPopup.add(simpleMessage);
```

## Change message position.
<p>To change the position of a message you can use the command <code>fxPopup.add(message, pos)</code>, Example:</p>

```java
// Tops pos
fxPopup.add(exampleMessage, Pos.TOP_LEFT);
fxPopup.add(exampleMessage, Pos.TOP_RIGHT);

// Bottom pos
fxPopup.add(exampleMessage, Pos.BOTTOM_LEFT);
fxPopup.add(exampleMessage, Pos.BOTTOM_RIGHT);

// Center pos
fxPopup.add(exampleMessage, Pos.CENTER_LEFT);
fxPopup.add(exampleMessage, Pos.CENTER_RIGHT);

```

## Add action event to message.

<p>The functionalities of a message are not limited to simple plain text, it requires important actions. These actions can be added directly to the Message getting the parent Message.</p>

```java
Message message = new Message("Just a message", MessageType.INFO, 3);
// Example mouse clicked on message action.
message.getParent().setOnMouseClicked(mouseEvent ->{
        /*You code*/
});

fxPopup.add(message);
```

## Default message structure.

```ascii
VBox (#messageBody)
├── HBox
│   ├── Pane (#alertPane)
│   ├── VBox
│   │   ├── Label (#messageTitle)
│   │   └── Label (#messageContext)
│   └── Button (#buttonCloseMessage)

```