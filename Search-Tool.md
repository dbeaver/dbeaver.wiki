<!-- frontmatter client=Desktop -->
<!-- META products: [CE, LE, EE, UE, TE] -->
<!-- START doctoc -->
#### Table of contents
- [Search view](#search-view)
- [Search history](#search-history)
  - [Remove previous search queries](#remove-previous-search-queries)
<!-- END doctoc -->


Where you search in DBeaver depends on what you're looking for:

- [Find in results](Data-Search) (<kbd>Ctrl+F</kbd> / <kbd>⌘+F</kbd>): a value in an open result set.
- [Database metadata search](DB-Metadata-Search): tables, columns, procedures, and other database objects.
- [Database full-text search](DB-Full-Text-Search): a value stored anywhere in the database.
- [File search](File-Search): text inside files in your workspace, such as SQL scripts.
- [Git search](Git-Search) ![](images/commercial.png 'Available only in PRO'): commits in a Git-versioned project, by message, author, committer, or SHA-1 ID.

> **Note**: Find in results works differently from the other four - it searches an open result set directly and doesn't
> use the Search view described in this article. See [Data search](Data-Search) for details.

Database metadata search, database full-text search, file search, and Git search share the same Search window and
results view, described in this article. To open it, select the **Search** button (![](images/icons/search-icon.png))
on the main toolbar.

> **Note**: The toolbar is customizable. For further information, refer to [Toolbar Customization](Toolbar-Customization) article.

## Search view

Search results for any of the search types appear in a separate Search view.

![](images/ug/search/Search-results-view.png)

The view contains a toolbar that provides common tools for all types of search as well as specific tools for the File
Search type.

| Button                                                                              | Name                             | Description                                                                                                                                                                                                                                                                                           |
|-------------------------------------------------------------------------------------|----------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| ![](images/icons/run-current-search-button.png)                                     | **Run the Current Search Again** | Refreshes the search results                                                                                                                                                                                                                                                                          |
| ![](images/icons/cancel-search-grey.png)/![](images/icons/cancel-search-active.png) | **Cancel Current Search**        | - Active state (red) indicates that the search is still in progress and appears if the search takes some time to complete. Clicking the button in this state stops the current search.<br/>- Inactive state (grey) indicates that the search is complete. The button in this state is non-actionable. |
| ![](images/icons/previous-searches-button.png)                                      | **Show Previous Searches**       | - Clicking the button itself opens the Previous Searches window.<br/>- Clicking the arrow next to the button opens a dropdown menu.<br/>See the **Search History** section further in this article.                                                                                                   |
| ![](images/icons/pin-search-view-button.png)                                        | **Pin the Search View**          | Ties the current search results to the Search view. If you click this button, the current results stay in the view while the results of the next search appear in a new Search view. Otherwise, every new search replaces the previous results with new results.                                      |

> For information about specific tools of File search, see the [File Search](File-Search) article.

If the search is short, the results appear almost instantly. But if it takes some time, the Search view indicates the
progress in the following ways:

- The **Cancel Current Search** button in the toolbar has the Active state (![](images/icons/cancel-search-active.png))
- The progress bar appears in the bottom-right corner of the view indicating the
  process: ![](images/icons/search-progress-field.png)
- The button to show the search progress in a separate view (![](images/icons/show-progress-button.png)) appears in the
  bottom-right corner of the view next to the search progress bar. Clicking the button opens the Background Tasks view:

![](images/ug/Background-tasks-view.png)

## Search history

DBeaver stores the history of search queries made during the current session. You can reopen the Search view with results of a previous search query. You can also remove individual queries and clear the history.
To manage the search history, use the **Show Previous Searches** button in the toolbar (![](images/icons/previous-searches-button.png)).

To open the results of a previous search query, do one of the following:

- Click the arrow next to the **Show Previous Searches** button in the toolbar and then click the query in the dropdown
  list:

    ![](images/ug/Search-history-menu.png)

- Click the **Show Previous Searches** button (![](images/icons/previous-searches-button.png)) or the arrow next to it and
  then **History** on the dropdown menu to open the Previous Searches window. Then, in the window, click the query and
  then either click **Open** to open it in the active Search view or click **Open in New** to open it in a new view.

### Remove previous search queries

To remove one or more of the previous search queries:

1. Click the **Show Previous Searches** button in the toolbar or click the arrow next to it and then **History** on the
   dropdown menu. The Previous Searches window opens.
2. Click the query to remove or select several of them by clicking and simultaneously holding the <kbd>Ctrl</kbd> key (or <kbd>⌘</kbd> key on macOS).
3. Click **Remove**.

To clear the history by removing all previous queries, click the arrow next to the **Show Previous Searches** button on
the toolbar and then click **Clear History** on the dropdown menu.