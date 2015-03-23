*Release notes will be available from v0.5.0 onwards.*

Changes are listed on day they were made publicly available after the last tagged version. It can be read that anything below a tag title are the changes included in that tag.

Snapshots against the next version are often released after finishing major features.

## master (development branch)
### HEAD
**20-03-2015**  
- New section API with subsection support. Substantial changes here, will be fully documented in the release notes.

**03-03-2015**  
- Layout direction support for grid layout and item decorators.
- Item decorators. While you can always use any item decorator you wish, SuperSLiM provides an ItemDecorator subclass that can selectively decorate items by section, position, and section layout manager. They can also target the edges, left, top, right, and bottom, and whether they are internal or external edges. There are a few other options too.

**02-03-2015**  
- Fix stuttering in attr name. `slm_section_sectionManager` is now `slm_section_layoutManager`. [#46](../issues/46).
- Fix requirement that SLM be referenced on all items. Now only required on first item in section. [#42](../issues/42).

## early_release_4 (current stable branch)
### v0.4.7
**17-03-2015**  
- Fix NPE in compute scroll indicator. #62.

### v0.4.6
**16-03-2015**  
- Fix scroll over section with 1 item. #60.

### v0.4.5
**06-03-2015**  
- Fix scroll at content end with grid. #55.

### v0.4.4
**04-03-2015**  
- Fix regression spamming onCreateViewHolder. #50.

### v0.4.3
**03-03-2015**  
- Fix layout requested position (orientation change) when content doesn't fill the recycler view. [#49](../issues/49).
- Fix scroll jumping if content doesn't fill the recycler view. [#47](../issues/47).

### v0.4.1
**02-03-2015**  
- Fix smooth scrolling to sticky header.

### v0.4.0
**27-02-2015**  
- Simpler initialisation.
- Configuration of SLMs through layout params and xml.
- Support for layout params and xml attrs for custom SLMs.
- Support margins.

**26-02-2015**
- New layout implementation.

**25-02-2015**
- New scroll implementation.

## early_release_3
### 0.3.0
**20-02-2015**
- Fix layout corruption on fling. [#35](../issues/35)

**19-02-2015**
- Add scroll indicator. [#14](../issues/14)
- Change layoutId to sectionManager. [#28](../issures/28)

## early_release_2
### 0.2.3
**19-02-2015**
- Fix jump to inline header on scroll. [#31](../issues/31).

### 0.2.2
**18-02-2015**
- Fix NPE for sections without headers. [#27](../issues/27).

### 0.2.1
**17-02-2015**
- Add methods required for infinite scrolling. [#22](../issues/22).
- Fix extraneous creation of view holders by grid section layout manager. [#15](../issues/15).

### 0.2.0
**12-02-2015**
- Clearer naming to better convey meaning of attributes and layout parameters and their values. [Updated documentation](../wiki/Content-View-Attributes-and-Parameters).
- Change from using a factory to instantiate SectionLayoutManagers to registering SLMs to ids.

**11-02-2015**
- Support for RTL layout direction.

### 0.1.0
**10-02-2015**
- Removal of scroll indicator support. Replacement will be made after changes to section layout managers.
- Consolidation of header display configuration into slm_headerDisplay attribute using flags.

**08-01-2015**
- Support back to API 14 in library and example.

**22-12-2014**
- Fixed package name to com.tonicartos.superslim
- Grid section layout.
- Scroll indicator support.
- Smooth scroll to position.
- Scroll to position.
- Example app enhancements for the above features.

**18-12-2014**
- Basic example app.
- Linear section layout.
- Margin headers.
- Overlay headers.
- Sticky headers.
- A Layout manager with per section headers and layouts.
