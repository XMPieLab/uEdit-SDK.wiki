Initially, uEdit does not display a document. To start editing a document, you should associate uEdit with a document object.

The document object is of the type `UEditDocument`. You can provide such an object to uEdit by using either one of the following methods:

1. Create a `UEditDocument` and its content programmatically. Then associate uEdit with this document.
2. Provide XLIM file content to uEdit. uEdit will then parse the XLIM file content to create a `UEditDocument` and set it up.

XLIM is an XMPie file format that is used to describe a document. It derives its capabilities from Adobe InDesign document with the addition of XMPie variable data. It is described in an XML format. XMPie uProduce can be used to store such files, as well as use them to generate print output file (PS, PDF, etc.). XLIM file format fully describes `UEditDocument` object and vice versa.

Once loaded, the web site user can now edit the document. Any action performed on the uEdit canvas is translated to a manipulation of the associated `UEditDocument` object to reflect it. Any programmatic change to the document is reflected in the uEdit canvas. When done, you can save the document to a XLIM file, so that it may later be provided to XMPie uProduce for storing or print file production.

The following describes how to create, load and save documents with uEdit.

# New document

To create a new document, set up a `UEditDocument` object, and then associate uEdit with it.

## Create UEditDocument object

The following function creates an empty document object based on an input of width and height:

```javascript
function createEmptyDocument(inPageWidth,inPageHeight)
{
    var result = new UEditDocument();

    // setup default master spread
    var master = new UEditMaster(result);
    master.name = 'default';
    master.pageWidth = inPageWidth;
    master.pageHeight = inPageHeight;
    result.addMaster(master);

    // setup 1st spread
    result.insertSpread(new UEditSpread(),0);

    // setup 1st page
    result.spreads[0].insertPage(new UEditPage(),0);

    // setup 1st layer
    var layer = new UEditLayer();
    layer.name = 'layer 1';
    layer.color = new XLIMColor(UXLIMAttribute.eColor, null, false, XLIMColor.eGreen);
    result.insertLayer(layer,0);

    return result;
}	
```

The code does the following:

1. Initialize a `UEditDocument` object by calling `new UEditDocument()`.
2. Create a spread master object (`new UEditMaster()`). A master is associated with the document spreads (page containers) and determines their page width, height and margins. The example sets it up with the input page width and height and then adds it to the document using 'addMaster'. Since it is the first (and only) master, later spread additions will use it as a default master.
3. Insert a new spread using `insertSpread(new UEditSpread(),0)`. The 2nd parameter implies the position to insert the spread to.
4. Insert a new page with `insertPage(new UEditPage(),0)` to this spread . Note that accessing a document spreads array is done using its `spreads` member. The page dimensions are set up by its inclusion in the spread, which by default is associated to the master object defined earlier in (2).
5. Create a single layer to the document. Layers are cross-page objects that define z-order hierarchy and may be turned on and off. Any content (box) in a page is associated with a layer in addition to being contained in a page. This means that when a layer is turned off, the content becomes hidden. The document runs a layer list accessible via its `layers` array. Adding a layer to the document is done with `insertLayer` which accepts a layer object and a position index.

This creates an empty document that is ready for adding more pages and boxes and so on and so forth.


## Associate with uEdit

To set up such a document with uEdit simply use uEdit `setupDocument` method, as in the example below:

```javascript
uEditObject().setupDocument(createEmptyDocument(595,842));
uEditObject().fitToPage();
```

The above code sets up an A4 document in uEdit. The 2nd line makes sure that the first page appears in uEdit and that it is zoomed so that the page fits the uEdit canvas.

`uEditObject` function is defined to fetch the UEdit data object from the html control on which uEdit was initially set up:

```javascript
function uEditObject()
{
	return $('#uedit-control').data('UEdit');
}
```

Note that once uEdit is associated with a document you can access this document object via uEdit `getDocument` method.

# Load a document

uEdit has a parser that can create `UEditDocument` objects from XLIM files. You can therefore load uEdit with a document by providing XLIM content to it. Simply call uEdit `setupFromXLIM` method where the input is the content of a XLIM file, and the file will be loaded to uEdit.

## basic loading

The following provides a basic code example:

```javascript
$.ajax({
    url: './document/basic.xlim',
    beforeSend: function (xhr) { xhr.overrideMimeType('text/xml;'); },
    async: true,
    dataType: "text",
    success: function (data, status,xhr) {
        if (!xhr.responseText)
        	return; 


        setupContentReferences();
	    $(uEditObject()).one('documentReady',
	                        function() {
	                        		uEditObject().fitToPage();
	                                    });
        uEditObject().setupFromXLIM(xhr.responseText);
    }
});
```

The code loads the file at `./document/basic.xlim` to uEdit, by using the AJAX implementation in jQuery to get its content. `$.ajax` is used and not `$.get` to assert that the mime type of the document is XML, to overcome an issue in Firefox XML parser.

