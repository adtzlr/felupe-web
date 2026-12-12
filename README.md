<p align="center">
  <img src="https://raw.githubusercontent.com/adtzlr/felupe/main/docs/_static/logo_without_text.svg" height="120px"/>
  <p align="center">Web app and notebooks for running <a href="https://github.com/adtzlr/felupe">FElupe</a> in the browser. </p>
</p>

[![FElupe](https://img.shields.io/badge/%F0%9F%94%8D-FElupe-white)](https://adtzlr.github.io/felupe-web/) [![Binder](https://mybinder.org/badge_logo.svg)](https://mybinder.org/v2/gh/adtzlr/felupe-web/main?labpath=notebooks/binder/01_Getting-Started.ipynb) [![lite-badge](https://jupyterlite.rtfd.io/en/latest/_static/badge.svg)](https://adtzlr.github.io/felupe-web/jupyterlite/lab?path=01_Getting-Started.ipynb) <a target="_blank" href="https://colab.research.google.com/github/adtzlr/felupe-web/blob/main/notebooks/colab/01_Getting-Started.ipynb"><img src="https://colab.research.google.com/assets/colab-badge.svg" alt="Open In Colab"/></a>

## Pyodide
A simple static web-app which runs directly in the browser. It contains a code editor, an interactive model view, an output panel and a file browser (co-authored by Claude Code Opus 5.5).

Plots are shown in the model view by `plot().show()`, like in a notebook, e.g. `solid.plot("Displacement").show()`. The model view is the WebGL viewer of the plotting backend `"webgl"` of FElupe, which is loaded from the installed FElupe (FElupe 12 or newer, without further downloads). Figures of matplotlib are shown in the output. The sparse direct solver [felupe-faer](https://github.com/adtzlr/felupe-faer) is installed as a WebAssembly wheel from PyPI, which FElupe (12.4 or newer) uses by default. A version of FElupe is selected by `?felupe=<version>` and a wheel by `?felupe=<url of the wheel>` or by a path relative to the page, e.g. a wheel next to `index.html` of a local server (`python -m http.server` in `site`): `http://localhost:8000/?felupe=felupe-12.0.0-py3-none-any.whl`. The page downloads the wheel, i.e. a wheel of the same origin needs no CORS headers. A wheel of another origin requires a server which sends the CORS header `Access-Control-Allow-Origin`.

## JupyterLite
Due to limitations using JupyterLite / Pyodide, the `parallel`-evaluation mode of a `Job` is not available. The computation is performed on the client side. Hence, the computation performance depends on the client. Python is running in 32bit mode. Visualizing the simulation model is not possible, i.e. `felupe.View` is not available in JupyterLite.

> **Note**  
> Select and delete all files in JupyterLite to delete all local files and to restore the files provided by the repository.

## MyBinder and Google Colab
The most complete package is available via MyBinder. The computations are performed in virtual machines with limited memory.  Unfortunately, the environment fails to build quite often.

## Google Colab
Computations are performed in virtual machines with limited memory. Colab offers Pro plans providing more memory and computation power. Visualizations of the simulation model are limited in Colab, i.e. `felupe.View` is only available with a static backend in Colab.
