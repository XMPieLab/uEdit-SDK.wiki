uEdit document model provides the necessary functionality for handling uEdit documents. uEdit documents are those that are read from and written to XLIM or XNIP files, as well as edited in uEdit application. The various objects in the document model representing pages, boxes, text etc. have many common features:
This entry provides information about these common features:

- Relationship between the document model and uEdit application
- Event handling
- Setting properties and listening to changes
- How lock options affect property settings (TL;DR - they don't)


# Model-View

Communication with the document model is best done in a standard model-view method: 
   
1. The owner application (uEdit jQuery plugin, or any other container) is triggered through a user action. 
2. The application responds by calling a method or setting a property of the document model.
3. The document model changes, and triggers an event for the relevant change. 
4. The application responds to the event by altering its view.

For example, consider having a button in the application that adds a new text box. The following happens when a user presses the button:    

1. The user presses the button. An application handler is called.
2. The application handler creates a new box using the document model methods, and then adds it to the page which is currently in the view of the application using the `UEditPage` method `attachBox`.
3. `attachBox`, once completing the necessary addition, triggers an event named `attachBox` providing as parameter the page and box objects.
4. uEdit application, listening to its document `attachBox` event creates a new view for the new box and shows it on the page.

Decoupling between the triggering action and the view response in this manner allows your application to respond correctly to document changes. For example, if you implement a button that changes a box type (e.g from image to text or to an empty box), and there is a good part of the GUI changing based on the box type (e.g. some buttons get enabled and some get disabled), it is best to carry out the disabling/enabling of the relevant GUI parts as a handler for the changed event of the box type, rather than directly on the type changing action from the button, since the type may also change from other activities in uEdit, such as pressing Delete on an internal image box (the type would change from 'image box' to 'empty'). Placing the code that handles the type change in the type change event, will allow handling all such cases.


# Events

All document model objects provide interface for listening to events that they trigger. The following lists the relevant methods available for each object:

1. `listen(eventname,eventhandler)` - listen to an event. `eventhandler` is a function that will be called any time the event `eventname` is triggered on the object. The function in `eventhandler` should accept two parameters. The first is an object containing parameters for the event. The parameters are completely dependent on the event that is listened to. The second parameter provides the event name. This is useful for event handlers that handle multiple events. `eventname` can be of the form eventname.namespaces.othernamespace (e.g. `layerAdded.xshandler.xs`) to allow identifying different handlers. Note that as opposed to jQuery, calling listen with the same namespaces name will cause a *replacement* of the previous handler of the same name.
2. `unlisten(eventname)` - stop listening to an event. `eventname` is the name of the event to stop listening to. It should be the same name passed in `listen` to remove the right handler. Using name spacing in the event names will allow you to differentiate various handlers of the same event.

All event handlers are called in the context of the triggering object. `this` will point to the triggering object.

You can also trigger an event by calling the `notify` method on an object. This method accepts an event name and a parameters object. This is useful if you want to add more event types on an existing document model.


# Properties

Setting properties of a document model object is one way of changing the document. Unless specified otherwise, any assignment to an object property may be listened to by using the event system. Event handlers exist both for assigning (touching) to properties and changing them (assigning with a different value). 

Most of the time you will be using the event `XXXX_propertyChanged` where `XXXX` signifies the name of the property, however many more events exist to allow for some synchronization of the changing/touching events. The following events exist for property changes:

1. `XXXX_beforePropertyChanged` - triggered right before the property XXXX is changed.
2. `beforePropertyChanged` - triggered right before any property is changed on the object.
3. `XXXX_beforePropertyTouched` - similar to `XXXX_beforePropertyChanged`, but will be triggered for any assignments to the property - including of the same value.
4. `beforePropertyTouched` - similar to `beforePropertyChanged`, but will be triggered for any assignments to the property - including of the same value.
5. `XXXX_propertyChanged` - triggered right after the property XXXX is changed.
6. `propertyChanged` - triggered right after any property is changed on the object.
7. `XXXX_afterPropertyChanged` - triggered after the property XXXX is changed. This event is triggered after all handlers for `XXXX_propertyChanged` and `propertyChanged` are called, allowing you some synchronization of event handlers.
8. `afterPropertyChanged` - triggered after any property of the object is changed. This event is triggered after all handlers for `XXXX_propertyChanged` and `propertyChanged` are called, allowing you some synchronization of event handlers.
9. `XXXX_propertyTouched` - property XXXX is assigned a value.
10. `propertyTouched` - a property of the object is assigned a value.
11. `XXXX_afterPropertyTouched` - triggered after the property XXXX is touched. This event is triggered after all handlers for `XXXX_propertyTouched` and `propertyTouched` are called, allowing you some synchronization of event handlers.
12. `afterPropertyTouched` - triggered after any property of the object is assigned with a value. This event is triggered after all handlers for `XXXX_propertyTouched` and `propertyTouched` are called, allowing you some synchronization of event handlers.

All changed events provide an object with 3 properties as the event parameter :

1. `name` - the property name
2. `old` - the original value
3. `current` - the new value


## Collection Properties

Some properties of the document model objects are implemented as JavaScript arrays or objects. For example, the boxes on a page are represented with an array object. In this case, the order of the items in the array is important as the order implies the Z-order of the boxes on a page. As opposed to that, the collection of text objects placed on a document has no particular order.

It is possible to manipulate those collections, mostly implemented as arrays, to add or remove items, or change their order where makes sense. **HOWEVER**, it is important to note that if this is done directly on the property  using the regular JavaScript commands, that change will not be recognized by the uEdit application, as such direct changes do not cause events to be triggered. This method is, therefore, highly discouraged. Instead, there are always methods in the relevant object for either adding, removing or changing the order of a subordinate object in a collection. Use them, and this will result in proper triggering of relevant events and proper response of uEdit.

# Locks

uEdit defines locks on some features. For example, a lock can be defined so that box movement is prohibited. You should note that while the locks data is maintained at the document model object (for example, in a `UEditDocument ` or `UEditBox` objects have a member named `lockFlags`), the locking implementation is NOT handled in the document model. Rather, where relevant, it is handled by the uEdit application objects (views), or should be handled by the container application, where makes sense.   
This allows a separation between locking by the application for manual operation and locking by automated activities. For example, locking the "resize" ability will just lock the user ability to manually resize a box by dragging, however fitting frame to its content, as a different action possibly triggered by a tool on the application UI, can still work. This is even though both are "resize" options. It works because the manual resize consults the lock, while the button action does not. It is also possible to implement the fitting button so that it consults the lock, in which case it will not function if resize lock is active.