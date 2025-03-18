

# Message
<p align="center">  
  <img src="https://github.com/user-attachments/assets/85e0a9a0-2bbb-4b17-9199-131bfb2ef7db" alt="Logo">  
</p>  

A `Message` is an [HBox](https://docs.oracle.com/javase/8/javafx/api/javafx/scene/layout/HBox.html) object that has the objective of showing a text that stands out from the others, its style changes depending on the type of message to be shown, by default it is shown with `MessageType.NONE`, `INFO`, `SUCCESS`, `ERROR`, `WARNING` can be used, if a `duration` time is added, it is eliminated  by itself just when the message is on a [Scene](https://www.bing.com/search?q=javafx%20Scene&cvid=21c7baf3822a4fa082940722128ff845&gs_lcrp=EgRlZGdlKgYIABBFGDkyBggAEEUYOTIGCAEQRRg7MgYIAhAAGEAyBggDEAAYQDIGCAQQABhAMgYIBRAAGEAyBggGEEUYPDIGCAcQRRg8MgYICBBFGDwyCAgJEOkHGPxV0gEIMjA1M2owajSoAgiwAgE&FORM=ANAB01&PC=U531)

> When the mouse is over the Message, the duration of the Message stops.

## XML Structure.
```
Message (.message)
├── Pane (.message-indicator)
├── VBox (.message-content-container)
│   ├── Label (.message-title)
│   └── Label (.message-context)
└── Button (.message-close-button)
```

## Contructors

### `Message(String title)`

- Params:
  - `title`: the title to displayed.

Create a message with custom title, empty context and default message type <code>MessageType.NONE</code>, the message will not be deleted by itself

### `Message(String title, MessageType messageType)`

- Params:
  - `title`: the title to displayed.
  - `messageType` : the message type to displayed: `.info`, `.success`, `.warning` and `.error`.

Create a message with custom title, empty context and custom message type, the message  will not be deleted by itself.

### `Message(String title, MessageType messageType, int duration)`

- Params:
  - `title`: the title to displayed.
  - `messageType` : the message type to displayed: `.info`, `.success`, `.warning` and `.error`.
  - `duration`: the duration before the message is deleted by itself.

Create a message with custom title, empty context and custom message type. The message wil be deleted by itself after `duration`.

### `Message(String title, String context)`

- Params:
  - `title`: the title to displayed.
  - `context`: the context to displayed.

Create a message with custom title, context and default message type <code>MessageType.NONE</code>, the message  will not be deleted by itself.

### `Message(String title, String context, MessageType messageType)`

- Params:
  - `title`: the title to displayed.
  - `context`: the context to displayed.
  - `messageType` : the message type to displayed: `.info`, `.success`, `.warning` and `.error`.

Create a message with custom title, context and message type, the message will not be deleted by itself.

### `Message(String title, String context, MessageType messageType, int duration)`

- Params:
  - `title`: the title to displayed.
  - `context`: the context to displayed.
  - `messageType` : the message type to displayed: `.info`, `.success`, `.warning` and `.error`.
  -  `duration`: the duration before the message is deleted by itself.

Create a message with custom title, context, message type and duration. The message wil be deleted by itself  after `duration`.

## Exceptions
| Type | Condition | Message |  
|--|--|--|  
| `IllegalArgumentException` | `duration < 0` | The duration cannot be less than 0 |  

## Example usage

### Quick start
Let's say you are creating an application that when a new record is generated or a user sends you a message, you want to notify the user, you can create a simple message and display it with `FxPopup`

```java 
// Implement FxPopup to your project  
import io.github.hugoquinn2.fxpopup.controller.FxPopup;  
import io.github.hugoquinn2.fxpopup.control.Message;  
  
FxPopup fxPopup = new FxPopup;  
  
// Create your message  
Message notificationUser = new Message(  
"NEW MESSAGE", // Title  
"Hugo says: " + latestMessage, // Context  
MessageType.NONE, // No styles  
10 // Duration on Scene  
);  
  
// Display Message  
fxPopup.add(notificationUser);  
```  

<p align="center">  
  <img src="https://github.com/user-attachments/assets/53b0f1c3-ec31-4e85-b4fb-5736fa689f2e" alt="Example">  
</p>  

### Implements customisation.

You can extract a component, move it, or edit it at will, and all styles are added to the main `Scene`, so by following the class structure, you can apply any `CSS` styles.

For example, we're going to implement [Ikonli](https://kordamp.org/ikonli/) to add icons to messages.

#### Example 1.

```java  
FxPopup fxPopup = new FxPopup;  
  
Message notificationUser = new Message(  
 "NEW MESSAGE", // Title "Hugo says: " + latestMessage, // Context MessageType.NONE, // 10 // Duration on Scene);  
  
FontIcon icon = new FontIcon("bi-bell");  
notificationUser.getTitle().setGraphic(icon);  
  
// Display Message  
fxPopup.add(notificationUser);  
```  

<p align="center">  
  <img src="https://github.com/user-attachments/assets/0520a9fd-ca33-494f-b071-f74ca7eb80e3" alt="Example">  
</p>  

#### Example 2.

```java  
FxPopup fxPopup = new FxPopup;  
  
Message notificationUser = new Message(  
 "NEW MESSAGE", // Title "Hugo says: " + latestMessage, // Context MessageType.NONE, // 10 // Duration on Scene);  
  
// Remove default message indicator  
notificationUser.getChildren().remove(  
 notificationUser.getMessageIndicator());  
  
// Create your own component  
FontIcon icon = new FontIcon("bi-bell");  
icon.setIconSize(25);  
  
VBox newMessageIndicator = new VBox(icon);  
newMessageIndicator.setAlignment(Pos.CENTER);  
newMessageIndicator.setPadding(new Insets(0, 0, 0, 10));  
  
// Add your component  
notificationUser.getChildren().add(0, newMessageIndicator);  
  
// Display Message  
fxPopup.add(notificationUser);  
```  

<p align="center">  
  <img src="https://github.com/user-attachments/assets/c9c3c72f-e2cf-4d18-9258-ef0d6343a37c" alt="Example">  
</p>