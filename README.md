# iosevka-custom

[Iosevka](https://github.com/be5invis/Iosevka) with the icons of
[Symbols Nerd Font Mono](https://github.com/ryanoasis/nerd-fonts) built in,
regrouped into families that GUIs asking only for weight and slant can select.

## Why

**Iosevka need not be narrow.** By default its character cell is half an em:
500 units per 1000. Its Extended width is 600, about the same as Menlo (602) and
SF Mono (618). If you found Iosevka too narrow, try Extended. But stock Iosevka
puts Extended in the style name, which the GUIs below can't ask for, so here it
gets a family name of its own.

**Some programs can't select style names.** Stock Iosevka names faces like
"Iosevka Light Extended Italic". GUIs that ask only for a family, a weight and
bold or italic can't get at them: nvim-qt and gvim, among others. The
families here have only weight and slant in their styles:

- Soft and Firm make Light the Regular, and Medium or SemiBold the Bold, so the
  GUI's bold gets a matching pair.
- IosevkaExtended and IosevkaTermExtended hold every weight of the Extended
  width under their own family name.

**Some programs have no fallback font.** gvim, nvim-qt and Windows Terminal
before 1.21 use one font and look nowhere else for a glyph it lacks. They can't
pair Iosevka with Symbols Nerd Font, so the icons are built in. They are scaled
to 1.6 cells, spilling into the next one; the advance stays one cell. Iosevka
Nerd and IosevkaTerm Nerd are stock Iosevka, every weight of the normal width,
with just the icons added, under a name that doesn't shadow a stock install.

**HarfBuzz drops long feature lists.** It gives each OpenType feature with a
value above 1, such as `cv42=15`, bits of a 32-bit glyph mask in tag order,
and silently drops the features that no longer fit. A dozen `cv##=N` settings
then work only in part in the programs that shape with it, Ghostty on Linux
and its Windows port noctty among them; CoreText and DirectWrite have no such
limit. IosevkaTerm Envy has one choice of variants frozen in by
`font-custom --freeze`, so it needs no features at all. It has no icons, as
Ghostty draws them itself.

## Families

| Family | Regular / Bold |
|---|---|
| Iosevka Soft, IosevkaExtended Soft, IosevkaTerm Soft, IosevkaTermExtended Soft | Light / Medium |
| Iosevka Firm, IosevkaExtended Firm, IosevkaTerm Firm, IosevkaTermExtended Firm | Light / SemiBold |
| IosevkaExtended, IosevkaTermExtended | every weight of the Extended width |
| Iosevka Nerd, IosevkaTerm Nerd | every weight of the normal width |
| IosevkaTerm Envy | every weight of the normal width, variants frozen in (`ENVY` in font-build) |

Soft and Firm are for programs that can't choose the weight of bold; the others
are for programs that can pick weights by style. The Term families keep arrows
and other symbols to one cell, which suits terminals and editors. Give the app the family name as written above, for
example `IosevkaTermExtended Soft`. In gvim on Windows that is
`set guifont=IosevkaTermExtended_Soft:h12`.

Each family but Envy also comes as a Mono twin: the same name with ` Mono` added, for
example `IosevkaTermExtended Soft Mono`. In the Mono families every character
advances by one cell; wider glyphs, such as the arrows of the non-Term
families, spill into the next cell like the icons. They are for Qt programs on
Linux, nvim-qt among them, which take none of the other families as fixed pitch.
They have no Oblique faces, whose names would pass the 31 characters Windows
GDI allows; Italic has the same slant.

## nvim-qt on Linux

Qt on Linux takes a font as fixed pitch only if fontconfig rates it mono, with
every advance alike. Iosevka has some glyphs two cells wide, so fontconfig rates
stock Iosevka and the non-Mono families here dual width, and
`:GuiFont IosevkaTermExtended Soft:h12` fails with "is not a fixed pitch font".
Use a Mono family, `:GuiFont IosevkaTermExtended Soft Mono:h12`, or skip the
check with a bang: `:GuiFont! IosevkaTermExtended Soft:h12`.

## Install

Download the zips of the families from the
[latest release](https://github.com/khorser/iosevka-custom/releases/latest),
whose notes list every zip with its family, width and weights. A zip is named
after its family without spaces. For example, with `gh`:

```sh
gh release download -R khorser/iosevka-custom -p 'IosevkaTermSoft.zip'
unzip IosevkaTermSoft.zip '*.ttf' -d ~/Library/Fonts   # Linux: ~/.local/share/fonts, then fc-cache -f
```

On Windows, select the unzipped .ttf files in Explorer and choose Install.

A weekly workflow rebuilds the families when Iosevka or Nerd Fonts publish a
release. The tag names the inputs: `v<Iosevka>-nf<Nerd Fonts>-<commit>`.

## Build

[pixi](https://pixi.sh) fetches fonttools and uharfbuzz on first use.

```sh
./font-build SRC SymbolsNerdFontMono-Regular.ttf OUTDIR
```

SRC holds the unzipped `PkgTTF-Iosevka-*.zip` and `PkgTTF-IosevkaTerm-*.zip` of
an Iosevka release. `SymbolsNerdFontMono-Regular.ttf` comes from
`NerdFontsSymbolsOnly.zip`. Each family goes to `OUTDIR/<family>/`.
`font-custom` makes families like these out of any static monospaced fonts:
see `./font-custom --help`.

## License

The fonts are under the SIL Open Font License 1.1, as Iosevka is. The icons keep the licenses of their sets, listed in the
[Nerd Fonts license](https://github.com/ryanoasis/nerd-fonts/blob/master/LICENSE).
Each zip holds both licenses.
