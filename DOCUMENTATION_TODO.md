# API Documentation Ergonomics

Instead of having comments in the symbol table file, let's have symbols in a Markdown file.  We could have lines beginning with `^[ \t]*@` be directives (in jsdoc spirit), the only lines considered by the VOF table file reader.

We could have two distinct tools in addition to the modifications to the VOF symbol table file reader/writer:

1. A pre-processor from this to Markdown, taking visibility into account (public, advanced, private).
2. A post-processor from Markdown to our 3-pane static HTML style of choice.

The VOF library would only consider '@' lines where the first keyword is recognized and would ignore (but preserve) all other lines as-is.

This very file would be a valid symbol table file, in fact, with some display-only information missing to show that it's opt-in.

@package com.example

@namespace com.example.$msg
  @field 0 orders list:com.example.order

@namespace com.example.$currency type:enum
  @field 0 USD
  @field 1 CAD
  @field 2 EUR private

@namespace com.example.$locale type:enum
  @field 0 en_US aka:en,en_CA
  @field 1 fr_CA aka:fr

@namespace com.example.order rest:orders
  @field 0 id key
  @field 1 modified_at req
  @field 2 customer
  @field 3 currency
  @field 4 lines list:com.example.order.line
  @field 5 total

@namespace com.example.order.line

Namespace-level notes can be arbitrary multi-line Markdown.  It should be done before we begin listing fields though.

  @field 0 i key
  @field 1 product
  @field 2 qty
  @field 3 unit_price

@namespace com.example.product.category rest:products/categories
  @notes Categories can be nested, so their `parent` field refers to the same structure.

  @field 0 uid type:uint key -- [UID](#uid)
  @field 1 mtime type:timestamp obsolete
  @field 5 modified_at type:datetime req -- Last modification

  @field 2 parent type:com.example.product.category
  @field 3 name type:text

New concepts introduced above:

- Tolerating initial whitespace to let humans manually indent
- Directives qualify the last declared "@namespace" or "@field"
- "@package" specifies the prefix of namespaces to strip in documentation, only once per file and optional
- New "@namespace" qualifier `rest:…` declares its endpoint URL path.
- New "@namespace" qualifier `type:…` same as "@field"'s (see below), necessary for documenting `enum` and `variant` types.  (Default: `record`, our main type.)
- "@field" now hard-codes numeric IDs to allow reordering (VOF library uses lowest _available_ ID when adding fields)
- New "@field" qualifier `obsolete` keeps IDs reserved, is omitted from all documentation
- New "@field" qualifiers `type:…`, `strmap:…` and `uintmap:…` for documenting expected types coherently vs the existing `list:…`
- New "@namespace" and "@field" qualifiers `private` and `advanced` to specify visibility
- The "@field" numeric ID is mandatory (it didn't even exist before, that's a big change).
- "@notes" can add Markdown comments to namespaces and fields.
- Fields and namespaces grab everything after optional "--" as a "@notes".
- Ignored lines may contain arbitrary UTF-8, only namespace and field lines are restricted to 7-bit ASCII.

## Markdown Pre-Processor

Namespaces for display purposes are stripped of "@package" and have each first letter uppercased, i.e. "com.example.order.line" to "Order.Line".  This matches our example Markdown experiment.

### Types

The value of `type:…` qualifiers get the same treatment as namespaces for display: "timestamp" becomes "Timestamp", "com.example.order.line" becomes "Order.Line".

Qualifier `list:…` is also type information, no longer limited to `$msg` or namespace references, printed as `… list` after clean-up.  (i.e. "Order.Line list")  Similarly, qualifiers `strmap:…` and `uintmap:…` print as `… strmap` and `… uintmap`.

### Target Audience

The processor would include everything in "private" audience mode, only public and advanced in "advanced" mode, and only public in "public" mode.

Like what I did with a Makefile in the past, in addition to the flags for namespaces and fields, there can be indicators in the Markdown itself:

* **Private** — Indicated by `&Dagger;` (&Dagger;) on the specific line, or any lines between `<!-- private -->` and `<!-- /private -->` lines.
* **Advanced** — Indicated with `&dagger;` (&dagger;) on the specific line, or any lines between `<!-- advanced -->` and `<!-- /advanced -->` lines.
* **Public** — Unmarked lines outside of special blocks are public.

## Markdown Post-Processor

This would transform Markdown to HTML relying on a DIY CSS and in the typical 3-column layout.  The left column is derived from the structure of the document itself.  The two main columns, I'm not sure how they would be coordinated but I'd extract code blocks to the right of what follows them.  (Almost like a CSS `float: right`, but possibly achieved with flex or something for more control and to make sure they stack rather than possibly go 3-wide or something weird like that.)

Code blocks with a language indicator show it as a "tab" on top.  A series of code blocks would be combined into a single area in the third column, with as many tabs as there are blocks, each with their language indicator as the tab content.  It might often be just "json" but sometimes we could have code examples in various languages this way.  Hopefully we can switch tabs without complicated JS, as I want to keep the page as static as possible.

## ROADMAP

### To Determine

- If the current implementations require it to reduce the work of this refactor, we may make gaps in field IDs illegal.  (One would thus have to explicitly reserve fields as "obsolete" to fill those gaps.)  If we _can_ tolerate gaps though, then allocating new field IDs should be `max+1` instead of the currently proposed "first available".

### Up Next

- [ ] Finalize design choices
- [ ] Refactor SPECIFICATION.md to include symbol table qualifier changes
- [ ] Refactor OCaml and Perl VOF modules to support the updated symbol table file format
- [ ] Implement Markdown pre-processor
- [ ] Implement Markdown post-processor
