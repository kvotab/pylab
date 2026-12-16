# PyLAB

A desktop for MATLAB-language programs in the browser: a Command Window, an
Editor with breakpoints, the Workspace, the Current Folder, the Command History
and figure windows. What is typed or run is compiled to Python and run on NumPy
and SciPy in Pyodide, in the page, so nothing is installed and nothing leaves
the computer.

**On the web:** <https://kvotab.se/pylab.html>

This repository holds PyLAB on its own: the page `pylab.html` and its folder
`pylab/`, with the files of the site that they use, at the same paths as in
[kvotab/kvotab.github.io](https://github.com/kvotab/kvotab.github.io), the
site's own repository. It is made from there by a script, so changes and issues
go there; each commit here names the commit it was made from.

## Running it

```sh
python3 resources/tests/serve.py 8000
```

and open <http://127.0.0.1:8000/pylab.html>. [pylab/README.md](pylab/README.md)
says more: what is in the folder, and how to run the tests.

## Licence

Kvot AB's code is under the MIT licence ([LICENSE](LICENSE)); the libraries,
fonts and data it uses keep their own, listed in
[THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md).
