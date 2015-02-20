SuperSLiM is easy to include in your project and to use.
## Adding to your project
**Lastest Packaged Version**  
[![Maven central version](https://maven-badges.herokuapp.com/maven-central/com.tonicartos/superslim/badge.svg?style=flat-square)](https://maven-badges.herokuapp.com/maven-central/com.tonicartos/superslim)

### Gradle
The easiest way to add SuperSLiM to your project is to register it as a dependency in your build.gradle file. Substitute VERSION with the number given in the badge above, or + if you always want to use the latest version available.
```groovy
dependencies {
    compile 'com.tonicartos:superslim:VERSION'
}
```
### Legacy Maven
For people using maven as a build system the following may be useful. Substitute VERSION with the latest version number displayed in the maven badge above.
```xml
<dependency>
    <groupId>com.tonicartos</groupId>
    <artifactId>superslim</artifactId>
    <version>VERSION</version>
</dependency>
```
### Other
**Manual AAR with Gradle**  
The .aar file for SuperSLiM is available from Maven Central and can be added manually to your libs folder inside your project. Add the following to your build.gradle file to compile .aar packages in your lib folder.
```groovy
dependencies {
     compile fileTree(include ['*.aar'], dir: 'libs')
}
```
## Basic usage
Create your recycler views in the usual way, create a LayoutManager, register one or more SectionLayoutManagers, and attach an adapter for the data to be displayed:
```java
@Override
public void onViewCreated(View view, Bundle savedInstanceState) {
    super.onViewCreated(view, savedInstanceState);

    LayoutManager lm = new LayoutManager();

    // Create a linear section layout.
    SectionLayoutManager linear = new LinearSectionLayoutManager(lm);

    // Create a grid section layout with a reflexive number of columns.
    SectionLayoutManager grid = 
        new GridSectionLayoutManager(lm, getActivity());
    grid.setColumnMinimumWidth(
        (int) getResources().getDimension(R.dimen.grid_column_width));

    // Register section layouts with id to be referenced in item views.
    lm.registerSectionLayoutManager(0, linear);
    lm.registerSectionLayoutManager(1, grid);

    // Add layout manager to recycler view.
    RecyclerView recyclerView = 
        (RecyclerView) view.findViewById(R.id.recycler_view);
    recyclerView.setLayoutManager(lm);
    recyclerView.setAdapter(mAdapter);
}
```

The adapter has to do a little more work than a regular RecyclerView.Adapter. The adapter must ensure configuration details for sections are embedded in bound item views using layout parameters:
```java
@Override
public void onBindViewHolder(ViewHolder holder, int position) {
    final Item item = mItems.get(position);

    // A content binding implementation.
    holder.bindItem(item);

    /** Embed section configuration. **/
    final LayoutParams params = holder.getLayoutParams();

    // Must match an id registered for a SectionLayoutManager.
    params.sectionManager = item.sectionManager; 

    // Position of the first item in the section. This doesn't have to
    // be a header. However, if an item is a header, it must then be the
    // first item in a section.
    params.setFirstPosition(item.sectionFirstPosition);
    holder.setLayoutParams(params);
}
```

It is important to note that setting the *section manager* and *first position* of each section is **required** for all views provided by the adapter.

As shown here with the section headers, you can embed any configuration using [XML attributes](Content View Attributes and Parameters) rather than using LayoutParams directly:
```xml
<!-- TextView as a section header. -->
<!-- Add android:textDirection="locale" to support RTL languages. -->
<TextView
    android:id="@+id/text"
    xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    xmlns:tools="http://schemas.android.com/tools"
    android:layout_width="wrap_content"
    android:layout_height="wrap_content"
    android:textDirection="locale"
    app:slm_headerDisplay="start|sticky"
    app:slm_isHeader="true"
    app:slm_section_headerMarginStart="56dip"
    tools:text="Header Item"
    />
```

Make sure you have the right number of view types, and be sure to inflate the header correctly when creating your ViewHolders:
```java
@Override
public int getItemViewType(int position) {
    return mItems.get(position).isHeader ? 
        VIEW_TYPE_HEADER : VIEW_TYPE_CONTENT;
}

@Override
public ViewHolder onCreateViewHolder(ViewGroup parent, int viewType) {
    LayoutInflater inflater = LayoutInflater.from(parent.getContext());
    View view;
    if (viewType == VIEW_TYPE_HEADER) {
        view = inflator.inflate(R.layout.header_item, parent, false);
    } else {
        view = inflater.inflate(R.layout.content_item, parent, false);
    }
    return new ViewHolder(view);
}
```

Read the [User's Guide](User's Guide) for more information.