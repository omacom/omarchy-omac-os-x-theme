# Omac OS X

Pinstripes, and buttons you may want to lick.

![The desktop](preview.png)

A skin for [Omarchy](https://omarchy.org) that turns the whole desktop into another computer. It's a homage, with artwork and jokes of its own. It comes with Omarchy, under _Appearance > Skin > Choose_.

## Changing it

`docs/skins.md` in [omacom/omarchy](https://github.com/omacom/omarchy) says what each file is for. Wallpapers go in `themes/<name>/backgrounds/`, intro videos in `backgrounds/intros/` and loops in `backgrounds/loops/`, each named after its still. Before a pull request, check it from an Omarchy checkout with `./test/skin <this folder>`.

Once merged, cut a release tagged with the date, `vYYYY.MM.DD`. [omacom/omarchy-pkgs](https://github.com/omacom/omarchy-pkgs) picks it up and updates the `omarchy-omac-os-x-skin` package.
