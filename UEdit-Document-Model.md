uEdit uses a document model to describe the document edited by the uEdit application. There are two types of documents, per the two modes of uEdit. For the mode of document editing there is a document object of the type `UEditDocument` that is available via `getDocument()` method of the uEdit application object. For the mode of rich text editing the document is actually a rich text document, accessible through the `getText()` method of the uEdit application object. Its type is `UEditRichText`.

This entry describes the structure of either of the document objects.

# UEditDocument

UEditDocument describes a full document with pages, and boxes. The following diargram shows the sub structures in `UEditDocument`:

![UEditDocument members](https://raw.githubusercontent.com/XMPieLab/uEdit-SDK/master/Document%20Model%20Overview/UEditDocument%20model.png)