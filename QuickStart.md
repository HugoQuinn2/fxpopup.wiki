
<p align="center">
  <a href="https://github.com/HugoQuinn2/fxpopup">
    <img src="img/FxPopup.png" alt="Logo">
  </a>
</p>

<p>
FxPopup is a <a href = "https://openjfx.io/">JavaFX</a> library that simplifies the creation of automatic forms
and popup messages with minimal effort. With just a single line of code developers can generate dynamic forms or display messages, while maintaining the flexibility to use custom views for both functionalities.
</p>

<p>
Seamlessly injects XML code into a JavaFX application to display 
notifications to the user. To function correctly, the main container of 
the application must be a <a href = "https://docs.oracle.com/javase/8/javafx/api/javafx/scene/layout/StackPane.html"><b>StackPane</b></a>. 
If your root parent is not a StackPane, <b>FxPopup will automatically wrap 
your <a href = "https://docs.oracle.com/javase/8/javafx/api/javafx/scene/Scene.html">root</a> element in a StackPane to ensure compatibility.</b>
</p>

![Java 17+](https://img.shields.io/badge/Java-17+-blue) ![Maven Central](https://img.shields.io/maven-central/v/io.github.hugoquinn2/fxpopup?label=Maven%20Central) ![License](https://img.shields.io/badge/License-MIT-green)

## Adding FxPopup to your project.

[Download](https://github.com/HugoQuinn2/fxpopup/releases) the last release or add with [Maven](https://mvnrepository.com/artifact/io.github.hugoquinn2/fxpopup) or Gradle.

### Maven
```xml
<dependency>
    <groupId>io.github.hugoquinn2</groupId>
    <artifactId>fxpopup</artifactId>
    <version>1.0.0</version>
</dependency>
```
### Gradle
```groovy
repositories {
    mavenCentral()
}

dependencies {
    implementation 'io.github.hugoquinn2:fxpopup:1.0.0'
}
```

## Export model form to FxPopup.

<p>
If you want to display automatic forms, FxPopup requires access to the form's model and validation class. To achieve this, export the relevant modules to FxPopup at your <code>module-info.java</code> as shown in the following example:
</p>

```java
module your.app {
    requires fxpopup;
    
    opens your.app.forms to fxpopup;
    opens your.app.formsController to fxpopup;
}
```

# Change Theme

<p>
FxPopup by default use <code>SYSTEM</code> theme, but you can force <code>LIGHT</code> or <code>DARK</code> theme in forms and popup with <code>setTheme(Theme)</code>, example: </p>

```java
fxPopup.setTheme(Theme.DARK);
```