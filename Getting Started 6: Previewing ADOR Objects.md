A uEdit document or a XLIM file will normally contain references to XMPie ADOR Objects. ADOR Objects are variables that are placed in a document instead of static property values. For example, a Graphic ADOR Object would be a placeholder placed on an image box to mark a variable image, instead of an actual image reference. Using ADOR Objects in a document makes sense in either one of the following scenarios:

1. **Personalization** - an ADOR Object represents a personalized value for a recipient. Normally, an application handling a document with ADOR Objects would have a notion of recipient list, where for each recipient there is a different ADOR Object value, which marks personalized data. The document is expected to change when the specific recipient values are applied to it, where each ADOR Object is populated with the personalized data.
2. **Customization** - ADOR Objects may also represent a customization placeholder, that an external application would like a user to fill through its GUI, instead of editing the document through uEdit canvas. For example, a Dial may be used to allow a limited selection of text values for a certain text area in the document. Customization values may also represent values that are constant for a specific production for a full list of recipients based on user selection.

The two purposes may be combined, where some ADOR Objects in the document are meant to be personalized, and some may be the target for customization.

uEdit provides a mechanism to preview a document with ADOR Object values. uEdit follows in its implementation a path similar to uCreate Print and allows the user to provide a list of "recipients", and to describe for each "recipient" the ADOR Object values.
uEdit will then allow the user to flip between the recipient records and preview the document as it would appear with the relevant recipient ADOR Object values.

