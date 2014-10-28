It is quite common for a uEdit  document to display images and text.   
Normally, images are not contained in the document, but are rather referenced by name. The same goes for fonts that are used in text: they are referred to by a family name and a face (style) name but the font itself is not contained in the document. In order to display both images and fonts properly, uEdit needs to know how to map a reference to an actual image or font. 

The following chapter explains how to set up images and fonts with the required mapping.
An example for a ready site that shows image and font mapping is available [here](https://github.com/XMPieLab/uEdit-SDK/tree/master/Resources%20Reference).

# Mapping Images

Image content is represented in `UEditDocument` document objects by an object of type `UEditImage`. `UEditImage` objects have a property named `imageURLSource` which (unlike what its name may suggest) is the reference to an image. It can be any string that represents an image name.

When uEdit shows a `UEditImage` object it consults this property and maps it to a URL using the mapping defined by the user.

The mapping should be defined before uEdit needs to show the image. Normally, this is done prior to document loading, for images that are referenced in the document. A website may require adding image mappings to uEdit after the document is loaded, such as in the case of allowing the user to upload images from the disk or mobile device to place in the document. In those cases it is OK to add mapping for images later, once the image is loaded, as long as it is done prior to when the image is actually placed.

## `addImageMapping`

Adding a new image mapping is done with the `addImageMapping` method. For example:    

````javascript
uEditObject().addImageMapping('logo','./document/otherImages/xmpieLogo.jpg');
````

In this example the image label `logo` is associated with the image in the URL `./document/otherImages/xmpieLogo.jpg`. This means that any time that uEdit has to show an image which `imageURLSource` is `logo` it will actually show the image `./document/otherImages/xmpieLogo.jpg`.

## `setImageMappingMethod`

As an alternative to using `addImageMapping` you may want to define a general purpose function that returns the image URL for any label. To do this, use `setImageMappingMethod` which accepts a function that gets a label and returns a URL. For example:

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

The code defines a function that receives an image name in the form of `Resources/XXXX` and returns a URL for an image which is `/document/resources/XXXX`. This example is good when XLIM documents are used, in which case the *static* images appear in that form, and they are known in advance so they can be placed in a particular location, like in this case under document/resources/ site folder.    
In case the mapping fails, the 'null' value is returned.  

It is OK to use both methods of mapping together. In those cases, first the function is called. If it returns a non-null value, then this is used as the image URL, otherwise the singular mappings are consulted.

## Image Usage Guidelines

uEdit relies on browser support for images. However, it is supposed to represent images that are used in print. To avoid possible issues with this gap of capability, use the following guidelines for images:

1. For print, a normal case is for an image to be 600 DPI. For a website this would be too much and a 72 DPI resolution is sufficient, for the same given physical size. As such, it is a good practice NOT to use the exact same image that goes for print in uEdit, but rather a reduced version.
2. Some JPG and TIFF images do not define a physical size. In those cases, InDesign has some choice of how to define a physical size of the image. uEdit needs to receive an image representative that has the same physical size, so that rotating, scaling and other transformations are represented correctly.
3. Some image formats that are supported on print with XLIM are not supported on the browser and vice versa. Make sure to provide a correct type of representative for uEdit.

If you are using XMPie uProduce server as a backend for the site hosting uEdit, then uProduce may provide a good image representative for images that are hosted on it through the `isFlashCompatibleVersion` service.

# Mapping Fonts

Fonts are represented in uEdit and XLIM by a family name and a face name. For example, Times New Roman in italics will be referred to by having a family name of Times New Roman, and a face name of Italic.

uEdit needs to know how to map the fonts defined this way to HTML CSS so that they can be displayed. To allow this, the user should define font mapping. Similarly to image mapping, there are two methods. One adds a single font mapping entry at a time, and the other provides a general purpose method for mapping the fonts.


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
The first parameter is a font descriptor object providing `fontFamily` and `fontFace` to describe a single font. The second parameter defines the representative in HTML. It is an object with a single entry `css` that has `fontFamily` to define the CSS font family of the desired font. Optionally, you can provide 2 other parameters:

1. `fontStyle` - a CSS font style definition. For browser system fonts, use it to denote the specific style/face you are looking for. If dropped, the style is "normal".
2. `fontFace` - used for fonts that are not provided by the browser. fontFace will define a CSS FontFace rule that refers to an actual font file.

Most of the time, you will use `fontFamily` in combination with `fontFace` to guarantee that the font is available with the browser, and not rely on system fonts. The following shows an example of such a definition:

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

Note the `fontFace` part in the 2nd parameter. It is an object with two properties: 

1. `fontFamily` - the font family to use when referring to this font in the HTML.
2. `src` - a URL for the font file. This, of course, entails that the font should be available in the site.

The `fontFamily` property in the `css` object this time should match exactly the `fontFamily` property in the `fontFace` object. You can choose pretty much whatever font family that you want in this case. A good choice would be to combine the family and face names for this font.

Note that it is OK to create the CSS FontFace rule yourself, in which case only the required `fontFamily` property should be provided.

## `setFontMappingMethod`

As in the case of images, you may prefer to work with a general function to provide font mapping. To define such a function, call `setFontMappingMethod` with this function. The function should receive a font descriptor object, like the first parameter for `addFontMapping`, and return an HTML description object, like the 2nd parameter of `addFontMapping`.

If both methods are used, single mapping and a function, then the function is consulted first. If it returns a non-null value, its value is used as the HTML description. If it returns a null value, the singular mappings are consulted.

## Fonts Usage Guidelines

When using uEdit to display XLIM documents, there are some guidelines to take note of:

1. uEdit relies on browser support for fonts. XLIM engine supports True Type, Open Type and Type 1. Out of those, only the first 2 may be used in uEdit. To use type 1 fonts you will have to convert them to a compatible type (Open type would be a good choice).
2. At this point in time there are still issues with font support in browsers. For example, IE is over-restrictive on font permissions, not allowing most of the fonts to work. Firefox fails on some minor issues with true type tables, and Chrome ignores most types of kerning definitions. Before using a certain font with uEdit, make sure that it works well in all the environments that you want to use it in using a simple HTML and a CSS rule definition.

We at XMPie already have some experience with those issues, and are providing a service on uProduce to make sure that a XLIM-supported font is converted to a version that will work well on all supported environments. For example, it will convert a Type 1 font to an Open Type fonts, and will correct the permissions so that IE can read the font. This will be available to any font that is hosted on the uProduce server, and is very good for scenarios where XLIM documents hosted on uProduce are to be shown in uEdit.

If you see a font that does not work after the conversion, please let us know. Information about what does not work on various browsers is rather scarce and we are collecting it one by one. You can find a list of the issues that we know about [here](https://docs.google.com/spreadsheets/d/1Gp3FdVuo9amckVOYvCMB400ZLxn6V_RZKX79nVjOX2o/edit?usp=sharing).

## Font Loading Timeout

uEdit will wait with declaring a document as ready until all fonts are loaded and ready. It has to do so to make sure that the text is displayed correctly, with lines broken in the same way as the XLIM engine would do it.

When a font is not supported by a browser, it will be detected as if it is not yet loaded, and uEdit may wait forever. This is why when developing a site, it is good to set up a timeout for uEdit, so that after some time it will consider the font as missing. In this case any text using this font will have a pink background. If you do not think that the font is missing, then this means that there is probably some issue with the browser support for this font.

To define such a timeout, add a parameter named `readyFontTimeout` to the uEdit object initialization:

````javascript
$('#uedit-control').UEdit({
                                width:700, 
                                height:500,
                                showProgressOnRead:false,
                                readyFontTimeout:5000                               
                            });

````

`readyFontTimeout` is defined here to wait for 5 seconds when waiting for a font to be ready before proclaiming it as unavailable.

# A ready example

You can review a ready example using the referencing options discussed here in [Resource Reference Example](https://github.com/XMPieLab/uEdit-SDK/tree/master/Resources%20Reference).It shows the previous steps of setting up uEdit and loading a document. The [`setupContentReferences`](https://github.com/XMPieLab/uEdit-SDK/blob/master/Resources%20Reference/main.js#L84) function is where all the resources references are defined. To operate it, download the sample folder, and place the uEdit folder in it. You will have to run this example in a server context to avoid CORS issues. The sample comes with a setup for nodeJS. If you have node, run in command line `npm install` and then run `node server.js`. Then browse to http://localhost:8080 to see the sample web page.

When in the web page, press the **Load XLIM** button. The result should look like this:

![sample screen](https://raw.githubusercontent.com/XMPieLab/uEdit-SDK/master/Resources%20Reference/ScreenSample.png)


Next we will look into commands that manipulate the view of the screen, like zooming, and focusing on particular pages, as well as discuss the undo functionality. This in [[https://github.com/XMPieLab/uEdit-SDK/wiki/Getting-Started-4:-uEdit-Main-Application-Methods]].