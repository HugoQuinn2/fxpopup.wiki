# Thumbnail Image
A `ThumbnailImage` is an [ImageView](https://docs.oracle.com/javase/8/javafx/api//javafx/scene/image/ImageView.html) that when clicked, the same image will be displayed with 80% of the width of the screen.

> When you click on the Thumbnail Overlay, the image is removed

## Contrcutors

### `ThumbnailImage()`

Creates an empty thumbnail image, the thumbnail will not be displayed until set `setThumbImage()` and `ImageView`.

### `ThumbnailImage(String s)`

- Params
    - `s`: The path or url that will be displayed on thumbnail and `ImageView`.

Creates thumbnail image, a thumbnail will be displayed when a user click on `ImageView`

### `ThumbnailImage(Image image)`

- Params
    - `image`: The image that will be displayed on thumbnail and `ImageView`.

Creates thumbnail image, a thumbnail will be displayed when a user click on `ImageView`

## Example usage
### Quick start
```java  
ImageView imageView = new ThumbnailImage("https://shorturl.at/Ymi2B");
ImageView imageView2 = new ThumbnailImage("https://shorturl.at/1Lr99");
ImageView imageView3 = new ThumbnailImage("https://shorturl.at/cSuFt");
ImageView imageView4 = new ThumbnailImage("https://shorturl.at/SNygg");

imageView.setFitWidth(150);
imageView2.setFitWidth(150);
imageView3.setFitWidth(150);
imageView4.setFitWidth(150);

imageView.setPreserveRatio(true);
imageView2.setPreserveRatio(true);
imageView3.setPreserveRatio(true);
imageView4.setPreserveRatio(true);

root.getChildren().addAll(imageView, imageView2, imageView3, imageView4);
```

<p align="center">    
 <img src="https://media2.dev.to/dynamic/image/width=1000,height=420,fit=cover,gravity=auto,format=auto/https%3A%2F%2Fdev-to-uploads.s3.amazonaws.com%2Fuploads%2Farticles%2F51jcrh1wiaw8nqwckllf.gif" alt="example"> </p>