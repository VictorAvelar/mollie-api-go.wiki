To provide a markdown representation of the godoc website, we use [godocdown](https://github.com/robertkrimen/godocdown) but you don't need to do it on your own, if you don't want to install and run this program, just leave a comment in the docs and I can do it for you.

This is the command I run inside the repo:
```bash
godocdown ./mollie/ > docs/README.md
```