<img src="https://github.com/Omega-R/OmegaRecyclerView/blob/master/images/sections_example.gif?raw=true" width="300" height="533" />

# Usage

For usage just add you Views inside OmegaRecyclerView and add "app:layout_section" parameter.
By default your view will have header section.

```
<?xml version="1.0" encoding="utf-8"?>
<com.omega_r.libs.omegarecyclerview.OmegaRecyclerView 
    android:layout_width="match_parent"
    android:layout_height="match_parent">

    <TextView
        android:layout_width="match_parent"
        android:layout_height="100dp"
        android:text="Header"
        app:layout_section="header"/>

    <TextView
        android:layout_width="match_parent"
        android:layout_height="100dp"
        android:text="Footer"
        app:layout_section="footer"/>

</com.omega_r.libs.omegarecyclerview.OmegaRecyclerView>
```

# Control
```
OmegaRecyclerView.setHeadersVisibility(true);
OmegaRecyclerView.setFootersVisibility(false);
```