This entry will deal with the relevant mechanisms in uEdit that implement the preview. A complete example is available [here](https://github.com/XMPieLab/uEdit-SDK/tree/master/ADORs%20Preview). The example builds on previous examples in the *Getting Started* track and adds 3 buttons - Show Preview Values, Show Default Values, and Move Up and Down in the records list.

# ADOR Object Preview Features

uEdit preview implements most of the features that are available with XLIM for ADOR Objects:

1. Text ADOR Objects and Text File ADOR Objects, including copy fitting and autoflow implementation
2. Text values for Text ADOR Objects or Text File ADOR Objects may be plain text or XNIP. XNIP content may contain nested variables, which uEdit will preview as well.
3. Graphic ADOR Objects are supported. Values of Graphic ADOR Objects are mapped through image mapping to actual image URLs to preview. All image fitting modes are supported.
4. Visibility ADOR Objects for layers and spreads are supported

uEdit does not take care of the following XLIM ADOR features:

1. Tables are not implemented in uEdit, and so does Table ADOR preview
2. Barcode and uImage values for ADOR Objects are not supported directly, as Graphic ADOR implementation only takes the ADOR Object value and uses it as an image name which is mapped to actual image through uEdit image mapping. Implementing support for barcodes and uImage on top of this is possible but complex.
3. uChart is not implemented with uEdit. There is a handle allowing extending uEdit to support uChart, but implementation is complex.


# Setting Up Preview Data

The first thing to do to set up preview is to provide the preview data to uEdit. This is done through the preview values object. The following adds a two recipient record to the preview values object:


```javascript
var valuesArray = uEditObject().getPreviewValuesObject().values;
valuesArray.push(
    {
        'first': 'Herbert',
        'image' : 'a.jpg',
        'file' : 'hello.txt'
    });
valuesArray.push(
    {
        'first': 'Egbert',
        'image' : 'b.jpg',
        'file' : 'welcome.txt'
    });
```

the `values` member is a plain JavaScript array, so you can `push` records to it as you would with any array. Each record is a JavaScript object where the key is an ADOR Object name, and the value is a string providing the ADOR Object value.
In this example, there are 3 ADOR Objects - 'first', 'image' and 'file'. Based on the description of the document coming with the sample, 'first' is a Text ADOR Object, 'image' is a Graphic ADOR Object and 'file' is a Text File ADOR Object. As you can see, from the data point of view there is nothing that shows them as such, these are simple key value mappings.

Adding preview data is possible at any stage in uEdit.  In the example, it is done right before loading the XLIM document. You can also edit the records and manipulate the records list after it has been set up through the `values` member.

**Important!** Customization values (Dials) are to be implemented by providing the Dial data as an ADOR Object value. Provide the same ADOR Object value to all recipients.

# Setting Up Asset References

Both Text File and Graphic ADOR Objects refer to files. We already saw how to set up file references for images in uEdit through the `addImageMapping` and `setImageMappingMethod` mechanisms in [Referring to Document Resource - mapping images](https://github.com/XMPieLab/uEdit-SDK/wiki/Getting-Started-3:-Referring-to-Document-Resources#mapping-images). Something similar should happen for text files. The following sets up images and text files for preview:

```javascript
// add image mapping for the image assets
uEditObject().addImageMapping('a.jpg','./document/Assets/a.jpg');
uEditObject().addImageMapping('b.jpg','./document/Assets/b.jpg');
uEditObject().addImageMapping('c.jpg','./document/Assets/c.jpg');
uEditObject().addImageMapping('d.jpg','./document/Assets/d.jpg');

// add text file mapping for the text assets
uEditObject().addTextFileMapping('hello.txt','./document/Assets/hello.txt');
uEditObject().addTextFileMapping('welcome.txt','./document/Assets/welcome.txt');
```

`addTextFileMapping` is used in the same manner as `addImageMapping`, where the first parameter is the expected ADOR Object value, and the second parameter is the URL to be displayed for this value.
There is also a `setTextFileMappingMethod` that can be used as an alternative method to provide text file mapping. It accepts a single parameter which is a function that maps a file name to a text file URL.


# API for Previewing Recipient Records 

To turn on ADOR Object preview, use the uEdit object method `showPreviewValues`. The values for the current record will be then populated in the document. 

To determine which record is being displayed, use the `index` member of the preview values object. Like this:

```javascript
uEditObject().getPreviewValuesObject().index = 1;
uEditObject().showPreviewValues();
```

The above code sets up the record to be the record at index 1 of the `values` record, and fires the preview with `showPreviewValues`. You should call `showPreviewValues` after changing the `index` member to refresh the preview with the intended recipient record.

To turn off the preview, call `showDefaultValues`. In this state ADOR Object names will appear instead of text values, a sample image instead of Graphic ADORs and layers/spreads will be visible - in the same manner they would in the same state in uCreate Print. Note also that in this state, automatic copy fitting and autoflow are turned off.


You may want to run some code when the document population process is finished, like closing a progress indicator that runs while population occurs. For this you will use the `documentReady` event, like this:

```javascript
$(uEditObject()).one('documentPreview',function() {
 // do something at the end of values preview
}
```

# Late Edits for ADOR Object Values

When using ADOR Objects as customization values (Dials) you will normally want to change the previewed ADOR Object value and refresh the document.   
You can do this by changing the ADOR Object values in the `values` array, and then calling `showPreviewValues` to refresh the view.

However, most of the time this would be a little too much, especially if you have a large document, a call to `showPreviewValues` may take more time than an expected split second refresh for a simple change of Dial value.

You can improve that with some prior knowledge of the document structure and using some special methods in the uEdit preview mechanism. The mechanism in uEdit that is in charge of the preview implementation within uEdit is accessible through `getPreview` method (not to be confused with the previously used `getPreviewValuesObject`):

```javascript
var previewObject = uEditObject().getPreview();
```

The preview object provides the following methods for refreshing particular parts of the document with recently edited ADOR values:

```javascript
previewObject.refreshPreviewForText(inView,inText)
previewObject.refreshPreviewForSpread(inView,inSpread)
previewObject.refreshPreviewForImage(inView,inImage)
previewObject.refreshPreviewForLayer(inView,inLayer)
```

If you are able to use any of those methods for refreshing just particular parts of the document as opposed to implementing a full refresh, you may save time.
For each method, the first parameter is the document view. Simply pass `uEditObject().getDocumentView()`. The second parameter is the relevant document object to refresh. For example, `previewObject.refreshPreviewForText(inView,inText)` will accept as a second parameter a UEditText object that is a certain text that you want to refresh after editing a relevant Dial value for a Text ADOR Object that is used in it.

In rare cases, you may resort to implementing the population using your own code and working directly with the uEdit document API. It all depends on the case at hand.

# uProduce ADOR Object Values

If you are looking to preview ADOR Object values that are available for a certain data source in a campaign, you should be using uProduce API for fetching the data and then sending it to uEdit through its preview values object.   
The method for doing so will be covered later. Note though that you do not have to pass the values as is to uEdit, and can make overrides on them. An example would be an implementation of customization values that override the ADOR Object values with the customization before providing them to uEdit.

# Example, and next

You can find an example of using the preview API [here](https://github.com/XMPieLab/uEdit-SDK/tree/master/ADORs%20Preview). The example shows a preview/default toggle button to move between previewing values and showing the default view (the button click is implemented [here](https://github.com/XMPieLab/uEdit-SDK/blob/master/ADORs%20Preview/main.js#L298)). In addition there are two buttons implementing going up and down the records list [here](https://github.com/XMPieLab/uEdit-SDK/blob/master/ADORs%20Preview/main.js#L315). 

This finishes the *Getting Started* track. You should now have an application that can start a new document, load a new document, play with the document view, manipulate the document a bit (underline) and show preview values.

There is a lot more to the uEdit API. You can change any aspect in the document through scripting, and the changes will be reflected on the screen. Your application can also respond to any change in the document (user typing, deleting objects, adding, etc.) due to the large set of events that uEdit documents emit. You can connect uEdit with uProduce to edit and preview documents hosted there. The XLIM parser and writer are available independently from the uEdit application, so you can use them to create XLIM files without actually using the uEdit control. And much more. Check the rest of the Wiki site for all the info.