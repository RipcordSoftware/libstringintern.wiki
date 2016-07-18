`libstringintern` is a C++ 11 library for interning strings. It is thread safe and lock free and should run happily on Intel, PPC and ARM systems.

# API
`libstringintern` has no static state, so any number of interned instances may be created. For example:
```c++
    StringIntern intern1;
    StringIntern intern2;
```

Adding a string is very easy:
```c++
    StringIntern intern;
    auto ref = intern.Add("Hello world");
```

# Design
The call interface to `libstringintern` is very simple. However the internals are much more complex. They are designed to be thread safe and lock free for maximum performance. The main design elements are:
* Hash - a high quality hash value of the string - used to determine string equality
* Page - strings are grouped into pages based on their length
* Nursery - pages are created in the nursery; strings are added to pages here
* Catalog - pages are grouped in the catalog by length
* Archive - the archive contains all pages ordered sequentially from page 0 to page N
* Reference - these are 32bit values which encode the page where the string is located in memory