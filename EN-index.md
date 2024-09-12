# Index

This section summarizes common information about the repository and the entire library.

## TOC

- [TOC](#toc)
- [File Prefix](#file-prefix)
- [Injecting CSS Styles](#injecting-css-styles)
- [Naming between File and Tag](#naming-between-file-and-tag)

## File Prefix

When the library is published, a prefix is added to all WebComponent files. Examples include `pure` and `pre-styled`. An underscore separates the prefix from the component name. For instance, the file name would be `pre-styled_animated-details.js`.  
The prefix represents a component group. Each group follows specific implementation patterns. For example, the `pure` group contains only the minimal scripts and CSS intended to be wrapped by other components, while the `pre-styled` group includes components with some styling that can be used immediately upon import.  
To learn more about the details of each group, refer to the respective group's about page in the sidebar.

## Injecting CSS Styles

To apply external CSS to a WebComponent, you can use the `part` attribute as a CSS selector. If you need implementation examples, the `pre-styled` group, which essentially wraps components from the `pure` group, can be a useful reference.

## Naming between File and Tag

There is a connection between the WebComponent file names and their corresponding HTML tags. To match the file name to the tag name, simply replace the underscores with hyphens. For instance, if you use the file `pure_animated-details.js`, the corresponding tag will be `<pure-animated-details></pure-animated-details>`.  
This naming convention may not be meaningful in terms of implementation or usage, but it helps in identifying the tag names from the script's `src` attribute and provides a semantic understanding of the component based on its file name.
