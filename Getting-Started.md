uEdit is implemented as a [jQuery](http://jquery.com/) plugin that transforms a plain HTML DIV element to a document Editor. You can assign uEdit to one or more DIVs, depending on how many editors you want on your page. Once it is setup you can create or load documents to it and the viewer of the webpage can edit this document.

This chapter will follow the steps for the initial setup of uEdit. You can review the site that will be created here in https://github.com/XMPieLab/uEdit-SDK/tree/master/uEdit%20Setup.

## Place the uEdit folder in your website

The uEdit product folder contains the required materials for the uEdit plugin. It contains scripts, stylesheets, cursors and fonts used in uEdit.
The first step to incorporating uEdit into your website would be to place this folder somewhere in your website.   
In the examples we will assume that you placed it in the root of your website.

## Setup Script and Style sheet references

In the webpage that is intended to display uEdit do the following:

* Add a CSS reference to uEdit CSS. Assuming that you put the uEdit folder in your site root this should be the reference:
```html
<link href="UEdit/UEdit/output/css/UEdit.min.css" rel="stylesheet" media="screen">
```

* Add a script reference to jQuery. jQuery is required for uEdit to run. Add reference to it. In the example the jQuery CDN URL is used:
```html    
<script src="https://code.jquery.com/jquery-2.1.1.min.js"></script>
```

* Add a script reference to uEdit javascript:
```html
<script src="UEdit/UEdit/output/UEdit.min.js"></script>
```

## Setup cursor references

In order for internet explorer to show special cursors used in uEdit you should include the following definitions in your website style sheet:    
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

in each of the class definitions, make sure that the first url (there are two), defines the path to the rotate.cur,link.cur, lock.cur relative to the html page showing uEdit.

## Plug uEdit to a page DIV

Hooking a DIV with uEdit is done in the same manner as other jQuery plugins, using the UEdit jQuery plugin function. For example, assume that you have a DIV with with the id of `uedit-control`:    

```javascript
$(document).ready(function()
{
	$('#uedit-control').UEdit({
                                width:700, 
                                height:500
                            });

});
```

The call to `UEdit` was provided with the width and height required for the uEdit main canvas - 700 X 500. There are other options. They are discussed in the uEdit object reference.

At this point you should see a large Gray area in your web page. In [[Setting Up Documents]] we will see how you would load a document or create a new one.