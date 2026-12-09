Opinionated IkiWiki
===================

This is a clone of the [IkiWiki](https://ikiwiki.info) git repository. The
"opinionated" branch is used as a basis for the [Opinionated
IkiWiki](https://github.com/jmtd/opinionated-ikiwiki) containerized version of
IkiWiki.

At the time of writing, the opinionated branch is IkiWiki current
master (`f18a0aeed1d3f40e0042e32d05b268c8af0f77f6`)
+ the following patches
([`git log --oneline f18a0aeed1d3f40e0042e32d05b268c8af0f77f6..opinionated`](https://github.com/jmtd/ikiwiki/compare/f18a0aeed1d3f40e0042e32d05b268c8af0f77f6...jmtd:opinionated?expand=1)):

```
688e4b9f4 (HEAD -> opinionated) Adjust basewiki front-page to demo opinionated features
27101bc93 table.pm: permit data in the "header" parameter
eed0ecea8 table.pm: treat table header as an array
7e572bd64 table.pm: procedure-ize building data structure
1906390a9 add a fullwidth_table CSS style to style.css
5ad8fcb6b new permalink plugin: defines TMPL_VAR PERMALINK
```

 *— [Jonathan Dowland](https://jmtd.net), 2025-12-09*
