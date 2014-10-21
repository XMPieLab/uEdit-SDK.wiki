The uEdit object provides several methods that implement general application requirements. These are not necessarily related to document manipulation. Rather, they are about how the document is viewed in the uEdit application window. Examples to such activities are:

1. **Zooming** - being able to zoom in and out the current view
2. **Undo** - undo and redo on document changes
3. **Page movement** - moving between pages (go to page), and telling which page is in focus now
4. **Viewing modes** - controlling view modes. print preview vs. regular editing view.

This entry will show how to create GUI that can control uEdit to implement these functionalists.
A complete example is available [here](https://github.com/XMPieLab/uEdit-SDK/tree/master/General%20application)

# Zooming

You can zoom the uEdit view in and out. This is carried out by using the `zoom` method. The `zoom` method if accepts a parameter, uses it as the new zoom level. If it accepts nothing it returns the current zoom level. As such, the following code increase the zoom by 40%:

```javascript
uEditObject().zoom(uEditObject().zoom()+0.4);
```

To zoom to 100% go:
```javascript
uEditObject().zoom(1);
```

When zooming, note that unless you do something the scrolls, if exist, will remain at the same measure. This will probably move the view outside of a page boundaries. As such it is a good practice to combine zooming with centering on the page. Like this implementation of zooming to a certain level:

```javascript
function zoomAndCenter(inZoomLevel)
    {
        uEditObject().zoom(inZoomLevel);
        uEditObject().goToPage(uEditObject().getPageInView());
    }
```

The 2nd row of the method uses the `goToPage` method which moves the scrolls so that it centers the page which index is used as input. `getPageInView` provides the minimal page number which is currently in the uEdit view, according to the scrolling position.

Zoom changes may happen through a direct usage of the `zoom` method. They may also occur from using other methods like `fitToPage` or `fillWithPage`. If you have a GUI piece that shows the current zoom level, you will want to update it according to any zoom change. To do this use the `zoom` event that the uEdit Object emits. Like this:

```javascript
$(uEditObject()).on('zoom',function(){
  /// do something. use uEditObject().zoom() to get the new zoom level
}
```


# Undo

uEdit has a mechanism to undo and redo any document changes. You can access it via the `getUndoService()` member of the uEdit object. You can also track the current undo/redo stack states in order to enable/disable potential undo/redo buttons.

Implementing undo and redo buttons is quite simple. For example assume we have `btn-undo` to implement undo, and `btn-redo` for redo. the following shows which methods to call:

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

Now, you probably want to enable or disable the buttons based on the undo/redo stacks state. Meaning whether there's actually something to undo or redo. uEdit provides for that too. Initially disable both. Then, use the appropriate events, `undoStackChanged` and `redoStackChanged`, to determine the current state:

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

note the usage of `canUndo()` and `canRedo()` to determine whether to disable or enable the respective buttons.