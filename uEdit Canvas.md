Apart from viewing a document, the user may interact with uEdit canvas to modify it. Any interaction with the canvas modifies the presented `UEditDocument` object and the change is reflected back to the canvas. This means that when dragging a box you are actually changing the box document object position coordinates, which are reflected back to the canvas and are what you see. This allows Model/View separation which translates to simple tracking of document changes.

This topic discusses the available user interaction and how to customize it.

# Mouse Actions

When using the mouse, a user may do the following:

* **Select a box** by clicking it
* **Move the selected box** by dragging it
* **Resize a box** frame by dragging a Resize handle. Resize handles are small rectangular shapes placed on the selection frame at its 4 corners and 4 edge centers.
    * When dragging, it is also possible to press `Shift` to resize in a manner that maintains width and height ratios.
    * When dragging a box that contains an image, it is possible to press `Ctrl/Meta`, which would result in resizing of both the frame and its content.
* **Rotate a box**. First hover over the box until the resize handles around it are displayed. Position the cursor slightly outside one of the corner resize handles until the Rotate icon is displayed. Click the mouse and move in the direction in which you want to rotate your object. When satisfied, release the mouse button. 
    * Pressing `Shift` while rotating will force rotation to happen in changes of 45 degrees.
* **Rotate, resize and move an image inside its frame**. Double-clicking a box that contains an image will move the selection inside the image box. This will allow you to rotate, resize and move the image inside its frame in the same manner as one interacts with the box.
* **Edit the text inside the box** by double-clicking a text box. This will enter a text edit mode. Clicking outside the box will exit the text edit mode.
* **Link the text box to another one** by clicking linking handles of a text box (one on the top area of the left edge, and one on the bottom area of the right edge). Linking text boxes to each other will allow the text to flow between them. Pressing *Escape* after entering the link mode will cancel the activity.

When performing any of the mouse actions that change the frame (rotate, resize, move), only the selectionframe will carry out the action while the mouse button is clicked. For example, when resizing a box while dragging, only the selection box will be resized. It is only when the mouse button is released that the action is carried out on the actual box. For lines (line boxes), the action is carried out also on the line frame (not just on the selection). This behavior allows the user to compare the new state to the old state. When resizing a text box, uEdit will also save on performance since, otherwise, the text box recomposes according to the current box size for each step of the dragging. This behavior may be customized to carry out true resize on the frame in some cases.

## Customizing Mouse Actions

You can customize some of the interaction behavior through uEdit API. This is *always* done by passing an option parameter at the time of creating uEdit. For example, if you want that resizing a box with an image will resize the image as well as the frame, with no need to press Ctrl/Meta, do this:

```javascript
$('#uedit-control').UEdit({
                            width:700, 
                            height:500,
                            resizeDefaultScale:true   
                        });
```

The `resizeDefaultScale` is set to true to apply the custom behavior.
The following lists the available customization flags:
* `resizeDefaultProportional` (`false`) - resizing the box forces width and height to be proportional. Pressing Shift will cancel the proportional resize.
* `resizeDefaultScale` (`false`) - resizing a box that contains an image will resize the image in a proportion  to the frame. Pressing Ctrl/Meta will cancel the image resize and will resize just the frame.
* `ghostResize` (`'boxes'`) - may be true, false or 'boxes'. Determines whether resizing a frame only resizes the selection frame till dragging is finished. If `true` - will be so for all boxes. If `'boxes'` will be so for boxes that are not lines. If `false` - frame is always resized with the selection frame.
* `ghostMove` (`'boxes'`) - may be true, false or 'boxes'. Determines whether moving a frame only moves the selection frame till dragging is finished. If `true` - will be so for all boxes. If `'boxes'` will be so for boxes that are not lines. If `false` - frame is always moved with the selection frame.
* `ghostRotate` (`'boxes'`) - may be true, false or 'boxes'. Determines whether rotating a frame only rotates the selection frame till dragging is finished. If `true` - will be so for all boxes. If `'boxes'` will be so for boxes that are not lines. If `false` - frame is always rotated with the selection frame.

