# basicmachines.github.io
Website

The pages are written in [jemdoc](http://jemdoc.jaboc.net/) markup (`*.jemdoc`)
and compiled to HTML. GitHub Pages serves the committed HTML directly from
`master`; there is no build step on GitHub, so commit both the `.jemdoc`
sources and the generated `.html` files.

## Installing jemdoc

Use [jemdoc+MathJax](https://github.com/wsshin/jemdoc_mathjax) by Wonseok Shin.
It runs on Python 3 and reproduces the current HTML exactly. The original
jemdoc (0.7.3, also the version on PyPI) only runs on Python 2.

These instructions previously linked to a blog post by Yang Feng on using
jemdoc with Python 3 on macOS
(`yangfeng.hosting.nyu.edu/post/using-jemdoc-with-python-3-and-new-mac-os/`).
That site is no longer accessible (its SSL certificate is invalid), so the
steps are recorded here instead.

1. Clone the repository (it is a single script, `jemdoc`, with no dependencies
   beyond the Python standard library):

   ```zsh
   git clone https://github.com/wsshin/jemdoc_mathjax.git ~/tools/jemdoc_mathjax
   ```

2. Add an alias to `~/.zshrc` and open a new terminal:

   ```zsh
   alias jemdoc='python3 ~/tools/jemdoc_mathjax/jemdoc'
   ```

### Workaround for Python 3.12+ warnings

On Python 3.12 and later, the script prints `SyntaxWarning: "\w" is an invalid
escape sequence` (and similar) for 13 lines. The output is still correct, but
future Python versions will make these errors. An upstream fix
([PR #5](https://github.com/wsshin/jemdoc_mathjax/pull/5)) has been open since
June 2024 without being merged, so patch your clone locally: on each flagged
line, double the backslash in the string, e.g. `'\w*Error'` → `'\\w*Error'`
and `'\documentclass{article}\n'` → `'\\documentclass{article}\n'`. This keeps
the string values identical. Don't use raw strings (`r'...'`) instead: some of
these strings also contain real `\n` newlines.

To hide the warnings without patching, use this alias instead:

```zsh
alias jemdoc='python3 -W ignore::SyntaxWarning ~/tools/jemdoc_mathjax/jemdoc'
```

## Building the site

Run the following to update a page or all pages:

```zsh
jemdoc index.jemdoc
jemdoc *.jemdoc
```

Each `.html` file is written next to its source, using `MENU` for the
navigation menu and `jemdoc.css` for styling. Check the pages in a browser,
then commit the `.jemdoc` and `.html` files and push.
