# Welcome to the document-browser

Project name is temporary – no idea for better name for now. It is in very early stages of development. For now it aims for simple and ergonomic file browser and viewer. Who knows in what direction it will go...

## What is done:
- simple, minimalistic GUI app, driven by keyboard shortcuts and mouse
- view one or more PDF, EPUB or some other format files, each in single window
- go between pages, zoom page, choose grayscale or RGB view
- remember document or set of documents, their page and zoom at exit and open last viewed file(s) at start
- open file through selection from disk or from history of previously viewed files
- multiple views (view many different files at once)
- help view for key shortcuts
- lot of bugs :)

## To do list:
- scrollbars in main view
- file check before opening; don't close when file is corrupted or in improper format
- browse and manipulate history of viewed files
- multiple views (of single file)
- file browser panel (view collections of documents)
- file comments / notes (stored externally to document file)
- file metadata (stored externally to document file)
- user definable key shortcuts
- view collections of files as document (for example folder of photos as sequence of images) – easily swith between documents

## History

Project starting point was one of the examples from PyMuPDF – https://github.com/pymupdf/PyMuPDF-Utilities/blob/master/examples/browse-document/browse.py. 

Now it evolved and almost all code is written from scrath.

