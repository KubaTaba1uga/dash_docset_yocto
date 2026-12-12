## How generate documentation from yocto

```
git clone https://git.yoctoproject.org/yocto-docs
cd yocto-docs
virtualenv .venv
source .venv/bin/activate
pip3 install sphinx sphinx_rtd_theme sphinx_copybutton sphinxcontrib-svg2pdfconverter pyyaml 
cd documentation
make html
```

## How convert sphinx to dash docset

```
pip install doc2dash
doc2dash -j -n "Yocto Project" _build/html
```
