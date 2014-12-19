# Roadmap
## Now
*Things here are a high priority.*
- Grid section layout.
- Staggered grid section layout.
- Scroll bar.
- Programmatic scrolling.

## At some time
*Basically a bunch of good ideas. Submit feature requests to the bug tracker to get things in here.*
- clipWhenSticky - a header flag and xml attr.
Any header with this set to true will stop section child views from being drawn under the header.
- Enhancements for dataset changes.
Mostly animations but there may need to be API changes for SectionLayoutManagers.

**Selection support**
- API for section layout manager selection support.
- Headers can select entire section groups.

**Drag support**
- Headers can drag entire section groups.
- Section constrained drag support.
- Drag support across section boundaries.

## Documentation priorities
*Other documentation will be written, but these are important for now.*
- User guide and XML attr reference.
- Guide to implementing a SectionLayoutManager.
- Documentation for the fill strategy and its corner cases.

## Compatibility
*Raise an issue in the [tracker](https://github.com/TonicArtos/SuperSLiM/issues) for views that should probably work in SuperSLiM and things will turn up here.*

## Completed Major Features
**18-12-2014**
- Linear section layout.
- Margin headers.
- Overlay headers.
- Sticky headers.
- A Layout manager with per section headers and layouts.