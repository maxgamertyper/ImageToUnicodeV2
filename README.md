# 📨 ImageToUnicodeV2

Convert images and videos into Unicode art using custom fonts.

ImageToUnicodeV2 is a Java application that translates images and videos into text representations using Unicode characters. By analyzing the brightness of an image and mapping it to characters from a selected font, the program recreates visual content entirely through text.

The application supports custom font conversion tables, configurable output settings, brightness inversion, and video processing.

## 📚 Quick Links:

* [Features](#-features)
* [Example](#-example)
* [Getting Started](#-getting-started)
* [Configuration](#-configuration)
* [Configuration Options](/docs/configOptions.md)
* [Custom Fonts](#custom-fonts--conversion-tables)
* [Dependencies](#-dependencies)
* [License](#-license)


## 📖 Features
* **Image Conversion**: Convert images into Unicode text representations.
  * Should support all `ImageIO.read()` formats (JPEG, PNG, BMP, WBMP, GIF, and TIFF)

* **Video Conversion**: Translate video frames into Unicode characters.
  * Should support all the `JCodec` supported formats (MP4, MOV, MKV, etc.)

* **Custom Fonts**: Generate conversion tables from font files, allowing different fonts to produce different visual results.

* **Configurable Conversion**: Adjust conversion accuracy through configurable datatable settings.

* **Brightness Inversion**: Generate normal, inverted, or both brightness representations.

* **Video Precalculation**: Generate and save video output ahead of playback.

* **Configurable Directories**: Specify separate directories for input files, output files, and working data.



## 🧩 Example

See ImageToUnicodeV2 in action:

[Watch the demonstration on YouTube](https://youtu.be/SJtrJHwbB1Q)

Or

[Download the video from this repo](https://github.com/maxgamertyper/ImageToUnicodeV2/blob/main/example.mp4)



## 🫱 Getting Started


### 🏁 Option 1: Pre-built Release
The easiest way to use ImageToUnicodeV2 is through the prebuilt releases.

1) Open the Releases page.

2) Download the latest release.

3) Extract the downloaded files.

4) Run the included .bat file to launch the application.

5) Follow the prompts to configure your conversion.


The releases include a bundled JAR, so you don't need to manage the project's dependencies.


### 🧩 Option 2: Build From Source

**Requirements**

* Java Development Kit (JDK)

* Git (optional, for cloning the repository)

**Clone the repository**:

```
git clone https://github.com/maxgamertyper/ImageToUnicodeV2.git
cd ImageToUnicodeV2
```

**Build the application using Gradle**:

**Windows**

`gradlew.bat shadowJar`

**Linux / macOS**

`./gradlew shadowJar`

The resulting JAR will be located in:

`build/libs/ImageToUnicodeV2-1.3.1.jar`

Run the application:

`java -jar build/libs/ImageToUnicodeV2-1.3.1.jar`



## 📄 Configuration

ImageToUnicodeV2 uses a JSON configuration file to control its behavior.

An example configuration is provided in ExampleImageToUnicodeConfig.json.

Each setting contains a description, data type, and value. Settings with a null value allow the application to request the value when needed.

For a detailed guide on each option see [**Configuration Options**](/docs/configOptions.md/#-key-table)

For a very simple walkthrough see [**Walkthrough**](/docs/configOptions.md/#-walkthrough)


## Custom Fonts & Conversion Tables

One of the key features of ImageToUnicodeV2 is its ability to work with different fonts.

Rather than relying on a fixed set of characters, the application can generate a conversion table from a supplied font file. This allows the program to map image brightness values to characters based on the selected font.

> It is recommended to use a **mono** font, as a non-mono font can create weird distortions in the image. It attempts to auto-correct this, but no guarantees

**Conversion tables** can also be saved as JSON files and reused in future conversions, avoiding the need to recalculate them every time.

The DatatableStep setting controls the sampling resolution used during table generation. Smaller steps allow for more detailed sampling at the cost of additional processing time.



## 🔒 Dependencies

ImageToUnicodeV2 is built with Java and Gradle.

**External libraries**:

* JSON-java – JSON configuration and conversion table handling.

* JCodec – Video processing and frame handling.


## 🔓 License

This project is licensed under the MIT License. See [LICENSE](LICENSE) for details.
