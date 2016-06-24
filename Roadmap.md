# Superseded by [Trello page](https://trello.com/b/g3Wctuey)

## Changes planned for the next version - v0.5.0
- Staggered grid section layout.
- Data change animations.
- Elevation changes for stickied headers on Android 5+. [Proposal](Sticky-elevation-proposal).
- Sticky header watcher (notifications on state change). [Proposal](Sticky-elevation-proposal). 

## Future feature ideas
*Submit feature requests to the bug tracker to get things in here.*

**Fast scroller**  
This idea is to have a fast scroller like the ListView. [#5](../issues/5)
- Scroller smoothly scrolls to positions.
- Can optionally scroll to section header or start item, skipping section content.
- Could use a section indexer type interface to load extra data like slider trough decorations and pop-up views.
- Other options like auto-hide, customisable appearance…

**Selection support**
- API for section layout manager selection support.
- Headers can select entire section groups.
- Selection can be locked to a single section.

**Drag support**
- Headers can drag entire section groups.
- Section constrained drag.
- Bundling, multiple selected items can be dragged together.
- Drag support across section boundaries.
- View passing to a drag and drop overlay so you can drag items to outside elements.

## Compatibility
*Raise an issue in the [tracker](https://github.com/TonicArtos/SuperSLiM/issues) for views that should probably work in SuperSLiM and things will turn up here.*