Two more weeks of GSoC have gone by, and we have made a lot of progress
with docmaker (docwriter?) and website generation.

The first few days were spent on adding more functionality to 
[`markify`][markify] and getting the documentation ready for the new
Markdown experience. This was followed by modifying the docmaker so
that it can emit markdown.

- [Part 1: Comment Format Conversion on Master](#part-1-comment-format-conversion-on-master)
    - [Outcome](#outcome)
- [Part 2: Manual Conversion to Evaluate HTML Converters](#part-2-manual-conversion-to-evaluate-html-converters)
    - [Outcome](#outcome)
- [Part 3: Docmaker Can Speak Markdown?!](#part-3-docmaker-can-speak-markdown)
    - [Outcome](#outcome)
- [Other issues](#other-issues)
- [Conclusion (tl;dr)](#conclusion-tldr)
- [What's Next](#whats-next)

[markify]: https://github.com/nikramakrishnan/freetype-docs/wiki/GSoC-Status-Update:-Week-1-&-2#part-3-current-documentation-syntax-to-markdown

## Part 1: Comment Format Conversion on Master

The scripts `docconverter` and `markify` from the `freetype-docs` repository
were applied to the `master` branch of the FreeType Savannah repository.
This was done with 2 monster commits, for the [`src`][src-commit] and 
[`include` and `devel`][include-commit] folders. Turned out there was a bug
that discarded commented `#define` lines. This was reported on the
[mailing list](mail-1), and a [patch](mail-2) was also sent. Thanks to the
report and the patch, I was able to quickly isolate the problem and
[fix][docconverter-fix] the issue. These changes were committed to `master`
later that day, and everything was back to normal.

### Outcome

After these changes, the 'heavy' comment format is gone, and this makes
writing and maintaining comment blocks much more easier.

A nice side effect is that FreeType's header and source files now need
around 1 MB less space.

[src-commit]: https://git.savannah.gnu.org/cgit/freetype/freetype2.git/commit/?id=9ac9060df00010a3eec234a8fea9cded9b8282a1
[include-commit]: http://git.savannah.gnu.org/cgit/freetype/freetype2.git/commit/?id=f999375a9a834666f82928f9ad6293d9b25213a5
[mail-1]: http://lists.nongnu.org/archive/html/freetype-devel/2018-06/msg00011.html
[mail-2]: http://lists.nongnu.org/archive/html/freetype-devel/2018-06/msg00013.html
[docconverter-fix]: https://github.com/nikramakrishnan/freetype-docs/commit/dbd871565b261c5ed9e8677ae9443738d3390891

## Part 2: Manual Conversion to Evaluate HTML Converters

I converted a few API Docs HTML pages to Markdown to compare different
Markdown to HTML converters. Most work in this case was done by Pandoc,
with some manual changes here and there. The theme options were then
[discussed on the mailing list][theme-discussion], and some changes and
additions were recommended. 

### Outcome

Noting these changes, it was decided to work with the Material theme on
MkDocs. The theme would be modified according to FreeType's requirement.

[theme-discussion]: http://lists.nongnu.org/archive/html/freetype-devel/2018-05/msg00161.html

## Part 3: Docmaker Can Speak Markdown?!

I started working on modifying the docmaker, so that it could emit
markdown. There were a few decisions and some problems I faced with this:

* Using the "three backtics" markdown syntax would mean no cross-references
in code blocks, because markdown does not support this as such. I decided to
use the `<pre>` tag instead, which allowed me to have HTML in those blocks.
This meant that I had to implement keyword highlighting manually, and provide
the correct 'relative' links to cross-references.

* All links were converted to the `<a href>` syntax from the markdown syntax
due to inconsistencies in how MkDocs handled and changed these links.

* Field tables required styling, so they have been retained as HTML tables,
instead of markdown tables (which is too tedious to generate programmatically
anyway).

### Outcome

The process of modifying docmaker so that it can emit markdown is almost
complete, and the code can be viewed on the [freetype-docwriter] repository.

[freetype-docwriter]: https://github.com/nikramakrishnan/freetype-docwriter

## Other issues

* Links to field entries were going to the wrong position, due to the topbar
covering the element. I filed an [issue](mkdocs-issue) on the mkdocs-material
repository, but it seems that there is no general fix for this. Currently I
am using a [custom JavaScript snippet][custom-js] to workaround this issue.

[mkdocs-issue]: https://github.com/squidfunk/mkdocs-material/issues/791
[custom-js]: https://nikramakrishnan.github.io/freetype-site/javascripts/extra.js

## Conclusion (tl;dr)

The two weeks were spent on:
* Converting all comments to the 'light' format in the FreeType repository.
* Enabling and adding more conversion functions to [`markify`](markify) to
make the documentation further compatible with markdown syntax.
* Evaluating HTML documentation converters and seleting a candidate for
further development and testing.
* Modifying the docmaker to emit markdown.

Like before, these two weeks also involved a lot of communication with the
mentors and community. Many members provided valuable feedback, which helped
improve many aspects of code, website functionality and visual appearance.

## What's Next

The next phase involves adding code to docmaker to automatically generate
the configuration file required by MkDocs (mkdocs.yml). This will be
followed by testing the generated website, getting feedback, and
implementing these changes.
