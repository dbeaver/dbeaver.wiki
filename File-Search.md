<!-- frontmatter client=Desktop description="Learn how to search files in DBeaver. You can apply a different search type and use the find and replace function." -->
<!-- META products: [CE, LE, EE, UE, TE] -->
<!-- START doctoc -->
#### Table of contents
- [Search settings](#search-settings)
<!-- END doctoc -->


File search finds text inside files in your workspace, such as SQL scripts, without opening each file individually.

To search file contents for a string, select the **Search** button (![](images/erd/buttons/search-button.png)) on the
main toolbar, or the arrow next to it, then **File Search** on the dropdown menu.

The Search window opens showing the File Search tab:

![](images/ug/search/file-search-window.png)

## Search settings

Enter your search text in **Containing text**, and refine the search with these settings:

| Setting            | Description                                                                                                                                 |
|--------------------|---------------------------------------------------------------------------------------------------------------------------------------------|
| Case sensitive     | Match the exact case of your search text (on by default)                                                                                    |
| Regular expression | Search using regular expressions                                                                                                            |
| Whole word         | Match whole words only, not text inside longer words                                                                                        |
| File name patterns | Limit the search to files matching these patterns, separated by commas                                                                      |
| Derived resources  | Include generated files in the search                                                                                                       |
| Binary files       | Include binary files in the search                                                                                                          |
| Scope              | Choose whether to search the whole workspace, only selected resources, projects that contain the selected resources, or a saved working set |

> **Tip**: In **Containing text**, use `*` to match any string, `?` to match a single character, and `\` to search for a
> literal `*`, `?`, or `\`. In **File name patterns**, use the same wildcards, and prefix a pattern with `!` to exclude
> it, for example `!*.html`.

Select **Replace** instead of **Search** to find and replace the text across all matching files.

Select **Search**. The results appear in a [Search](Search-Tool) view. The results represent a tree or list of files
with the search combination highlighted:

![](images/ug/search/file-search-results-view.png)

The toolbar of the Search view for File search provides more tools in addition to those available for all search types:

| Button                                             | Name                           | Description                                                                                        |
|----------------------------------------------------|--------------------------------|----------------------------------------------------------------------------------------------------|
| ![](images/ug/Show-next-previous-match-button.png) | **Show Next / Previous Match** | Open the file in a separate viewer and move the highlight to the next/previous match, respectively |
| ![](images/ug/Remove-selected-matches-button.png)  | **Remove Selected Matches**    | Removes selected row (row in focus) of the results                                                 |
| ![](images/ug/Remove-all-matches-button.png)       | **Remove All Matches**         | Removes all results in the view                                                                    |
| ![](images/ug/Expand-Collapse-all-buttons.png)     | **Expand/Collapse All**        | Expand/collapse the tree of results                                                                |

The view also provides a view menu (select the **View Menu** button (![](images/ug/View-menu-icon.png)), in the
upper-right corner of the view) that contains the following items:

| Menu item        | Description                                     |
|------------------|-------------------------------------------------|
| **Show as List** | Presents the results in the form of list        |
| **Show as Tree** | Presents the results in the form of tree        |
| **Filters**      | Opens Search Filters dialog box                 |
| **Preferences**  | Opens the Preferences window on the Search page |

Double-click a results row to open it in a separate viewer.