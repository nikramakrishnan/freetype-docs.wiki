# GSoC Status Update: Week 5 & 6

6 weeks of GSoC are complete, and we've achieved quite a lot with the API
documentation. This document summarizes the work done in the last 2 weeks.

- [Part 1: Generating the MkDocs Configuration File](#part-1-generating-the-mkdocs-configuration-file)
    - [Outcome](#outcome)
- [Part 2: Browsing the docs locally](#part-2-browsing-the-docs-locally)
    - [Outcome](#outcome-2)
- [Part 3: @Foobar, @foobar or @FooBar?!](#part-3-foobar-foobar-or-foobar)
    - [Outcome](#outcome-3)
- [Conclusion (tl;dr)](#conclusion-tldr)
- [What's Next](#whats-next)

## Part 1: Generating the MkDocs Configuration File

I mentioned this in the 'What's Next' section of the last update. The goal here
was to generate the configuration file `mkdocs.yml` required for building the
docs using MkDocs. I [wrote](https://github.com/nikramakrishnan/freetype-docwriter/commit/479f951aa95fd15243af92791a55028c98391611)
the basic code for `siteconfig.py`, and later integrated it with `tomarkdown.py`
so that the configuration file could be generated *along with* the markdown
files. This both increases the speed and provides atomicity.

This was followed by few (many) feature additions, bugfixes and refactoring.
Docwriter can now generate its own markdown files and config file. All that's
left is to modify makefiles to automatically run docwriter and MkDocs and
generate static docs with a single command.

### Outcome

Docwriter is now capable of generating the MkDocs config file along with the
markdown files.

## Part 2: Browsing the docs locally

MkDocs, in its current version creates a directory for each 'page' and puts an
index.html file. This is great for sites being hosted online, but the problem
arises with local browsing, where 'index.html's are not opened by default.

MkDocs is currently getting ready for a major release, and one of the changes
allow html files to be generated in the outer directory. This is equivalent to
how html docs are generated now. This change is included in their 1.0 release,
which is expected to roll out by the end of summer. I am looking forward to
integrating this with docmaker, whenever available.

The current problem was fixed by adding the `use_directory_urls: true` option
to `mkdocs.yml` config file, which changed all links to add `/index.html` to
them.

### Outcome

The confusion with the docs was resolved (a silly yet interesting [bug](https://github.com/nikramakrishnan/freetype-docwriter/commit/1ce618c3f282f84dbb60e87ddad90ec9a88f2cc1))
and we could now browse the new API docs locally!

## Part 3: @Foobar, @foobar or @FooBar?!

There was an inconsistency in the docs, where some places used @FooBar,
others @foobar and also the @Foobar foramt for markup tags. We discussed
changing all tags to lowercase 
([discussion](https://lists.nongnu.org/archive/html/freetype-devel/2018-06/msg00073.html))
and I then [implemented](https://github.com/nikramakrishnan/freetype-docs/commit/53eb8947bcbb8f3e0c8f4f522ae039323331ee27)
and [committed](http://git.savannah.gnu.org/cgit/freetype/freetype2.git/commit/?id=e13599a0369cf68279b991dbab3e845d7a300399)
the changes to the repository.

### Outcome
It was decided to change *everything* to lowercase, for consistency, and this
took around an hour to code, apply and commit.

## Conclusion (tl;dr)

The two weeks were spent on:

-  Writing code to generate the MkDocs Configuration file automatically.
-  Fixing bugs on docwriter, Python 3 compatibility, and overall readability
   refactor (more of this coming soon!).
-  Contacting MkDocs, fixing the `index.html` problem.
- Converting all markup tags to lowercase.

## What's Next

The next part is all about polishing docwriter, experimenting with, selecting
and implementing a conversion tool/theme for the FreeType website, so that the
website can be written in Markdown.