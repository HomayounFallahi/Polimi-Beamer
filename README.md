# Polimi-Beamer

![Preview of the template](docs/preview1.png)

A Beamer theme and ready-to-use template for presentations in the style of the
Politecnico di Milano 1863 PowerPoint template (navy header, footer bar,
cover page, table of contents, two-column layouts, figures with captions,
tables, formulas, TikZ diagrams and overlays).

## Files

- `main.tex`: the presentation. Edit the text block at the top, then the slides.
- `beamerthemePolimi.sty`: the theme (colours, lists, captions, title layout).
- `img/`: logos, header and footer graphics, and placeholder images.
- `Polimi-Beamer-example.pdf`: the compiled example.
- `docs/preview.png`: preview image of the example slides.

## Compile

```
xelatex main.tex
xelatex main.tex
```

Run it twice so the table of contents and the slide total are correct.
The default font is Times Roman (TeX Gyre Termes); `main.tex` has commented
options for Carlito, Calibri, Arial and Beamer's default font.

## License

MIT, see [LICENSE](LICENSE).
