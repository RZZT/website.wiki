The Articles of Association are one of the few parts of the website that aren't generated using Jekyll.

The HTML version of the Articles is produced from the _authoritative_ LaTeX source. When compiled into a PDF, that is the _authoritative_ version of the Articles. Any inconsistency between the PDF and the HTML versions is resolved in favour of the PDF.

The HTML version is produced using the Python script `convert_tex_to_html.py`. This requires Python 3 and [Pandoc](https://pandoc.org), as well as the file `template.html`.

The HTML version can be produced with the following command:

```
python3 convert_tex_to_html.py -f RZZT-Articles-of-Association.tex
```

Change the name of the resulting file `output.html` to `index.html` and upload it along with `style.css` and `scripticles.js` to `website/articles-of-assocation`.

Voilá!

**Note:** It's a good idea to manually strip the footnotes from the HTML file.