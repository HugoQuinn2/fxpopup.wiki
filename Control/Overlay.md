# Overlay
An `Overlay` is a [Rectangle2D](https://docs.oracle.com/javase/8/javafx/api/javafx/geometry/Rectangle2D.html) with the objective of highlighting a [Node](https://www.bing.com/search?q=javafx%20Node&qs=n&form=QBRE&sp=-1&ghc=1&lq=0&pq=javafx%20nod&sc=8-10&sk=&cvid=6F265E458BA443DF812EC00AD6824650&ghsh=0&ghacc=0&ghpl=) or [Parent](https://docs.oracle.com/javase/8/javafx/api/javafx/scene/Parent.html) hiding the objects behind the main one, by default it will be displayed with `Color.BLACK` and an `opacity` of `0.3`.  The dimensions of the Overlay will be related to its `Parent`.

## XML Strcuture
```  
Overlay (.overlay) 
```
## Contructors

### `Overlay()`

Create an `Overlay` with default background color `Color.BLACK` and default opacity `0.3`.  The overlay will be linked to the root of the scene.

### `Overlay(Color color)`

- Params
    - `color`: The background color

Create an `Overlay` with custom background color and default opacity `0.3`.  The overlay will be linked to the root of the scene.

### `Overlay(double opacity)`

- Params
    - `opacity`: The opacity value.

Create an `Overlay` with default background color `Color.BLACK` and custom opacity.  The overlay will be linked to the root of the scene.

### `Overlay(Color color, double opacity)`

- Params
    - `color`: The background color.
    - `opacity`: The opacity value.

Create an Overlay with custom background color and custom opacity.  The overlay will be linked to the root of the scene.

## Example Usage

Overlays have many uses, it depends a lot on the user's use, a very common use is in pop-up windows and hover overlays for images.

### Hover Overlay
```java  
// Create Overlay Hover components  
Overlay overlay = new Overlay();  
Label header = new Label("Estero el Salado");  
Label description = new Label("The most important natural area in the municipality of Puerto Vallarta will grow by 23%, which represents great news for the environment.");  
ImageView imageView = new ImageView("https://img1.wsimg.com/isteam/ip/1ccabf37-c5f9-4a11-99bd-e3e4ba19374c/Estero-El-Salado-4-1024x683.jpg");  
  
// Create Overlay Hover structure  
VBox overlayContentContainer = new VBox(header, description);  
StackPane hoverOverlay = new StackPane(overlay, overlayContentContainer);  
StackPane hoverImage = new StackPane(imageView, hoverOverlay);  
  
// Apply styles  
hoverOverlay.setVisible(false); // By default, the overlay hover can't be visible  
overlayContentContainer.setAlignment(Pos.CENTER);  
overlayContentContainer.setPadding(new Insets(15));  
overlayContentContainer.setSpacing(10);  
hoverOverlay.setAlignment(Pos.CENTER);  
imageView.setFitWidth(500);  
imageView.setPreserveRatio(true);  
hoverImage.setMaxWidth(500);  
hoverImage.setStyle("-fx-effect: dropshadow(gaussian, rgba(0, 0, 0, 0.5), 20, 0.5, 0, 5);");  
  
header.setFont(Font.font("Arial", FontWeight.BOLD, FontPosture.REGULAR, 18));  
description.setFont(Font.font("Arial", FontPosture.REGULAR, 16));  
description.setWrapText(true);  
header.setTextFill(Color.WHITE);  
description.setTextFill(Color.WHITE);  
  
// Apply listener to Hover Image  
hoverImage.hoverProperty().addListener((obs, wasHover, isHover) -> {  
  if (isHover)
      hoverOverlay.setVisible(true);  
  else 
      hoverOverlay.setVisible(false);  
});
```

<p align="center">  
  <img src="https://github.com/user-attachments/assets/e02a71a6-fd6b-47f8-90c6-5096d2f72026" alt="Logo">  
</p> 