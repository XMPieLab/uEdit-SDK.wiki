The uEdit object provides several methods that implement general application activities. These are not necessarily related to document manipulation. Rather, they are about how the document behaves in the uEdit application window. Examples to such activities are:

1. **Zooming** - being able to zoom in and out the current view
2. **Undo** - undo and redo on document changes
3. **Page movement** - moving between pages (go to page), and telling which page is in focus now
4. **Viewing modes** - controlling view modes: print preview vs. regular editing view.

This entry will show how to create GUI that can control uEdit to implement these functionalities.
A complete example is available [here](https://github.com/XMPieLab/uEdit-SDK/tree/master/General%20application).

# Zooming

You can zoom the uEdit view in and out. This is carried out by using the `zoom` method. If the `zoom` method is called with a parameter, it uses it as the new zoom level (where 1 is 100%, larger numbers are zoom in, and smaller numbers are zoom out). If it is called with no parameter, it returns the current zoom level. As such, the following code increases the zoom level by 40%:

```javascript
uEditObject().zoom(uEditObject().zoom()+0.4);
```

To zoom to 100% go:
```javascript
uEditObject().zoom(1);
```

When zooming, note that unless you specify otherwise, the scrolls, if exist, will remain at the same measure. This will probably move the view outside of page boundaries. As such, it is a good practice to combine zooming with centering on the page. See the implementation below:

```javascript
function zoomAndCenter(inZoomLevel)
    {
        uEditObject().zoom(inZoomLevel);
        uEditObject().goToPage(uEditObject().getPageInView());
    }
```

The second row of the method uses the `goToPage` method which moves the scrolls so that it centers the page whose index is used as an input. `getPageInView` provides the minimal page number which is currently in the uEdit view, according to the scrolling position.

Zoom changes may happen through a direct usage of the `zoom` method. They may also occur from using other methods like `fitToPage` or `fillWithPage`. If you have a GUI piece that shows the current zoom level, you will want to update it according to any zoom change. To do this, use the `zoom` event that the uEdit Object emits. Like this:

```javascript
$(uEditObject()).on('zoom',function(){
  /// do something. use uEditObject().zoom() to get the new zoom level
}
```


# Undo

uEdit has a mechanism to undo and redo any document changes. You can access it via the `getUndoService()` member of the uEdit object. You can also track the current undo/redo stack states in order to enable/disable potential undo/redo buttons.

Implementing undo and redo buttons is quite simple. For example, assume we have `btn-undo` to implement undo, and `btn-redo` for redo. The following example shows which methods to call:

```javascript
$('#btn-undo').click(function(inEvent)
    {
        uEditObject().getUndoService().undo();
    });
$('#btn-redo').click(function(inEvent)
    {
        uEditObject().getUndoService().redo();
    });
```

Now, you probably want to enable or disable the buttons based on the undo/redo stacks state (meaning whether there's actually something to undo or redo). uEdit allows this too. Initially disable both. Then, use the appropriate events, `undoStackChanged` and `redoStackChanged`, to determine the current state:

````javascript
$(uEditObject()).on('undoStackChanged',function(){
	if(uEditObject().getUndoService().canUndo())
		$('#btn-undo').removeAttr('disabled');
	else
		$('#btn-undo').attr('disabled','true');
});

$(uEditObject()).on('redoStackChanged',function(){
	if(uEditObject().getUndoService().canRedo())
		$('#btn-redo').removeAttr('disabled');
	else
		$('#btn-redo').attr('disabled','true');


});
````

Note the usage of `canUndo()` and `canRedo()` to determine whether to disable or enable the respective buttons.

**Important!** uEdit will respond to Ctrl-z and Ctrl-y to undo and redo respectively if uEdit is in focus. You can redirect the page undo/redo to do the same, if makes sense.

# Page Movements

Implementations may want to scroll to a specific page based on some user interactivity. For example, you may want to display thumbnails of the pages at some side panel, and when pressing on them the scrolls in uEdit are expected to move to the right page. uEdit has methods for this kind of activity, as well as an event to determine when a certain page is scrolled into.  In the next example we will use `goToPage` method and the `enterPage` event to implement a text input and a button that allow the user to jump to a page.

This is the relevant HTML segment:

```html
<input type="text" id="txt-gotopage">
<button type="button" id="btn-gotopage">go to page</button>
```

Now let's use the `goToPage` so that the page whose number the user types in the text input `txt-gotopage` will come into view:

```javascript
var pageIndex =  parseInt($('#txt-gotopage').val(),10);
if(pageIndex>=1 && pageIndex<uEditObject().getDocument().getVisiblePagesCount()+1)
    uEditObject().goToPage(pageIndex-1);
```

First, the page index is parsed from the text input. Then, if the number is valid (between 1 and the total number of pages), the page comes into view. `goToPage` is 0-based, and the user will input 1-based numbers, so make sure to subtract 1 from the user input to get the right number.

Take note of this part of the code in the condition:
```javascript
pageIndex<uEditObject().getDocument().getVisiblePagesCount()+1
```

The document is retrieved via `uEditDocument().getDocument()`, and then number of pages is retrieved via `getVisiblePagesCount()` which is a `UEditDocument` method. The reason we are looking for the "visible" number of pages is because some pages may be rendered invisible by the spread visibility feature of uEdit documents.


The user may be scrolling the pages. We want the value in `txt-gotopage` to reflect that. To do this, use the `enterPage` event:

```javascript
$(uEditObject()).on('enterPage',function(event,inPageVisibleIndex,inTotalVisiblePages){
    $('#txt-gotopage').val(inPageVisibleIndex+1);
});
```

The `enterPage` event is fired when the page in view is changed, and provides the page number of the page which now appears in the view through `inPageVisibleIndex`.

# Viewing Modes

uEdit provides two viewing modes. The 'normal' view mode shows the page with all guides and box frames and indicators, such as font missing indication. The 'preview' view mode emulates how the page would look in print, removing all those indications. You can toggle between them by using `setViewMode`. The following code shows an implementation of a button that toggles between the states:

```javascript
$('#btn-showpreview').click(function()
{
    var $self = $(this);
    if($self.hasClass('btn-img-off'))
        uEditObject().setViewMode('normal');
    else
        uEditObject().setViewMode('preview');
    $self.toggleClass('btn-img-off')
});
```

The code implements the click event of the button to do this:
Use the existence of `btn-img-off` to realize the current state. If on, then set the mode to `normal`, otherwise set it to `preview`. All this is done using `setViewMode` with the name of the view mode. Also toggle the class, to indicate the state change: it will also change the view of the button.

An alternative method to check the current state would be to look at uEdit state, using the following code:
```javascript
uEditObject().getDocumentView().options.viewMode
```
The code gets the document view and looks at its options object, for the member `viewMode`.

The document view is an object in the uEdit application which holds the representation of the currently displayed document. We'll deal with it later. At this point just take it as the source for the `viewMode` data, in case that you need it.


# Example and next

A ready example implementing the activities discussed in this entry is available [here](https://github.com/XMPieLab/uEdit-SDK/tree/master/General%20application). Instructions for activating it are the same as in the previous entries. The XLIM document loaded has 2 pages, so that you can see how movement between pages works. Also, you can select boxes and move them around, resize and rotate them, or type text in the text boxes to check out the undo/redo functionality.

Next we will look into implementing GUI for making actual document changes in [[Getting Started 5: Implementing the Underline Button]].