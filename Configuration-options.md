CKEditor 4.22 internally uses the configuration options in config.js or directly via JavaScript to control HTML output behavior, including how and whether nonbreaking spaces ```` (&nbsp; or @nbsp;)```` and placeholders like `` <p>&nbsp;</p> `` are inserted.

To restrict automatic replacement with @nbsp; or placeholder paragraphs, there isn't a single "ini" option, but the following settings are relevant:

* Preventing Empty Paragraphs
The setting ````config.fillEmptyBlocks = false; ```` ensures that empty block elements like ````<p>```` are not automatically filled with &nbsp;.

By default, CKEditor will attempt to make empty paragraphs visible. This is helpful for editing but often undesirable when inserting code.

* Preventing Space Replacement
Using ````config.entities = false;```` The automatic rewriting of spaces in HTML entities ````(like &nbsp;) ````can be reduced.

Note that CKEditor sometimes still requires such entities for correct HTML rendering between inline elements. There is no perfect way to completely disable this, as rendering is also browser-dependent.

* Avoiding ````<p>&nbsp;</p>````
Copied material, especially from Word/LibreOffice, often produces empty paragraphs with &nbsp;. Setting```` `config.forcePasteAsPlainText = true;` ````pastes plain text, thus eliminating these formatting elements.

Additionally, it can be helpful to implement custom logic using custom paste filters and the `paste` event in the editor to remove unwanted tags.

Summary Example Configuration
````
CKEDITOR.replace('editor1', {
fillEmptyBlocks: false,
entities: false,
forcePasteAsPlainText: true
});
````
These options can be set in the config.js file or directly during editor initialization.

* Custom Plugins and Workarounds

There are also community plugins for granular control of insertion and output behavior—for example, the enterkey plugin for line breaks instead of paragraphs.

* Notes
Some spaces and placeholders are intentionally inserted by the editor to ensure editability and visual consistency.

If your workflow relies on using only <br> instead of ````<p>````, the default behavior of the Enter key is often relevant. With ```` config.enterMode = CKEDITOR.ENTER_BR ````, <br> can be generated everywhere instead of ````<p>````.

The settings shown here largely reduce the unwanted insertion of &nbsp; and ````<p>&nbsp;</p>````, but it is not always possible to prevent it completely in certain copy scenarios.

*** In Typesettercms such parameters are added in [include/tool/Editing.php](https://github.com/gtbu/typesetter-5.3-p8/blob/main/include/tool/Editing.php#L630)  around line 640 and not in config.js !


## Php in Ckeditor 
For security reasons (multiuser). Typesettercms prevents the direct insertion of PHP into the text [automatic commenting](http://typesetter5.bplaced.net/PHP). A common safe solution is to restrict the usage of PHP to certified functions.

A line in Ckeditor's config.js 
````
 CKEDITOR.config.protectedSource.push(/<\?[\s\S]*?\?>/g); 
````
protects PHP code blocks (e.g., <?php ... ?>) from being removed or modified by the CKEditor filter. CKEditor filters potentially dangerous tags by default for security reasons, but this rule preserves them in the source code—however, they become invisible and uneditable in WYSIWYG mode. This is useful for storing PHP snippets within content without them being executed or destroyed.

* Add the above code to [/include/js/ckeditor_config.js](https://github.com/gtbu/typesetter-5.3-p8/blob/main/include/js/ckeditor_config.js) : 
````
59 editor.config.codemirror = {
        enableCodeFolding: false
    }

    // Add this line to protect PHP code
    editor.config.protectedSource.push( /<\?[\s\S]*?\?>/g );
````
You can use
````
{{Title}}
````
To make {{Title}} actually work (i.e., be replaced by the real title), you must use a Plugin or add Custom PHP code.

* To use the following  PHP code,  evtl. function cleanText(&$text) an d function rmPHP(&$text) need further modification (in planning):
````    
<?php echo $page->title; ?>
````

  