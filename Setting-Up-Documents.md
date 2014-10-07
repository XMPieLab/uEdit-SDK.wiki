In the initial stage of uEdit there is no displayed document. To start editing a document you should associate uEdit with a document object.

The document object is of the type of `UEditDocument`. You can provide one to uEdit by either one of the following methods:

1. Create a `UEditDocument` and its content by scripting. Then associate uEdit with this document.
2. provide XLIM file content to uEdit. uEdit will then parse the XLIM file content to create a `UEditDocument` and set it up.

XLIM is XMPie file format that is used to describe a document. It is a subset of Adobe InDesign document described in an XML format. XMPie uProduce can be used to store such files, as well as use them to generate print output file (PS, PDF, etc.). XLIM file format fully describes `UEditDocument` object and vice versa.

Once loaded, the web site user can now edit the document. Any action performed on the uEdit canvas is translated to a manipulation of the associated `UEditDocument` object to reflect it. Any programmatic change to the document is reflected in the uEdit canvas. When done, you can save the document to a XLIM file, so that it may be later provided to XMPie uProduce for storing or print file production.

The following describes how to create, load and save documents with uEdit.

# New document

To create a new document setup a `UEditDocument` object, and then associate uEdit with it.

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
2. Create a spread master object (`new UEditMaster()`). A master is associated to the document spreads (page containers) and determines their page width, height and margins. The example sets it up with the input page width and height and then adds it to the document using 'addMaster'. Since it is the first (and only) master, later spread additions will use it as a default master.
3. Insert a new spread using `insertSpread(new UEditSpread(),0)`. The 2nd parameter implies the position to insert the spread to.
4. To this spread insert a new page with `insertPage(new UEditPage(),0)`. Note that accessing a document spreads array is done using its `spreads` member. The page dimensions are setup by its inclusion in the spread, which by default associated to the master object defined earlier in (2).
5. Create a single layer to the document. layers are cross-page objects that define z-order hierarchy and may be turned on and off. Any content (box) in a page is associated with a layer in addition to being contained in a page. This means that when a layer is turned off, the content becomes hidden. The document Runs a layer list accessible via its `layers` array. Adding a layer to the document is done with `insertLayer` which accepts a layer object and a position index.

This creates an empty document that's ready for adding more pages and boxes and so on and so forth.


## Associate to uEdit

To setup such a document with uEdit simply use uEdit 'setupDocument' method, as in this example:

```javascript
uEditObject().setupDocument(createEmptyDocument(595,842));`
uEditObject().fitToPage();
```

The above code sets up an A4 document in uEdit. The 2nd line makes sure that the first page appears in uEdit and that it is zoomed so that the page fits the uEdit canvas.

Note that once uEdit is associated with a document you can access this document object via uEdit `getDocument` method.

# Load a document

## basic

## custom loading

# Save a document