This entry will go through an example of implementing a button that affects a document. Through the example you can see how to:

1. Track the user box selection
2. Change the text that is currently selected
3. Track text selection and responding to it in the GUI

The ready example is available [here](https://github.com/XMPieLab/uEdit-SDK/tree/master/Document%20Manipulation).

# Implement underline button

We would like to implement a button that when pressed will toggle the underline state of the current selection.
For this we would like the following:

1. The button should be enabled only when a text box is selected. Meaning - if no boxes are selected, or the selected box is not text, disable the button, otherwise enable it.
2. Clicking the button should be underlining the text that is currently selected if it is not underlined, or remove the underline if it is already underlined.
3. When the text selection changed, the button active/inactive state should change so that when the text is underlined it should be active. Otherwise it should be passive.

In the example the bootstrap method of implementing active/inactive buttons is used. The button will appear pushed if active, and released if not active.

# The button HTML

In the example the segment handling the HTML of the button looks like this:

```html
<button type="button" id="btn-underline" class="btn-img-disable btn btn-default" disabled>
    <img class='img-disabled' src="images/underlineDisabled.png">
    <img class='img-enabled' src="images/underlineEnabled.png">
</button>
```

This is a button. It has two child element which are 2 images where one is the disabled look of the button, and one is the enabled look. Through CSS definitions, either of them will appear depending on the disabled attribute existence.

Another CSS definition is made for the class 'active'. When Placed on the button, it will appear pushed. Otherwise it will appear released.

So much for non uEdit related.

# Enabling and Disabling the button

We would like the button to be enabled only when a text box is selected. For this it is required to track the box selection. The following code takes care of this:

```javascript
$(uEditObject()).on('itemSelected.underline',function()
{
	var selection = uEditObject().getSelection();

	if(selection.length == 0 || selection[0].type != UEditBox.eTypeText)
		$('#btn-underline').attr('disabled','true');
	else
		$('#btn-underline').removeAttr('disabled');
});
```

The code uses the `itemSelected` event of uEdit to track changes in selection. It then calls the `getSelection` method. `getSelection` will return an array of either 0 or 1 item. When 0 items are retrieved, there is no selection. When 1 item is retrieves, it is the item that is selected. At this point in uEdit no more than 1 box may be selected. Selection may be either of a box, or in the case of a box with an image, also the internal image may be selected.    

Assuming that there is a box selected, then `getSelection()[0]` will retrieve either a UEditBox or a UEditImage object. These are document objects, and not their HTML representation. This means that we can now manipulate them. However, at this point we only want to know the box type, so that if it is text, the button will be enabled.
Therefore, the `type` property of the box is queried. If it equals `UEditBox.eTypeText` then this is a text box. For UEditImage, type is null and therefore the query will return false, as required.

Based on that, the attribute `disabled` is either added or removed from the button.


# Changing the underline property of the selected text

You can change the properties of the current selection by using the `applyTextOverridesOnSelection` of uEdit. This is a convenience method that accepts a `UEditTextProperties` object, that can contain definitions of one or more text properties, like font size, color, underline, etc, and set it up on the current text selection. It works both if part of the text is selected, or that the box is selected, or event if the selection is collapsed. In case the text selection is collapsed, the next typed character will accept the properties that were provided to the method.

It is called a convenience method because it is targeted directly for simplifying setting properties on the current selection. You can change the properties of any part of the text, whether it is selected or not. You can add and remove text programtically. However, this requires deeper knowledge of how text works in uEdit. Changing the text that is selected is *luckily* simpler.

The following code shows the implementation of the underline setting functionality:

```javascript
$('#btn-underline').click(function()
{
	var tp = new UEditTextProperties();
	tp.underlineDescriptor = {enable:!$(this).hasClass('active')};
    uEditObject().applyTextOverridesOnSelection(tp);
	$(this).toggleClass('active');
});
```

The code creates a new instance of `UEditTextProperties`. It then sets it up with a single property named `underlineDescriptor`. This property is what controls the underline. It is set to an object containing a single property - `enable`. Its value, and so whether there will be underline or not, is based on the state of the button. After the action the state is toggled, to mark that the change occurred. This should take care of the application of the underline property, as well as the required change in the appearance of the button.

What is still to take care of is how to change the state of the button if the user changes the text selection. Next section will take care of that.

One thing to notice is that underlineDescriptor is not just a simple enable/disable state. Rather, it accepts an object. This is because underline in uEdit follows InDesign underline and provides the ability to control its color, offset from text, and its weight. Normally you wouldn't want to touch that, and just enable or disable the underline.

# Tracking the text selection

We would like the underline button to be either active or passive according to the current selection of text, and its state of underline. To help with this, uEdit has an event that tracks the text selection - `textSelected` - and a method that can tell the accumulated properties of the current selection. `getTextPropertiesOnRange` accepts a text selection range, and returns an object which has two properties - `common` and `properties`. `common` is an object will note for each text property (key in the object) whether it is common or not in the text selection (the value in the object). For example, the font size may be different in some elements in the text selection. If it is different, the common value for the font size property will be false. Otherwise, if all font sizes are the same - it will be true. If true, then the `properties` object will have under the matching key, that common value.

So in our case, if `result.common['underlineDescriptor']` is `true` then `result.properties['underlineDescriptor']` should tell us whether it is on or off.

The complete code for this behavior looks like this:

```javascript
   $(uEditObject()).on('textSelected.underline',function()
    {
		var selection = uEditObject().getTextSelection();
	    if(!selection)
	    {
	        var selectionBox = uEditObject().getSelection();
	        if(selectionBox.length === 0)
	            return;
	            
	        if(selectionBox[0].textContent)
	            selection = {start:0,length:selectionBox[0].textContent.getTextLength()};
	        else
	            return;
	    }

	    var affectiveTextProperties = uEditObject().getTextPropertiesOnRange(selection.start,selection.length);

		if(affectiveTextProperties.common.underlineDescriptor)	
		{
			if(affectiveTextProperties.properties.underlineDescriptor &&
					affectiveTextProperties.properties.underlineDescriptor.enable)
				$('#btn-underline').addClass('active');
			else
				$('#btn-underline').removeClass('active');
		}   
		else
			 $('#btn-underline').removeClass('active');


    });
```

The first part tries to get the text selection with `getTextSelection()`. It will be non-null if the text is currently being edited.The box is in text editing mode, after the user double clicks on the text box. If the box is not edit mode, It may still be that a text box is being selected in which case we would like to get the underline state of all the text in the box. This is done with this code:

```javascript
if(selectionBox[0].textContent)
    selection = {start:0,length:selectionBox[0].textContent.getTextLength()};
else
   ...
```

The box is queried for its `textContent`, which is another method to check if a box is a text box, And if so the `textContent` (a `UEditText` object) is queried for the total text length with `getTextLength()`.
Whatever is the result, if the code continues then `selection` should have an object with two properties - `start` and `length` - signifying the range of selection for which the code would like to know if it has underline or not.

Next `getTextPropertiesOnRange` is used on that range. If `underlineDescriptor`, which is the property of the underline, is found in `common` the code will query further if it is non null, and if non null, whether its `enable` value is true. Based on those queries, the class `active` is added only if there is underline:

```javascript
if(affectiveTextProperties.common.underlineDescriptor)	
		{
			if(affectiveTextProperties.properties.underlineDescriptor &&
					affectiveTextProperties.properties.underlineDescriptor.enable)
				$('#btn-underline').addClass('active');
			else
				$('#btn-underline').removeClass('active');
		}   
		else
			 $('#btn-underline').removeClass('active');
...
```

Done.


# Summary, and next

In this entry we followed how to implement underline property modification for uEdit. In the same manner you can implement any text property change. Other changes are possible on the document, normally done directly on the document object model instead of using convenience methods from the uEdit object.

A complete example of this, adding a small **underline** button at the bottom of the window, exists [here](https://github.com/XMPieLab/uEdit-SDK/tree/master/Document%20Manipulation).

Next we will look into how to implement ADOR values preview with uEdit.