Colors in uEdit are defined by swatches. Any time that you wish to color an object, for example to color the background of a rectangle in yellow, you must select a document swatch for that color and set a relevant reference to it (for example - from the object background color property). The document has a list of all colors used in it through its swatches list. You can add, remove or edit colors to the document using this swatches list. 

In this entry we will review the objects defining colors, discuss at how to define a color and how to access and manipulate the document swatches list.

# XLIMColor and UEditSwatch

A Color in uEdit may be either an RGB color or a CMYK color. It is represented by an object of the class `XLIMColor`, which has the following main properties:

* `mKind` - an Enumerator determining whether color is RGB or CMYK, and sometimes also its role (border, background, etc.). For most users using the `XLIMColor` `isRGB()` or `isCMYK()` should suffice to determine the color type
* `mSeps` - array of 3 or 4 color components, each with value from 0 to 100, specifying the color components for this color.

The constructor for XLIMColor looks like this:

````javascript
XLIMColor(inKind,inSeps,inIsTransparent,inID)
````

For inKind pass either UXLIMAttribute.eColor for RGB or UXLIMAttribute.eUCreateCMYKColor for CMYK.
To provide color values pass inSeps array, which is a 3 or 4 color components array, each with a number from 0 to 100. As an alternative (in which case you will pass null) you can provide an ID of a predefined color (See XLIMColor enumerated values).  The 3rd parameter should almost always be false other than the single case of defining a completely transparent color.

Other than the case of setting a color to a layer, you never create an instance of `XLIMColor`, but rather use the document Swatch list methods to create colors for the document usage.

Another useful method of XLIMColor is `getShadeCSS`. This method returns, for RGB colors, a string that represents it for CSS usage (HTML). This should allow you to recreate the color in HTML, for display purposes (like creating a color palette).

*there are other methods/properties but they are mostly irrelevant other than uEdit internal accounting*.

Most elements of color in uEdit, such as the background color property, or border color property refer to a swatch - `UEditSwatch`, and not to a color - `XLIMColor`.  A Swatch has two aspects - one is RGB and the other is CMYK - represented by two `XLIMColor` objects. This way the swatch may be used both in RGB environment (e.g. web) or CMYK environment (e.g. print). You can access them through the `mRGB` and `mCMYK` properties.

In addition, a swatch has an `mName` member to designate its display name (like `green`) and an `mID` which is a unique ID of this swatch in the document that it belongs to.

`UEditSwatch` objects are not created directly, rather the document swatch list creates them. We will look into that in the next section.

# The Document Swatches List

The document swatch list is available through the `UEditDocument` object `swatchList` property. It is of type `UEditSwatchList`, and provides the following capabilities:

## Iterating the existing swatches

To go through the existing swatches use `getNthSwatch(inIndex)` method, from 0 to the list `length()` (method call!)

There are also the following to find particular swatches by various attributes:

- `getIndexOf(inRGB)` get a swatch index for inRGB. inRGB is a `XLIMColor` structure denoting RGB color values
- `findSwatch(inRGB)`. like `getIndexOf`, but returns the actual swatch, and not the index
- `findNamedSwatch(inName)`, get a swatch by name
- `findSwatchByID(inID)`, get a swatch by ID

Probably the most useful, though, is the following method, allowing you to either find an existing swatch or create a new one, of a set of RGB values:
- `findOrCreateSwatchFromComposite(inRGB,inCMYK)` - looks for a swatch with the input rgb values, and if not creates one (using the optional CMYK values as cmyk equivalent). Returns either the found swatch or new swatch.

`findOrCreateSwatchFromComposite` is perfect for scenarios in your application when you let the user define a new color through RGB colors. This method, in response for the RGB values, will be able to add this color to the document swatches list or return a matching existing one.

removing a swatch that you added is available using `removeCustomSwatch(inSwatch)`. Note that removing a swatch from the list does not remove its references from the document...so make sure to remove them first, or immediately after (you can, for example, change all color references to null or black).