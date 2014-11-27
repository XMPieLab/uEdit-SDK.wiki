Boxes are containers of graphics in uEdit. Boxes are placed on pages and in turn may contain, text, image or primitives (uEdit supports lines and rectangular fills at this point). Boxes may also be placed in text, in which case the box position is not set, but rather is moving according to the text content before it. In this case, the box is called an "inline" and it is placed in an "anchor" that floats in the text.

This entry contains general information about boxes, regardless of their particular content. Separate entries exist for images, text and line boxes.

# Position and Dimensions

The position and dimensions of a box are controlled with:
 
- `top`,`left` - Position of box. 0,0 is the top left of the page, going down and to the right from there.
- `width`,`height` - Dimensions of box.

Properties may be read or set for image and text boxes. For boxes that contain lines, use `x1`,`y1`,`x2`,`y2` for setting position and dimensions, however you can still use `top`,`left`,`width` and `height`.

If you code width to manipulate the position and dimensions regardless of the box types, and you don't wish to have a different implementation for lines than for other boxes, use the following methods of a box (in fact...better use them in general):

- `moveBy(inX,inY)` - move a box position by (`inX`,`inY`)
- `heightenTo(inHeight)` - set the box height to `inHeight`
- `widenTo(inWidth)` - set the box width to `inWidth`

# Layer and Parent

The parent of the box may be retrieved through the `parent` property. It may be the page that owns it, or it may be an Anchor Mark (of type `UEditAnchorMark`) in case of an inline box. You can differ inline boxes from page boxes by using the `isInline` method. 

The layer of the box is set with `layer` property. It is OK to set a layer, which will carry out layer change. This is not true for `parent`, which should be used as read-only.

# Transformation

A box may be rotated, scaled or skewed. To achieve this, manipulate its `transformation` property. `transformation` is a 6 numbers array describing a 2D transformation matrix. Note that if you are familiar with the `transformation` property of XLIM, it is a bit different from uEdit, as uEdit uses the notion of HTML top left axis system, while XLIM uses bottom, left Cartesian system. The parser and writer objects that go between XLIM and `UEditDocument` implement this change.

It is normal that the 2 last digits are 0, as they represent translation which is best described by the coordinates of the box instead (top/left).

# Fill and Border

The background of the box may be a certain solid color. You can control this color by using two properties:

1. `backgroundColor` - a `UEditSwatch` object defining a color. Use null for 'no fill'.
2. `backgroundShade` - The percentage of color to be applied. A number between 0 and 100.

The `UEditSwatch` instance defines a color and is registered in the document color list. uEdit follows InDesign in requiring that all colors used in the document are defined as "Swatches", and that any usage simply refers to such an object. Information about the document swatch list can be found in [[Document Color List]]

Similarly, there can also be a solid border. It will also have a color and a shade, and in addition also weight:

1. `borderColor` - a `UEditSwatch` object defining a color. Use 'null' for no border
2. `borderShade` - The percentage of color to be applied. A number between 0 and 100.
3. `borderWeight` - The width of the border. '0' means no border.

A border may be void if either the color is 'null' or width is '0'. Use `getEffectiveWeight()` and `hasBorder()` methods of a box to determine the weight of the border (also considering whether the color is 'null', in which case it will be 0) and whether there's a border.

It is important to note that if there is a border to a box, then the box dimensions INCLUDE the border. For example, if a box has a border with weight of 2, and its width is 40, then the box internal width would be 40-2*2 = 36, and this will be the place where the content is placed (for example, its text). [i'm multiplying by 2 because the border is from both sides of the box].

# Box Type

A box may be either empty, contain an image, contain text, or a line.
What determines this is the `type` property. `type` may be one of:

````javascript
UEditBox.eTypeText = 0;
UEditBox.eTypeGraphic = 1;
UEditBox.eTypeLine = 2;
UEditBox.eTypeUnkown = 3;
````

The type of the box mainly specifies which other properties of the box are relevant (like `textContent` for text box), as well as its appearance when it is empty.

# Getting to All the Boxes of the Document

For some tasks you may be required to loop all boxes of the document. For this purpose, note that there are both boxes that are on page, and those that are inline boxes in text. You can get to both of them through the document object. Use the following code segment to perform such an iteration:

````javascript
function enumAllBoxes(inDocument,callback)
{
	inDocument.getPages().forEach(function(inPage)
	{
		inPage.boxes.forEach(callback);
	});

	inDocument.texts.forEach(function(inText)
	{
		inText.stream.forEach(function(inMark)
		{
			if(inMark instanceof UEditAnchorMark)
				callback(inMark.content);
		});
	});
}

````