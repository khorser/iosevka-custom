# iosevka-custom

[Iosevka](https://github.com/be5invis/Iosevka) with the icons of
[Symbols Nerd Font Mono](https://github.com/ryanoasis/nerd-fonts) built in,
regrouped into families that GUIs which ask only for weight and slant can use:
nvim-qt, gvim and Neovide, among others.

| Family | Regular / Bold |
|---|---|
| Iosevka Soft, IosevkaExtended Soft, IosevkaTerm Soft, IosevkaTermExtended Soft | Light / Medium |
| Iosevka Firm, IosevkaExtended Firm, IosevkaTerm Firm, IosevkaTermExtended Firm | Light / SemiBold |
| IosevkaExtended, IosevkaTermExtended | every weight of the Extended width |

The icons are scaled to 1.6 cells, spilling into the next one; the advance stays
one cell.

## Install

Download the zips of the families from the
[latest release](https://github.com/khorser/iosevka-custom/releases/latest),
for example with `gh`:

```sh
gh release download -R khorser/iosevka-custom -p 'IosevkaTermSoft.zip'
unzip IosevkaTermSoft.zip -x LICENSE.md -d ~/Library/Fonts   # Linux: ~/.local/share/fonts, then fc-cache -f
```

On Windows, select the unzipped .ttf files in Explorer and choose Install.

A weekly workflow rebuilds the families when Iosevka or Nerd Fonts publish a
release. The tag names the inputs: `v<Iosevka>-nf<Nerd Fonts>-<commit>`.

## Build

[pixi](https://pixi.sh) fetches fonttools on first use.

```sh
./font-build SRC SymbolsNerdFontMono-Regular.ttf OUTDIR
```

SRC holds the unzipped `PkgTTF-Iosevka-*.zip` and `PkgTTF-IosevkaTerm-*.zip` of
an Iosevka release. `SymbolsNerdFontMono-Regular.ttf` comes from
`NerdFontsSymbolsOnly.zip`. Each family goes to `OUTDIR/<family>/`.
`font-custom` makes families like these out of any static monospaced fonts:
see `./font-custom --help`.

## License

The fonts are under the SIL Open Font License 1.1, as Iosevka is; each zip
holds the license. The icons keep the licenses of their sets, listed in the
[Nerd Fonts license](https://github.com/ryanoasis/nerd-fonts/blob/master/LICENSE).
