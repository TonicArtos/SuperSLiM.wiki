A summary of the functional SuperSLiM components and how to use them.
## Layout manager
The layout manager does most things, but passes the management of content views to section layout managers (SLMs). As such the layout manager needs at least one SLM registered by the user.
```java
LayoutManager lm = new LayoutManager
SectionLayoutManager slm = new LinearSectionLayoutManager(lm);
lm.registerSectionLayoutManager(sectionManagerId, slm);
```
The remaining configuration of the layout manager is provided through attributes or layout parameters provided by your views from a recycler view adapter.

### Attributes and parameters
Attributes and parameters provide both programmatic and declarative methods of configuration for the layout manager and section layout managers.

Layout parameters are used when you bind your data in your adapter:
```java
@Override
public void onBindViewHolder(ViewHolder holder, int position) {
    /** << snip >> **/
    final LayoutParams params = holder.getLayoutParams();
    params.sectionManager = item.sectionManager; 
    params.setFirstPosition(item.sectionFirstPosition);
    holder.setLayoutParams(params);
}
```
While you can do all your configuration using layout parameters, for many features it is often easier to mark up your xml layouts using attributes:
```xml
<Truncated
    app:slm_headerDisplay="start|sticky"
    app:slm_isHeader="true"
    app:slm_section_headerMarginStart="56dip"
/>
```
Should you wish to update your layout parameters for any items in your adapter, you must notify recycler view of the data change:
```java
public void updateItemConfiguration(int position) {
    /** do something that changes items layout parameters **/
    mRecyclerView.notifyItemChanged(position);
}
```

A [reference](Attributes-and-Parameters-Reference) is available with the complete documentation for layout parameters and attributes.

### Implementation
See the [complete documentation](Layout Manager Implementation Details) for implementation details.

## Section layout managers (SLM)
Section layout managers are responsible for the layout of non-header items in each section. Each SLM is registered to an id with the layout manager:
```java
LayoutManager lm = new LayoutManager();

int id = 0;
SectionLayoutManager linear = new LinearSectionLayoutManager(lm);
lm.registerSectionLayoutManager(id, linear);

mRecyclerView.setLayoutManager(lm);
```
The id you choose can be arbitrary, but there must be a SLM registered for each unique value set for the sectionManager layout parameter in each content item.

### Implementations
SuperSLiM provides a number of SectionLayoutManager implementations. Each of the default implementations is stateless and can be used for multiple sections in the same layout manager.

**LinearSectionLayoutManager**  
A ListView like linear layout.

**GridSectionLayoutManager**  
A GridView like layout.

**StaggeredGridSectionLayoutManager**  
*Not yet implemented.*

A [reference](SLM Implementors Guide) is available if you wish to implement your own section layout manager.