the `$.ajax` success handler uses `setupFromXLIM` with the response text. Prior to that it does two other things:

1. `setupContentReferences` is called. This method should set up any references to external files that the document uses. This will include fonts and images. The UEditDocument uses the XLIM names to name documents and fonts, however, they must be mapped to actual files in order to be used. In this method (in the example), the relevant associations for the loaded XLIM file are defined. Setting up references will be discussed  later in [[Getting Started 3: Referring to Document Resources]].
2. `documentReady` event handler is set up to fit the document using `fitToPage`, as it was with the case of document creation. The event handler is set up using the jQuery representation of the uEdit object and the standard `.one` jQuery function, to set up a one-time handler.

As with the case of a setting up the document directly, then once a document is associated it is possible to access it via uEdit `getDocument` method.

## custom loading

By default uEdit displays a progress indicator while setting up the document. You can decide that you want a different loading experience.

To turn off uEdit default progress dialog behavior use the `showProgressOnRead` option when creating uEdit:

```javascript
$('#uedit-control').UEdit({
                                width:700, 
                                height:500,
                                showProgressOnRead:false                                
                            });
```

To implement your custom behavior you can use the `documentReady` and `documentReadProgress` events, the former is triggered when the document is ready in the view, and the latter is triggered during the loading process. `documentReadProgress` event handler provides a simple current-to-total indication through its handler which looks like this:

```javascript
function(inEvent,inProgress,inTotal) {}
```

inProgress/inTotal should provide a fraction that determines the relative loading process.

While creating a custom loading experience, it is also possible to use uEdit internal progress dialog. The following methods are available in uEdit:

1. `startProgressDialog(inTitle)` - Shows progress dialog, with the title provided as input.
2. `updateProgress(inPercent)` - Sets up the current progress value shown in the dialog. Values are between 0 and 100.
3. `updateProgressTitle(inTitle)` - Modifies the progress dialog title.
4. `hideProgressDialog()` - Hides the progress dialog.

The following shows the above loading code modified to use a custom loading experience, so that the progress dialog loads before the initial AJAX command:

```javascript
// show progress
uEditObject().startProgressDialog("Loading XLIM Document...");

$.ajax({
    url: './document/basic.xlim',
    beforeSend: function (xhr) { xhr.overrideMimeType('text/xml;'); },
    async: true,
    dataType: "text",
    success: function (data, status,xhr) {
        if (!xhr.responseText)
        	return; 

        // update progress dialog to reflect move to setting up
        uEditObject().updateProgressTitle("Setting up uEdit...");
        // initial progress at this stage is 50
        uEditObject().updateProgress(50);

        setupContentReferences();
	    $(uEditObject()).on('documentReadProgress',
	                        function(inEvent,inProgress,inTotal) {
                                            // use the event handler to update the progress
	                                        uEditObject().updateProgress(50 + inProgress*50 /inTotal);
	                                    });

	    $(uEditObject()).one('documentReady',
	                        function() {
	                        		uEditObject().fitToPage();
                                    // hide progress dialog when done
	                        		uEditObject().hideProgressDialog();
	                                    });
        uEditObject().setupFromXLIM(xhr.responseText);
    }
});
```

# Save a document

At any given point in time, you can save the document to a XLIM file using uEdit `writeToXLIM(inSyncWrite)` method.   
The parameter for the function determines whether writing is a synchronous action or not.
If it is 'true', than the return value of the function is a XLIM string that you can use now with uProduce (or with later loading back into uEdit.   

The 'false' value should be passed if you want to provide a progress experience for the saving part. In that case use the following uEdit jQuery events as part of the code:

1. `documentWriteProgress(event,inProgress,inTotal)` - like its `documentReadProgress` counterpart, provides progress indication on the saving process
2. `documentWritten(event,inDocumentInXLIM)` - triggered when the XLIM content is ready, inDocumentInXLIM will have the ready string.

Note that most of the times saving a XLIM document is a very quick action. Hence, as opposed to loading a document, it makes sense to use the sync version, and there is no need for progress indication.

# A ready example
[here](https://github.com/XMPieLab/uEdit-SDK/tree/master/Document%20Setup/complete) you can find an example implementation for all that was discussed in this chapter. It shows a page that creates a new document, loads a XLIM file and dumps the saved content to the console. To operate it, download the sample folder, and place the uEdit folder in it. Note that due to Cross Domain restrictions, you cannot run this sample by just clicking index.html. You will have to set it up as a website. The sample comes with a setup for nodeJS. If you have node, run in command line `npm install` and then run `node server.js`. Then browse to http://localhost:8080 to see the sample web page.


Next we will explain how to reference images and fonts to be used in the XLIM document. here - [[Getting Started 3: Referring to Document Resources]].