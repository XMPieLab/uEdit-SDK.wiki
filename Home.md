Welcome to XMPie uEdit Wiki.

uEdit is a document designer that you can embed in your web application.    

Developed in HTML5, uEdit is ideal for the development of document customization applications for both mobile devices and desktop computers. The documents that can be created and edited in uEdit are based on XMPie XLIM document format. As a result, uEdit can be used as an editor for documents hosted on XMPie systems, such as uProduce and uStore.

## **Features**

uEdit supports the following features:

* JQuery plugin, easily embedded in your web page when attaching to a plain DIV
* Simple to use main canvas, interactive with touch, mouse and keyboard
* Full WYSIWYG with XMPie XLIM Format
    * Support of all XLIM elements (excluding tables)
    * Text composition is identical to XLIM composition engine
    * uEdit can use any font supported by the XLIM engine
    * Can be integrated with uProduce for fetching documents, fonts, images and ADOR preview data
* Full XMPie dynamic document preview
    * ADORs population (Text, Image, Visibility, etc.). Especially - Rich text import
    * Automatic copy fitting and auto-flow for text
    * Automatic image fitting
    * Easy switch between preview and default views, browsing between records
* Undo/Redo, Zoom, Go to page
* Lock elements for editing
* Rich text editor mode, allowing to create XNIP segments for text and text file ADORs
* Comprehensive API:
    * Javascript controlled
    * Document can be completely manipulated programatically
    * Application view can be adapted using JavaScipt and preset options
    * Document changes and user interaction can be easily detected and reflected in the host application GUI


## **Documentation references**

Use these links to get information about uEdit:
- Getting started with uEdit
    - [uEdit Setup](https://github.com/XMPieLab/uEdit-SDK/wiki/Getting-Started-1:-Setting-Up-uEdit) - How to setup a web page with uEdit
    - [Setting Up Documents](https://github.com/XMPieLab/uEdit-SDK/wiki/Getting-Started-2:-Setting-Up-Documents) - Creating, Loading, Saving and documents in uEdit
    - [Referring to Document Resources](https://github.com/XMPieLab/uEdit-SDK/wiki/Getting-Started-3:-Referring-to-Document-Resources) - Letting uEdit know about images and fonts
    - [uEdit main application methods](https://github.com/XMPieLab/uEdit-SDK/wiki/Getting-Started-4:-uEdit-Main-Application-Methods) - Zooming, Undo/Redo, go to page and other general application activities
    - [Implementing the Underline Button](https://github.com/XMPieLab/uEdit-SDK/wiki/Getting-Started-5:-Implementing-the-Underline-Button) - Implementing a control that edits the document
    - [ADORs Preview](https://github.com/XMPieLab/uEdit-SDK/wiki/Getting-Started-6:-Previewing-ADOR-Objects) - Setup ADORs Preview for dynamic documents
- [[UEdit Canvas]] - User interaction on the uEdit canvas, and how to customize it
- [[UEdit Objects Overview]] - Overview of the main elements added when including the uEdit javascript code
- [[UEdit Document Model]] - uEdit document types and their structure
    - [[UEdit Document Model Objects]] - General notes on using the uEdit document model objects. Methods, Properties and Events
    - [[Spreads, Pages and Layers]] - How to access and manipulate the pages of the document, as well as the layers and spreads.
        - [[Sample: Adding Pages and Boxes]] - An example showing how to add pages and boxes to pages
    - [[Boxes]] - General discussion of boxes. Boxes contain images, text and lines.
    - [[Colors and Swatches]] - How to use colors in uEdit 
