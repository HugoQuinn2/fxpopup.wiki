# Tool Tip
A `ToolTip` is a [VBox](https://docs.oracle.com/javase/8/javafx/api/javafx/scene/layout/VBox.html) object designed to be linked to a specific [Node](https://docs.oracle.com/javase/8//javafx/api/javafx/scene/Node.html). Its purpose is to be displayed only when the hover property of the related node is activated, providing additional information or highlighting details contextually. By default, it will be displayed in `VPos.BOTTOM` and a separation of `10`.

## XML Structure
``` 
ToolTip (.tool-tip) 
├── Label (.tool-tip-label)
```

## Constructors

### `ToolTip(String text, Node nodeFather)`

- Params
    - `text`: To show into tool tip.
    - `nodeFather`: To bound.

Create a `ToolTip` with a text and bound with a `Node`,  by default it is displayed with `VPos.BOTTOM` and a space between  the node bound of `10`

### `ToolTip(String text, Node nodeFather, double space)`

- Params
    - `text`: To show into tool tip.
    - `nodeFather`: To bound.
    - `space`: Between `nodeFather` and `ToolTip`.

Create a `ToolTip` with a text and bound with a `Node`,  by default it is displayed with `VPos.BOTTOM` and custom space between  the node bound.

### `ToolTip(String text, Node nodeFather, VPos vPosDisplay)`

- Params
    - `text`: To show into tool tip.
    - `nodeFather`: To bound.
    - `vPosDisplay`: To displayed.

Create a `ToolTip` with a text and bound with a `Node`,  with custom `VPos` and a `space` between the node bound of `10`.

### `ToolTip(String text, Node nodeFather, VPos vPosDisplay, double space)`

- Params
    - `text`: To show into tool tip.
    - `nodeFather`: To bound.
    - `vPosDisplay`: To displayed.
    - `space`: Between `nodeFather` and `ToolTip`.

Create a `ToolTip` with a `text` and bound with a `Node`, with custom `VPos` and a custom `space` between the node bound.

### `ToolTip(String text, Node nodeFather, HPos hPosDisplay)`

- Params
    - `text`: To show into tool tip.
    - `nodeFather`: To bound.
    - `hPosDisplay`: To displayed.

Create a `ToolTip` with a text and bound with a `Node`,  with custom `HPos` and a `space` between the node bound of `10`.

### `ToolTip(String text, Node nodeFather, HPos hPosDisplay, double space)`

- Params
    - `text`: To show into tool tip.
    - `nodeFather`: To bound.
    - `hPosDisplay`: To displayed.
    - `space`: Between `nodeFather` and `ToolTip`.

Create a `ToolTip` with a text and bound with a `Node`,  with custom `HPos` and `space` between the node bound.

## Example Usage
A `ToolTip` has many uses, in menus, forms or on buttons, it provides additional and contextual information about a UI component, without taking up permanent screen space.

### Social media buttons
```java 
// Create Social media buttons  
Button youtube = new Button();  
Button gitHub = new Button();  
Button twitter = new Button();  
Button whatsapp = new Button();  
  
// Apply styles and icons  
youtube.getStyleClass().add("youtube-button");  
gitHub.getStyleClass().add("github-button");  
twitter.getStyleClass().add("twitter-button");  
whatsapp.getStyleClass().add("whatsapp-button");  
  
youtube.setGraphic(new FontIcon("anto-youtube"));  
gitHub.setGraphic(new FontIcon("anto-github"));  
twitter.setGraphic(new FontIcon("anto-twitter"));  
whatsapp.setGraphic(new FontIcon("anto-whats-app"));  
  
// Create tool tips for buttons  
ToolTip toolTipYoutube = new ToolTip("Youtube", youtube, HPos.LEFT);  
ToolTip toolTipGitHub = new ToolTip("GitHub", gitHub, VPos.TOP);  
ToolTip toolTipTwitter = new ToolTip("Twitter", twitter, VPos.BOTTOM);  
ToolTip toolTipWhatsapp = new ToolTip("Whatsapp", whatsapp, HPos.RIGHT);
```

<p align="center">  
  <img src="https://github.com/user-attachments/assets/ac5cf188-9ca7-4d03-9abf-79aead850f87" alt="example">  
</p>  

### User Card
```java
  // Create User Card  
ImageView userProfileImage = new ImageView("https://th.bing.com/th/id/OIP.gxCrcJ9wcnuS-hppF4l8ggHaHa?rs=1&pid=ImgDetMain");  
  
// Cut user Image to a circle  
userProfileImage.setFitWidth(100);  
userProfileImage.setPreserveRatio(true);  
  
double w = userProfileImage.getFitWidth();  
double h = userProfileImage.getFitHeight();  
double size = Math.min(w, h);  
double x = (w - size) / 2;  
double y = (h - size) / 2;  
double radius = w / 2;  
  
userProfileImage.setViewport(new Rectangle2D(x, y, size, size));  
userProfileImage.setClip(new Circle(radius, radius, radius));  
  
// Make custom Tool Tip  
ToolTip toolTip = new ToolTip("Sophia Martinez", userProfileImage, HPos.RIGHT, 15);  
Label description = new Label("Human Resources Manager, People & Culture Department");  
toolTip.getChildren().addAll(description);  
  
// Apply styles  
toolTip.setMaxWidth(180);  
toolTip.setMinWidth(180);  
toolTip.setAlignment(Pos.CENTER_LEFT);  
  
description.setWrapText(true);  
toolTip.getText().setStyle("-fx-font-weight: bold;");
```

<p align="center">  
  <img src="https://github.com/user-attachments/assets/e6053447-d192-4752-b8d1-21ff948ccbdd" alt="example">  
</p>  