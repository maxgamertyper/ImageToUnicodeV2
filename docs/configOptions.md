# 📄 Configuration Options

ImageToUnicodeV2 supports extensive customization that you can configure in the JSON file. Descriptions of these options are also next to their value settings

To see an example configuration, see the [Example Configuration File](../ExampleImageToUnicodeConfig.json)


## 📚 Quick Links:

* [README](../README.md)
* [Example Configuration](../ExampleImageToUnicodeConfig.json)
* [Configuration Table](#-key-table)
* [Walkthrough](#-walkthrough)

## About Configuration

When the configuration file has the value set (i.e not `null`), you will not be prompted for input about the file.

If the value is set to `null`, you will be prompted with a pre-set question asking what that value should be set to.

For most run-time customization, set everything to null.


## 🔐 Key Table

| Option Name | Value Type | Description |
| :---: | :---: | ---: |
| InputDirectory | String | The code will read from this directory for input files (conversion tables, images, etc.). |
| OutputDirectory | String | The code will output processed items into this directory (frames, images, etc.). |
| DataDirectory | String | Working directory used by the application. |
| IsImageFile | Bool | States whether the input is an image or video file. |
| ImageOrVideoFile | String | Name or location of the image or video to convert. |
| FontFile | String | Font file used to generate a conversion table. |
| CreatingDatatable | Bool | Determines whether to generate a datatable from a font file. |
| DatatableFile | String | Existing JSON conversion table to use instead of generating one. |
| DatatableStep | Integer | Controls the sampling step when generating a conversion table. Smaller steps provide greater accuracy but take longer to calculate. |
| NormalFileOutput | String | Output destination for the normal brightness representation. |
| InvertedFileOutput | String | Output destination for the inverted brightness representation. |
| InvertBrighntess* | Bool | Determines whether brightness values should be inverted. |
| BothBrightnesses** | Bool | Working directory used by the application |
| IsDisplayingPrecached | Bool | Determines whether to play previously generated video output or generate new data. |
| PrecachedVideoDirectory | String | Directory containing precalculated video data. |
| DisplayTxtFile | String | Text file used to display precalculated video output. |
| DisplaySpeedFPS | Integer | Playback speed for precalculated videos. |

\* I know this is a typo, but I'm just updating the readme currently

** BothBrightnesses will override InvertBrighntess and call both


## 🚶 Walkthrough

The following examples demonstrate some of the basic functionality of ImageToUnicodeV2.


### 1. Converting an Image

1. Launch the application using the provided `.bat` file.
2. Select image conversion when prompted.
3. Specify the image you want to convert.
4. Select an existing conversion table or use the default.
5. Choose an output location and run the conversion.

The resulting text file contains a Unicode representation of the original image.


### 2. Using a Custom Font

ImageToUnicodeV2 can generate conversion tables from custom font files.

1. Set `CreatingDatatable` to `true`.
2. Specify the desired font using `FontFile`.
3. Adjust `DatatableStep` if desired.
4. Run the application to generate the conversion table.
5. Set `CreatingDatatable` to `false` and specify the generated table using `DatatableFile`.

The generated table can now be reused for future conversions without recalculating it.

> Make sure to change your Notepad or Notepad++ font when doing this, or else it will look wrong


### 3. Inverting Brightness

The brightness mapping can be inverted to produce an alternative representation of an image.

- Set `InvertBrighntess` to `true` to invert the brightness mapping.
- Set `BothBrightnesses` to `true` to generate both normal and inverted outputs.

This allows you to experiment with different representations without changing the original image.


### 4. Converting a Video

Video conversion works similarly to image conversion, but processes individual frames.

1. Select video conversion when prompted.
2. Specify the video file.
3. Configure the conversion table and output settings.
4. Run the conversion.

You can also precalculate video output and play it back later using the precalculated video settings.
