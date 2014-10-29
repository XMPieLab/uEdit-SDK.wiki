Welcome to the *Getting Started* track. Follow steps 1 to 6, to learn about setting up uEdit as part of your application. The track will go through setting up uEdit, loading documents to it, creating buttons to edit the document and previewing ADOR Objects in the document.

# uEdit Plug-in

uEdit is implemented as a [jQuery](http://jquery.com/) plugin that transforms a plain HTML DIV element into a document editor. You can assign uEdit to one or more DIVs, depending on how many editors you want on your page. Once it is set up, you can create or load documents to it.

This chapter will follow the steps for the initial setup of uEdit. 

# Setting up uEdit

## Place the uEdit Folder in Your Website

The uEdit product folder contains the required materials for the uEdit plugin. It contains scripts, style sheets, cursors and fonts used in uEdit.
The first step to incorporating uEdit into your website would be to place this folder somewhere in your website.   
In the code examples, we will assume that you placed it in the root of your website.

## Set Up Script and Style Sheet References

In the webpage that is intended to display uEdit, perform the following steps:

* Add a CSS reference to uEdit CSS. Assuming that you put the uEdit folder in your site root, this should be the reference:
```html
<link href="UEdit/UEdit/output/css/UEdit.min.css" rel="stylesheet" media="screen">
```

* Add a script reference to jQuery. jQuery is required for uEdit to run. Add a reference to it. In this example we will use the jQuery CDN URL:
```html    
<script src="https://code.jquery.com/jquery-2.1.1.min.js"></script>
```

* Add a script reference to uEdit JavaScript:
```html
<script src="UEdit/UEdit/output/UEdit.min.js"></script>
```

## Set Up Cursor References

In order for Internet Explorer to show special cursors used in uEdit, you should include the following definitions in your website style sheet:    
```css
.UEdit-rotate-proxy
{
    cursor: url('./uEdit/uEdit/output/images/rotate.cur'),url('../images/rotate.cur'), all-scroll;  
}
.UEdit-link-state
{
    cursor: url('./uEdit/uEdit/output/images/link.cur'),url('../images/link.cur'), alias;  
}
.UEdit-locked
{
    cursor: url('./uEdit/uEdit/output/images/lock.cur'),url('../images/lock.cur'), alias;  
}
```

In each of the class definitions, make sure that the first URL address (there are two), defines the path to the rotate.cur,link.cur, lock.cur relative to the html page showing uEdit.

## Plug uEdit to a DIV

Hooking a DIV with uEdit is done in the same manner as with other jQuery plugins, using the `UEdit` jQuery plugin function. For example, assume that you have a DIV with the id `uedit-control`:    

```javascript
$(document).ready(function()
{
	$('#uedit-control').UEdit({
                                width:700, 
                                height:500
                            });

});
```

The call to `UEdit` was provided with the width and height required for the uEdit main canvas - 700 X 500. There are other options that you can place in the parameter passed to uEdit. They are discussed in the uEdit object reference.

Done!     
At this point you should see a large gray area in your web page. Continue to [[Getting Started 2: Setting Up Documents]] to see how to create a new document in uEdit or load a XLIM file to it.

# A ready example

You can review an example following these first steps in [here](https://github.com/XMPieLab/uEdit-SDK/tree/master/uEdit%20Setup). To see how it works, just download the sample folder contents, place the uEdit folder in it and double-click the index.html page.


# Notes about 3rd party libraries usage

uEdit uses jQueryUI and a minimal version of Bootstrap in its implementation. If you want to use jQuery UI or Bootstrap if your site independently of uEdit, there are some items that should be handled:

* If you are using jQueryUI JavaScript in your site, make sure to include jquery.ui.touch-punch.min.js (included in uEdit folder) AFTER the jQueryUI JavaScript include, so that uEdit functions properly on touch devices. See below:
```html
<script src="UEdit/touchpunch/jquery.ui.touch-punch.min.js"></script>
```

* If you are using Bootstrap or jQueryUI in your website, you should place their CSS files after uEdit CSS, as uEdit includes them, and you probably want to override its definitions. It is OK to use a different version of Bootstrap or jQuery UI than what is used in uEdit. We keep track of newer versions and make sure that they are compatible.

* If want to avoid possible conflicts with uEdit internal Bootstrap or jQueryUI altogether, you can use the *clean* versions of the uEdit CSS and JS files. Refer to `uEdit.clean.min.css` and `uEdit.clean.min.js` instead of the default versions. You will then have to include your versions of Bootstrap and jQueryUI (CSS and JS). You can avoid including Bootstrap if you do not intend to use uEdit progress dialogs and would rather implement your own. jQuery UI is necessary for the ability to drag boxes in order to move them around.