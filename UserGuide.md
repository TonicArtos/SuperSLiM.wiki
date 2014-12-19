# User's Guide

# Getting Started
## Adding to your project
## The Layout Manager
## The Section Layout Managers
### Linear Section Layout Manager
## XML Attributes and Layout Parameters
SuperSLiM uses layout parameters to load per view data about the views coming from the RecyclerView adapter. When you bind your data to your ViewBinders in your adapter your can programmatically use the SuperSLiM LayoutParams, or use XML views with the attributes appropriately set.

## All Item Views
### Required
#### slm_section
*integer*  
The section to which the view belongs. It is expected for section numbers to be more than zero. It is advisable for section numbers to be unique.

#### slm_sectionFirstPosition
*integer*  
Adapter position of the first view in the section. This is often a header view, and is the only valid location for a header view in a section.

### Optional
#### slm_isSticky
*boolean*  
Indicate if the view is sticky. Typically used only for headers, but some SectionLayoutManagers may use it for sticky content items.

## Header Views
### Required
#### slm_isHeader
*boolean*  
Indicate if the view is a header. If it is a header it must be the first view of its section.

#### slm_alignHeader
*enum*  
How to position the header relative to its associated section.  
Options are one of;  
**inline** - Position header above the section.  
**start** - Position the header to the start side of the section (for left to right languages this is the left side).  
**end** - Position the header to the end side of the section.  
**overlay_start** - Position the header to the start side of the section, over the top of the section contents.  
**overlay_end** - Position the header to the end side of the section, over the top of the section contents.  

### Optional
#### slm_headerStartMargin
*enum|dimension*  
The header start margin is the area alloted only for headers on the start side of the section. A start aligned header will align to the section edge of the start margin and overflow off the start side of the RecyclerView if it is too large..  
Options are one of;  
**match_header** - Match the margin size to the header size.  
**dimension** - A dimension value such as 32dips.  

#### slm_headerEndMargin
*enum | dimension*  
The header end margin is the area alloted only for headers on the end side of the section. An end aligned header will align to the section edge of the header margin and overflow off the end side of the RecyclerView if it is too large.  
**match_header** - Match the margin size to the header size.  
**dimension** - A dimesion value such as 32 dips.  