It is quite common that Documents has images and text.   
Images are normally not contained in the document, but rather are referenced by name. The same goes for fonts that are used in text - they are referred to by family name and face (style) name but the font itself is not contained in the document. In order to display both properly, uEdit needs to have the knowledge of how to map a reference to an actual image or font. 

The following explains how to setup images and fonts with the required mapping.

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