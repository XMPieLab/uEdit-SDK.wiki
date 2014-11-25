This sample shows how to add a page to a document and a text box to a page. You can read more about manipulating pages of the document in [[Spreads, Pages and Layers]].    

To demonstrate this functionality in we will add to the tutorial sample (from [getting started](https://github.com/XMPieLab/uEdit-SDK/wiki/Getting-Started-1:-Setting-Up-uEdit)) two buttons. One for adding a page, and one for adding a text box to a page.  

The end result sample site is available [here](https://github.com/XMPieLab/uEdit-SDK/tree/master/Spreads%20Pages%20and%20Layers).


## Adding a Page

When adding a page to a document this is what we would like to do:

1. Create a new spread to contain the page.
2. Create a new Page and place it as the only child of the spread
3. Insert the spread to a document at a certain position. In this example we will add the new page/spread after the page currently in view
4. Scroll to the new page

Creating the spread and the page is done with this code:

````javascript
var newSpread = new UEditSpread();
newSpread.insertPage(new UEditPage(),0);
````

Creating the objects is done with a simple `new`. The new page is placed as the first child of the spread with `insertPage`.

Getting the current page in view, so we can place the new spread after it is done with:

````javascript
var currentPageIndex = uEditObject().getActualPageInView();
````

`getActualPageInView` returns the index of the page currently in view, where the index is its index in the full page list, whether the visible or not. This is index is the one to use with the array returned by `getPages()` method of the document.

Insertion is done with this code:
```javascript
uEditObject().getDocument().insertSpread(newSpread,
    theDocument.spreads.indexOf(
        theDocument.getPages()[currentPageIndex].parent)+1);
```

The new spread is inserted using `insertSpread`. The index of insertion is the index of the spread of the page which follows this page. This page is indicated by `currentPageIndex`. Using `theDocument.getPages()` result with this index will fetch the `UEditPage` object for this page index. Using its `parent` member we get to the spread. Using `theDocument.spreads.indexOf` with this spread we get the spread index, and adding 1 will provide the next spread index, which is where we want to place the new spread.

Finally, scrolling to the new page is done with:

````javascript
uEditObject().goToActualPage(currentPageIndex+1);
````

which uses `goToActualPage` with the new page index (1 after the current). `goToActualPage` is used as we are using the page index in the actual page list, as oppose to basing our index only on visible pages (in which case we would use `goToPage`).

You can find the complete code for this addition [here](https://github.com/XMPieLab/uEdit-SDK/blob/master/Spreads%20Pages%20and%20Layers/main.js#L329)