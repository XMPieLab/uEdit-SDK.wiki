It is quite common that Documents has images and text.   
Images are normally not contained in the document, but rather are referenced by name. The same goes for fonts that are used in text - they are referred to by family name and face (style) name but the font itself is not contained in the document. In order to display both properly, uEdit needs to have the knowledge of how to map a reference to an actual image or font. 

The following chapter explains how to setup images and fonts with the required mapping.
An example for a ready site that show image and font mapping is available [here](https://github.com/XMPieLab/uEdit-SDK/tree/master/Resources%20Reference).

# Mapping images

Image content is represented in `UEditDocument` document objects by an object of type `UEditImage`. `UEditImage` objects have a property named `imageURLSource` which (unlike what its name may suggest) is the reference to an image. It can be any string that represents an image name.

When UEdit shows a `UEditImage` object it consults this property and maps it to a URL using the mapping defined by the user.

The mapping should be defined before UEdit needs to show the image. Normally this is done prior to document loading, for images that are referenced in the document. A web site may require adding image mappings to UEdit after the document is loaded, such as in the case of allowing the user to upload images from the disk or mobile device to place in the document. In those cases it is OK to add mapping for images later, once the image is loaded, as long as it is done prior to when the image is actually placed.

## `addImageMapping`

Adding a new image mapping is done with the `addImageMapping` method. For example:    

````javascript
uEditObject().addImageMapping('logo','./document/otherImages/xmpieLogo.jpg');
````

In this example the image label `logo` is associated with the image in the URL `./document/otherImages/xmpieLogo.jpg`. This means that any time that UEdit has to show an image which `imageURLSource` is `logo` it will use the URL mapped to it.

## `setImageMappingMethod`

As an alternative to using `addImageMapping` you may want to define a general purpose function that returns the image URL for any label. To do this use `setImageMappingMethod` which accepts a function that gets a label and returns a URL. For example:

````javascript
uEditObject().setImageMappingMethod(
	function(inImageLabel)
	{
		// check if starts with "resources" or "Resources"
		if(!inImageLabel.match(/^[r|R]esources*/))
			return null;

		// if so, grab the last item in the label and find it in "document/resources/"
		var labelItems = inImageLabel.match(/\/?[^\/]+/g);
		if(labelItems)
			return '/document/resources/' + labelItems[labelItems.length-1];
		else
			return null;
	});

````

The code defines a function that receives an image name in the form of `Resources/XXXX` and returns a URL for an image which is `/document/resources/XXXX`. This example is good for cases when XLIM documents are used, in which case the *static* images appear in that form, and they are know in advance so they can be placed in a particular location, like in this case under document/resources/ site folder.    
Note that null is returned in case the mapping fails.  

Note - it is OK to use both methods of mapping together. If this is the case than first the function is called. If it returns a non-null then this is used as the image URL, otherwise the singular mappings are consulted.

## Image usage guidelines

UEdit relies on browser support for images. However it is supposed to represent images that are used in print. to avoid possible issues with this gap of capability, use the following guidelines for images:

1. For print a normal case is for an image to be 600 DPI. For a web site this would be too much and a 72 DPI resolution is sufficient, for the same given physical size. As such, it is a good practice NOT to use the exact same image that goes for print in uEdit, but rather a reduced version.
2. Some JPG and TIFF images do not define a physical size. InDesign, in those cases has some choice of how to define a physical size to the image. UEdit needs to receive an image representative that has the same physical size, so that rotating, scaling and other transformation are represented correctly.
3. Some image formats that are supported on print with XLIM are not supported on the browser and vice versa. Make sure to provide correct type of representative for uEdit.

If you are using XMPie uProduce server as a backend for the site hosting UEdit, then uProduce may provide a good image representative for images that are hosted on it through the `getFlashCompatibleVersion` service.

# Mapping fonts

Fonts are represented in UEdit and XLIM by family name and face name. For example, Times New Roman in italics, will be referred to by having a family name of Times New Roman, and face name of Italic.

UEdit needs to know how to map the fonts defined this way to HTML CSS definitions so that they can be displayed. To allow this the user should define font mapping. Similarly to images There are two methods. One adds a single font mapping entry at a time, and the other provides a general purpose method for mapping the fonts.


## `addFontMapping`

To add a new font mapping, use the `addFontMapping` method. For example:

````javascript
uEditObject.addFontMapping(
    {
        fontFamily: 'Arial', 
        fontFace: 'Regular'
    },
    {
        css:
        {
            fontFamily:'Arial'
        }
    });
````

The code defines that any instance of Arial Regular is to be represented by a CSS definition that sets fontFamily to `Arial`.    
The first parameter is a font descriptor object providing `fontFamily` and `fontFace` to describe a single font. The second parameter defines the representative in HTML. It is an object with a single entry `css` that has `fontFamily` to define the CSS font family of the desired font. Optionally you can provide 2 other parameters:

1. `fontStyle` - a CSS font style definition. For browser system fonts use it to denote the specific style/face you are looking for. if dropped, the style is "normal".
2. `fontFace` - Used for fonts that are not provided by the browser. fontFace will define a CSS FontFace rule that refers to an actual font file.

Most of the times you will use `fontFamily` in combination with `fontFace` to guarantee that the font is available with the browser, and not rely on system fonts. The following shows an example to such a definition:

````javascript
uEditObject().addFontMapping(
{
    fontFamily: 'Times New Roman', 
    fontFace: 'Regular'
},
{
    css:
    {
        fontFace: {fontFamily: "Times New Roman Regular", src: './document/fonts/times.ttf'},
        fontFamily: 'Times New Roman Regular'
    }
});
````

Note the `fontFace` part in the 2nd parameter. It is an object with two properties following how CSS FontFace rules are defined:

1. `fontFamily` - the font family to use when referring to this font in the HTML.
2. `src` - a URL for the font file. This, of course, entails that the font should be available in the site.

The `fontFamily` property in the `css` object this time should match exactly the `fontFamily` property in the `fontFace` object. You can choose pretty much whatever font family that you want in this case. A good choice would be to combine the family and face names for this font.

Note that it is OK to create the CSS FontFace rule yourself, in which case only the required `fontFamily` property should be provided.

## `setFontMappingMethod`

As in the case of images you may prefer to work with a general function to provide font mapping. To define such a function call `setFontMappingMethod` with this function. The function should receive a font descriptor object, like the first parameter for `addFontMapping`, and return an HTML description object, like the 2nd parameter of `addFontMapping`.

If both methods are used - single mapping and a function, then the function is consulted first. If it returns a non-null its value is used as the HTML description. If it returns null, the singular mappings are consulted.


