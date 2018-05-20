This document details the proposed features for the
markdown documentation of FreeType. It also includes
details about current usage and what changes would
be made to it.

- [Bold and italics](#bold-and-italics)
    - [Markdown Usage](#markdown-usage)
    - [Current Usage](#current-usage)
    - [Proposed Usage](#proposed-usage)
- [Cross References and External Links](#cross-references-and-external-links)
    - [Markdown Usage](#markdown-usage)
    - [Current Usage](#current-usage)
    - [Proposed Usage](#proposed-usage)
- [Code Blocks](#code-blocks)
    - [Markdown Usage](#markdown-usage)
    - [Current Usage](#current-usage)
    - [Proposed Usage](#proposed-usage)
- [Tables](#tables)
    - [Markdown Usage](#markdown-usage)
    - [Current Usage](#current-usage)
    - [Proposed Usage](#proposed-usage)
- [Markup Tags](#markup-tags)
- [Other Markdown Features](#other-markdown-features)
- [A note on comment blocks and tags](#a-note-on-comment-blocks-and-tags)
- [References](#references)

## Bold and italics

### Markdown Usage

```
Emphasis, aka italics, with *asterisks* or _underscores_.

Strong emphasis, aka bold, with **asterisks** or __underscores__.
```

### Current Usage

```
Currently, italics is with _underscores_ and bold is *asterisks*.
```
Example usage:

```
(...)                                                                
*TrueType* *fonts* *with* *native* *bytecode* *hinting*
(...)
algorithm that returns _very_ quickly when the two boxes
(...)
```

This requires each character to be in asterisks separately.
This is because the regex only supports words, underscore and
hyphens.

### Proposed Usage

This was mainly done to avoid conflict with the asterisk at the
end of a comment line. This is not a problem now, because the 
new format does not have asterisks at the end of a line. The line
above can be changed to:


```
(...)                                                                
**TrueType fonts with native bytecode hinting**
(...)
algorithm that returns _very_ quickly when the two boxes
(...)
```

## Cross References and External Links

### Markdown Usage

There are two ways to create links.
```
[I'm an inline-style link](https://www.google.com)

[I'm a reference-style link][Arbitrary case-insensitive reference text]

[You can use numbers for reference-style link definitions][1]

Or leave it empty and use the [link text itself].

URLs and URLs in angle brackets will automatically get turned into links. 
http://www.example.com or <http://www.example.com>.

Some text to show that the reference links can follow later.

[arbitrary case-insensitive reference text]: https://www.mozilla.org
[1]: http://slashdot.org
[link text itself]: http://www.reddit.com
```

### Current Usage

Cross references use `@` symbol in the current documentation.

```
An FT_List iterator function that is called during a list parse    
by @FT_List_Iterate. 
```

### Proposed Usage

I plan to retain the `@foo` format in the documentation for 
convenience, and convert this to a markdown-supported format
while parsing the documentation.  

Example:
```
Header file:
An FT_List iterator function that is called during a list parse    
by @FT_List_Iterate. 

Markdown output:
An FT_List iterator function that is called during a list parse    
by [FT_List_Iterate](ft2-list_processing.md#FT_List_Iterate). 


```

## Code Blocks

### Markdown Usage

<pre lang="no-highlight"><code>```c
extern size_t
pb_varint_scan(const uint8_t data[], size_t left) {
  assert(data && left);
  left = left > 10 ? 10 : left;
```
</code></pre>
Output:
```c
extern size_t
pb_varint_scan(const uint8_t data[], size_t left) {
  assert(data && left);
  left = left > 10 ? 10 : left;
```

### Current Usage

Curly brackets are used for code blocks:
```
{                                                                  
  #define FT_ENC_TAG( value, a, b, c, d )  value                   
}
```

### Proposed Usage

Example 1: C code
<pre lang="no-highlight"><code>```c
  #define FT_ENC_TAG( value, a, b, c, d )  value                   
```
</code></pre>

Example 2: Pseudo code

<pre lang="no-highlight"><code>```
  FT_GlyphSlot  slot     = face->glyph;
  FT_Pos        origin_x = 0;


  for all glyphs do
    (...)

    origin_x += slot->rsb_delta - slot->lsb_delta;
  endfor                   
```
</code></pre>

Highlighting can be disabled for blocks which do not specify
language.

## Tables
### Markdown Usage
```
First Header | Second Header | Third Header
------------ | ------------- | ------------
Content Cell | Content Cell  | Content Cell
Content Cell | Content Cell  | Content Cell
```
HTML tables are also understood by markdown.

### Current Usage
Example:
```
@Input:
  pathname   :: A path to the font file.

  face_index :: See @FT_Open_Face for a detailed description of this
                parameter.
```

### Proposed Usage

I plan to retain this, as making a markdown table is tedious
and the current format can be converted to a markdown table
while parsing.

(Added based on [suggestion][table-suggestion] on mailing list)  
We avoid the vertical alignment of `::', to make it easier to 
add new fields.

Example:
```
@Input:
  pathname ::
    A path to the font file.

  face_index ::
    See @FT_Open_Face for a detailed description of this
    parameter.
```


## Markup Tags

Markup tags are in the `@Foo:` format. Tags will be 
retained to separate parts of the documentation.

Example Usage:
```c
  /************************************************************************
   *                                                                       
   * @Function:                                                            
   *   FT_Do_Magic                                                   
   *                                                                       
   * @Description:                                                         
   *   A function that performs magic                                           
   *                                                                       
   * @Input:                                                               
   *   object :: Object to perform magic on                          
   *                                                                       
   *   spell  :: The spell to perform        
   */
```

**Note**: Currently, the `<Foo>` format is also in use.
This will be converted to the `@Foo` format with 
`docconverter`.

## Other Markdown Features

Depending on the converter to be used, some features
and/or extensions may or may not be available.

Assuming [MkDocs] is used, it supports most of the
[CommonMark Spec][Markdown Spec], along with a few handy extensions,
which can be found [here][mkdocs-writing-docs].

## A note on comment blocks and tags

The FreeType documentation comment blocks use two
formats for comment blocks and markup tags.

This will be unified and all documentation comment
blocks will be converted to the lighter of the two
formats. More information [here][docconverter].

## References

[adam-p's Markdown Cheatsheet][Markdown Cheatsheet]  
[MkDocs Documentation Reference][MkDocs Reference]  
[FreeType API Reference][FreeType Reference]

[table-suggestion]: http://lists.nongnu.org/archive/html/freetype-devel/2018-05/msg00114.html
[Markdown Spec]: https://spec.commonmark.org/0.28/
[MkDocs]: http://www.mkdocs.org
[mkdocs-writing-docs]: http://www.mkdocs.org/user-guide/writing-your-docs/#markdown-extensions
[docconverter]: https://github.com/nikramakrishnan/freetype-docs/blob/master/README.md
[Markdown Cheatsheet]: https://github.com/adam-p/markdown-here/wiki/Markdown-Cheatsheet
[MkDocs Reference]: http://www.mkdocs.org/user-guide/writing-your-docs/
[FreeType Reference]: https://www.freetype.org/freetype2/docs/reference/ft2-index.html