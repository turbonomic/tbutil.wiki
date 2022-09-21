NOTE ---- PLEASE DO NOT USE RELEASE 3.0d - 3.0e WILL BE RELEASED SOON

# Image plugin for TbUtil

*Last updated: 22 Aug 2022*

---

This is NOT a generic image handling plugin, but provides a number of specific features for use by the "healthcheck" tool.

It ONLY handles PNG files.

## Plugin initialisation and shutdown

```
var I = plugin("img-plugin");

I.shutdown();
```

## Supported methods

### load(filename)

Load the specified PNG image file into memory.


### save(filename)

Save the current image to the specified file.

Returns the image size as per `getSize()`.


### getSize()

Gets the size of the current image.

Returns an object containing fields `h` (for the height) and `w` (for the width).


### autoCrop()

Removes white space from the edges of the image, shrinking it in the process.


### deleteVerticalBars()

Tries to remove redundant vertical stripes of white space from inside the image to reduce it's width.


### maxHeight(height)

Trims the image to be no more than the specfied height.

Returns `true` if the image changed, otherwise `false`.


### createStatusBar(info)

Creates a new image that contains a horizontal bar equivalent of the Turbo supply chain rings. The info argument is an object that should contain the following fields..

| Field name | Description |
| ---------- | ----------- |
| normal     | Number of entities in "normal" state |
| minor      | Number of entities in "minor" state |
| major      | Number of entities in "major" state |
| critical   | Number of entities in "critical" state |
| height     | Height of image to be created (also determines the label font size) |
| width      | Width of image to be created |

If you previously loaded an image with `load`, then this will be replaced in memory with the new image created by this call.
