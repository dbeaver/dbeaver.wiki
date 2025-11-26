<!-- frontmatter client=Desktop description="Format SQL instantly in DBeaver. SQL query formatter with shortcuts: auto-format, change case, add comments, trim spaces. Right-click menu." -->
<!-- META products: [CE, LE, EE, UE, TE] -->

To format an SQL text, select it and press <kbd>Ctrl+Shift+F</kbd> or right-click the selected text and click **Format -> Format SQL** on the context menu.

![](images/ug/Format-SQL.png)

To format a script to upper or lower case, highlight the SQL text, then right-click it and click **Format -> To Upper Case / To Lower Case**, respectively, on the context menu.

![](images/ug/Toggle-Upper-Lower-Case.png) 

To comment out an SQL line, press <kbd>Ctrl+/</kbd> or right-click the line and click **Format -> Toggle Line Comment** on the context menu. To uncomment a commented line, manually remove the commenting syntax, or press the same button combination, or right-click the line and click the same item on the context menu.

![](images/ug/Comment-line.png)

To comment out a block of text, select the text, then press <kbd>Ctrl+Shift+/</kbd> or right-click it and click **Format -> Toggle Block Comment** on the context menu. To uncomment a commented block of text, you can either manually remove the commenting syntax or select the same block of text, right-click it and click the same item on the context menu or press the same button combination.

![](images/ug/Comment-block.png)

To trim spaces (leading and trailing) SQL text right-click the selected text or end of string and click **Format -> Trim spaces** on the context menu.

You can choose a part of the text

![](images/ug/Format-Trim-Spaces-Highlighted-String.png)

or put the cursor at the end of the row you want to trim

![](images/ug/Format-Trim-Spaces-Cursor-On-End.png)

You will get the following result:

![](images/ug/Format-Trim-Spaces-Result-One.png)

Or you can choose a part of the text from many lines

![](images/ug/Format-Trim-Spaces-All-Text-Highlighted.png)

Then each of the selected rows will trim, and the final result will be like this:

![](images/ug/Format-Trim-Spaces-Result-Two.png)