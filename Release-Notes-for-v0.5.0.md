**This document is a work in progress. It will be completed with the v0.5.0 release.**

## Release notes for v0.5.0
You should read this if you are updating from v0.4.x to v0.5.x.

### Breaking changes
##### Attribute name change
The XML attribute `slm_section_sectionManager` has been changed to `slm_section_layoutManager`. This is just a string replace, but if you don't fix these lines SuperSLiM will default all your sections to use the linear SLM.

### Non-breaking changes
##### SLM referencing requirement
The section layout manager no longer needs to be referenced on all items, SuperSLiM only looks for it on the first item of each section.

### New features
##### Item decorations
An implementation of `ItemDecoration` is now available. With it you can easily add borders, underlines, padding, or anything else you fancy around your items and headers. See the [documentation]{Using the Item Decorator} on how to use it.