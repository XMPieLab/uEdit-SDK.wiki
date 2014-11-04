Apart from viewing a loaded document the user may interact with uEdit canvas.This topic discusses the available interaction and what options are available to customize it.

# Mouse actions

When using the mouse, a user may do the following:

* Select a box by clicking on it
* Drag a selected box to move it
* Resize a box frame by dragging a Resize handle. Resize handles are small rectangular shapes placed on the selection frame in its 4 corners and 4 edges centers.
    * When dragging it is possible to also press Shift to resize in a manner that maintains width and height ratios.
    * When dragging a box that contains an image it is possible to press Ctrl/Meta, which would result in resizing of both the frame and its content.
* Rotate a box. This is possible by hovering with the mouse around one of the corners Resize handles till the mouse shows a rotation icon, and then dragging in the desired direction.
    * Pressing shift while rotating will force rotation to happen in changes of 45 Degrees.
* Double clicking a box that contains an image will cause the selection to move to the image box. This allows now rotating, resizing and moving the image inside its frame in the same manner as one interacts with the box.
* Double clicking a text box will enter a mode of editing the text of the box. clicking outside the box will exit text editing

When performing any of the mouse actions that change the frame (rotate, resize, move) then while the mouse button is down only the selection frame will carry out the action. For example, when resizing a box while dragging then only the selection box will be resized. It is only when the mouse button is back up that the action is carried out on the actual frame. For lines (line boxes) the action is carried out also on the line frame (not just on the selection). This behavior allows the user to compare the new state to the old state. When resizing a text box it will also save on performance as otherwise the text box recomposes according to the current box size for each step of the dragging. This behavior may be customized to carry out true resize on the frame in some cases.

## Customizing mouse actions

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
* `resizeDefaultProportional` (`false`) - resizing the box forces width and height to be proportional. Pressing shift will cancel the proportional resize.
* `resizeDefaultScale` (`false`) - resizing a box that contains an image will resize the image in a proportional manner to the frame. Pressing Ctrl/Meta will cancel the image resize and will resize just the frame.
* `ghostResize` (`'boxes'`) - may be true, false or 'boxes'. Determines whether resizing a frame only resizes the selection frame till dragging is finished. If `true` - will be so for all boxes. If `'boxes'` will be so for boxes that are not lines. If `false` - frame is always resized with the selection frame.
* `ghostMove` (`'boxes'`) - may be true, false or 'boxes'. Determines whether moving a frame only moves the selection frame till dragging is finished. If `true` - will be so for all boxes. If `'boxes'` will be so for boxes 
that are not lines. If `false` - frame is always moved with the selection frame.
* `ghostRotate` (`'boxes'`) - may be true, false or 'boxes'. Determines whether rotating a frame only rotates the selection frame till dragging is finished. If `true` - will be so for all boxes. If `'boxes'` will be so for boxes 
that are not lines. If `false` - frame is always rotated with the selection frame.

## Customizing the selection frame


# Touch actions

# Keyboard actions

# Text box editing