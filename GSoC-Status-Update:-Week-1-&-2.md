The first two weeks of GSoC have passed, and the process of revamping the
documentation has started.

The first few days were spent on making some important decisions on how
documentation in code would look like, and what major (and minor) changes
were required, both aesthetically and functionally. This was followed by
a few Python scripts, regexes and more Python scripts.

### Contents
- [Part 1: Standardizing Comment Formats](#part-1-standardizing-comment-formats)
    - [Comment Format 1 with Markup Format 1](#comment-format-1-with-markup-format-1)
    - [Comment Format 2 with Markup Format 2](#comment-format-2-with-markup-format-2)
    - [Outcome](#outcome)
- [Part 2: Writing the Markdown Documenatation Feature Draft](#part-2-writing-the-markdown-documenatation-feature-draft)
    - [Outcome](#outcome)
- [Part 3: Current Documentation Syntax to Markdown](#part-3-current-documentation-syntax-to-markdown)
    - [Outcome](#outcome)
- [Conclusion](#conclusion)
- [What's Next](#whats-next)

## Part 1: Standardizing Comment Formats

This was the first part of making it easier to document code, read and 
maintain it. I worked on this partially during the last few days of the
community bonding period also. 

The FreeType library uses two different formats for comment blocks, and two
formats for markup tags.

### Comment Format 1 with Markup Format 1 
```c
  /*************************************************************************/
  /*                                                                       */
  /* <Section>                                                             */
  /*    gzip                                                               */
  /*                                                                       */
  /* <Title>                                                               */
  /*    GZIP Streams                                                       */
  /*                                                                       */
  /* <Abstract>                                                            */
  /*    Using gzip-compressed font files.                                  */
  /*                                                                       */
  /* <Description>                                                         */
  /*    This section contains the declaration of Gzip-specific functions.  */
  /*                                                                       */
  /*************************************************************************/
```

### Comment Format 2 with Markup Format 2
```c
  /**************************************************************************
  *
  * @Section:
  *    gzip
  *
  * @Title:
  *    GZIP Streams
  *
  * @Abstract:
  *    Using gzip-compressed font files.
  *
  * @Description:
  *    This section contains the declaration of Gzip-specific functions.
  *
  */
```

It is easy to see that format 2 for both comment blocks and markup tags is
lighter, and this 'light' format was chosen for standardization.

With base code from the current `docmaker`, I wrote a Python script to 
process comment blocks line by line, and convert both the block formatting
and Markup tags to the 'light' format.

This code is available as `docconverter` in the [freetype-docs] repository
on GitHub. More information can be found in the [README.md] file.

### Outcome

tl;dr: `docconverter` converts all comment blocks to the 'lighter' format,
making it easier to write and maintain documentation in code.

Running `docconverter` on the [include/][freetype-include] directory of the
FreeType repository also reduces its size by 580 KB.

In a few days, these changes should be visible in the repository, and I urge
all contributors to use the lighter format for future modifications and 
additions to the documentation. This makes it easier to add and delete stuff
and also eliminates the need to indent asterisks at the end of each line.


[freetype-docs]: https://github.com/nikramakrishnan/freetype-docs
[README.md]: https://github.com/nikramakrishnan/freetype-docs/blob/master/README.md
[freetype-include]: http://git.savannah.gnu.org/cgit/freetype/freetype2.git/tree/include


## Part 2: Writing the Markdown Documenatation Feature Draft

The draft includes proposed features for the markdown documentation. It also
includes details about current usage and what changes would be made to it.

For convenience and to cater to specific needs of the FreeType documentation,
some features have been added or retained, which are not part of the standard
markdown syntax. These will be converted to standard markdown by the modified
docmaker. Although this documentation approach can be adopted by anybody,
I would really like to call it 'FreeType Flavoured Markdown' :smile:.

The draft can be read on the [wiki page][markdown-draft] of the same
repository.

### Outcome

A [feature draft][markdown-draft] which details what would be changed and
what would be kept in the documentation in the process of conversion to
markdown.

[markdown-draft]: https://github.com/nikramakrishnan/freetype-docs/wiki/Feature-Draft-of-the-FreeType-Markdown-Documentation

## Part 3: Current Documentation Syntax to Markdown

The current documentation uses a very limited, markdown-like syntax which
is converted to HTML by `docmaker`. This limits how things can be presented.
If a feature needs to be added (like lists or images), it has to be
separately programmed in docmaker, so that it can parse and present it.

With markdown, this is not a problem because it already supports a wide range
of features, from lists and images to even emojis :heart_eyes:!

The process of converting current syntax involves re-formatting bold and
italics text to its markdown counterpart, and changing the formatting of
table fields ([More information][feature-draft-tables]).

This code is available as `markify` in the [freetype-docs] repository
on GitHub. More information can be found in the [README.md] file.

[feature-draft-tables]: https://github.com/nikramakrishnan/freetype-docs/wiki/Feature-Draft-of-the-FreeType-Markdown-Documentation#tables

### Outcome

Current documentation syntax fully converted to markdown, along with specific
extra features (part of the FreeType Flavoured Markdown).

## Conclusion

The first two weeks have shaped the methods and conventions of how FreeType
will be documented, and provided an easier way for contributors to write,
maintain and read documentation.

These two weeks involved a lot of communication with the mentors and
community. There were many comments and feedback which led to changes and
improvements.

## What's Next

The next phase involves modifying `docmaker` so that it can emit markdown.
The markdown output will further be used to generate a static website for the
documentation.
