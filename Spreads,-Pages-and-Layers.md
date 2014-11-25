Spreads, Pages and Layers are document objects that are used for placing graphics on them. Spreads provides visual collection of pages that are meant to be placed side by side. Pages, in uEdit, are the actual containers of the graphics. Layers are logical collections of document graphics that can be visible or invisible. When a layer is invisible, all elements included in it become invisible. This allows the user to implement themes or versioning very easily.

The following explains about the uEdit object model objects representing spreads, pages and layers. To demonstrate the related functionality we will add to the tutorial sample (from [getting started](https://github.com/XMPieLab/uEdit-SDK/wiki/Getting-Started-1:-Setting-Up-uEdit)) two buttons. One for adding a page, and one for adding a text box to a page.

# Spreads and UEditSpread

The `UEditSpread` type represents the spreads of a uEdit document. A spread has the following main properties:

1. `pages` (array of `UEditPage`) - pages of the spread. In XLIM implementations there is just one page per spread.
2. `master` (`UEditMaster`) - reference to the master spread. The master spread determines the spread pages width and height, as well as margin dimensions.
3. `madiaValue`,`mediaADOR` (`string`) - for later printing, setting this up will determine a particular media for this spread to be printed on. `mediaValue` is the static or current value for this spread media. To setup variable media use `mediaADOR` and set it up with the matching ADOR name. If `mediaADOR` is setup to a valid ADOR name, then `mediaValue` will have the previewed value for the current record.
4. `visibilityADOR` (`string`), `visible` (`boolean`) - Visibility ADOR may be assigned to a spread to make it turn on and off between recipients. When used `visible` property will have its current visibility indication.

Manipulating the `pages` array directly to add/remove/move pages in the spread is not desirable as such changes do not trigger events, and so may not be responded to by the uEdit application. Instead use the methods available with `UEditSpread`:

1. `insertPage(inIndex,inPage)` - insert a page to a spread. `inIndex` marks the position in the array, `inPage` is the page object to add.
2. `deletePage(inPage)` - delete a page from a spread. `inPage` is the page object to delete
3. `movePageInSpread(inPage,inPageToBeAfter)` - change page order in a spread. Normally this would not be required, as spreads in XLIM are 1 page per spread. However, if ever makes sense use this method to change the order of pages. `inPage` is the page to move so that it will be after `inPageToBeAfter`. passing null for `inPageToBeAfter` will place the page at the end of the spread.

## Spreads in the document

The spreads of the document are available through the `spreads` collection of a `UEditDocument` object. To manipulate this collection use the following methods:

1. `insertSpread(inSpread,inIndex)`. Insert a spread to the document spread list. Will assign a default master if one is not assigned already to the spread
2. `deleteSpread(inSpread)`. Delete a spread from the document list
3. `moveSpread(inSpread,inSpreadToBeAfter)`. Move a spread to be before `inSpreadToBeAfter`. if null is passed, spread would be placed at the end of the spreads list

## UEditSpreadView, UEditDocumentView and lock aware methods

`UEditSpreadView` is a type used in uEdit application to represent the application appearance and behavior of a `UEditSpread`. It is mostly not interesting to an API user, other than its *lock aware* methods. These methods implement matching methods on `UEditSpread` but adhere to locks. For example, if `insertPage` is called on `UEditSpread` it is allowed always and the page is inserted. However, if it is called on `UEditSpreadView` and there's a `LockFlags.kPageCreate` active on the document, it will not be carried out.

To get a `UEditSpreadView` for a `UEditSpread` object of the document displayed in uEdit use the `findSpreadView` method of `UEditDocumentView`. For example, the following gets the spread view for the first spread:

````javascript
uEditObject().getDocumentView().findSpreadView(uEditObject().getDocument().spreads[0]);
````

The following lists the lock aware methods and the locks that affect them:

1. `insertPage(inIndex,inPage,inIgnoreLocks)` - LockFlags.kPageCreate
2. `deletePage(inPage,inIgnoreLocks)` - LockFlags.kPageDelete
3. `movePageInSpread(inPage,inPageToBeAfter,inIgnoreLocks)` - LockFlags.kPageOrder

Note that the signature for all methods is pretty much the same as the matching document methods, other than an addition `inIgnoreLocks` parameter. This parameter allows you to sometimes ignore the locks when calling this method.

Similar methods exist in `UEditDocumentView` for manipulating the spreads list:

1. `insertSpread(inSpread,inIndex,inIgnoreLocks)` - LockFlags.kPageCreate
2. `deleteSpread(inSpread,inIgnoreLocks)` - LockFlags.kPageDelete
3. `moveSpread(inSpread,inSpreadToBeAfter,inIgnoreLocks)` - LockFlags.kPageOrder