## Customizing the Selection Frame

While there is no direct API for customizing the selection frame, you can access and manipulate it through its HTML implementation. The container object for the selection frame can be identified by its class name - `UEdit-selection-frame`. Modifying it, responsibly, is possible. Note that the element is created once, when uEdit is instantiated, and not destroyed later. However, handles on top of it move as the boxes dimensions are different. 

Considering the type of customization that you wish to create, you may want to track the selection changes. Do this by listening on the `itemSelected` event of uEdit (via `$(uEditObject()).on('itemSelected',handler)`). At the point when the event is triggered, the selection frame drawing adaptation by uEdit is already complete, so you can customize the selection there and override it.

# Touch Actions

uEdit supports several touch events to allow mobile/touch devices interaction. The implementation follows similar activities to the mouse events. The following touch events are supported:
* Tap is for selection. Tapping twice quickly is like double-clicking.
* Pinching the canvas in or out will zoom in or out.
* Rotating boxes is done using rotation gesture - with two fingers performing a clockwise or anti-clockwise motion.

## Customizing Touch Actions

You may customize touch actions using the following parameters in uEdit instantiation:
* `rotateFromBoxEdges` (`!UEdit.NO_MOUSEEVENTS`) - rotation is done by rotation gesture, unless there are mouse events by default. You may choose to allow more scenarios where rotation is done by using the corner handles as it is on regular desktop computers. By default, if there are no mouse events, rotation is only available with the rotation gesture.
* `pinchZoomLowLimit` (`0.3`) - pinching will not zoom out to less than 30%. If you wish to change that, provide a different value.

# Keyboard Actions

uEdit allows some interaction through the keyboard. uEdit listens on keyboard activities when it is in focus. It is in focus after it was clicked on. It goes out of focus when clicked outside of uEdit. If you wish to extend the area of focus (and so, when uEdit listens on keyboard activities), call the uEdit `focus` method whenever it goes out (you can tell by following clicks outside of uEdit).

The following keyboard activities are available:

- In general pressing `Ctrl/Meta-z` and `Ctrl/Meta-y` will trigger Undo/Redo accordingly.
- When not in text edit mode (writing text inside a text box) the following is available:
    - `Escape` will cancel a current text linking activity
    - `Delete` will delete the current selection (box or image in a box)
    - `Left`, `Right`, `Up` or `Down` will move the box. Pressing `Shift` will make the movement larger. Pressing `Alt` will duplicate the box and move the clone.
    - When selecting a frame (and not an image), pressing `Ctrl/Meta-[` or `Ctrl/Meta-]` will move the box backwards or forwards. If done with `Shift` pressed, this action will send the box to back or move to front accordingly.
- When editing text in a text box, the regular typing works. Ctrl-C, Ctrl-X, Ctrl-V or the right menu activities for Cut/Copy and Paste are available.

Any key that is handled by uEdit causes propagation of the key handling to stop. 

**A note on uEdit text box `Paste` implementation**. To support most cases of content pasted into uEdit, including from non-browser (or at least uEdit) sources, uEdit parses the HTML created by the browser and determines the most fitting uEdit properties. This means that content from anywhere can be pasted to uEdit and make sense.

## Customizing Key Presses

You can customize key presses simply by blocking the uEdit activity relevant to the key and implementing something of your own. To do this, provide a `dontHandleKeys` object when initializing uEdit. The dictionary object should have as keys the codes of the keys that you do not want uEdit to handle. For example, the following blocks any arrows handling:

```javascript
$('#uedit-control').UEdit({
                            width:700, 
                            height:500,
                            dontHandleKeys: {37:true,38:true,39:true,40:true}   
                        });
```

(the values to the keys are meaningless. The object is used as a set). The key codes are the same as the jQuery `which` attribute. See [here](http://api.jquery.com/event.which/) for documentation.