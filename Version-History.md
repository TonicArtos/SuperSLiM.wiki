Refer to the commit log for a detailed change-log. This document gives a high level overview of the changes made in each version released.

Changes are listed on day they were made publicly available after the last tagged version. It can be read that anything below a tag title are the changes included in that tag.

## HEAD
## 0.2.1
**17-02-2015**
- Add methods required for infinite scrolling. [#22](../issues/22).
- Fix extraneous creation of view holders by grid section layout manager. [#15](../issues/15).

## 0.2.0
**12-02-2015**
- Clearer naming to better convey meaning of attributes and layout parameters and their values. [Updated documentation](../wiki/Content-View-Attributes-and-Parameters).
- Change from using a factory to instantiate SectionLayoutManagers to registering SLMs to ids.

**11-02-2015**
- Support for RTL layout direction.

## 0.1.0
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
