## Problem
The SectionLayoutManager (SLM) API is clunky.

## Solution
Remove section number/id from each item and determine sections only from the first item which is marked on each item. 

Require the header to be marked with a section type.

The user registers a SLM instance per section type. The section can differentiate sections by the first item for each section and it will also be enough to implement state caching.

Add an invalidation method to SLM to trigger a state clear, if it is caching. There needs to be more thought about the view life-cycle and its interaction with SLMs.

## Advantages
These changes will simplify using marking up views in the adapter.

The user only has to register a few layouts for what is to be used, and determine which layout is used for which section from the adapter end. This is better than the current situation where a factory handles a myriad of sections, which might have different layouts. It will also prevent users from accidentally creating a new SLM for every call to do with section management.