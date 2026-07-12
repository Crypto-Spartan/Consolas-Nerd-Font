# Consolas Nerd Font

Consolas font patched using [FontForge](https://fontforge.org/) with [Nerd Fonts](https://www.nerdfonts.com/) [font-patcher](https://github.com/ryanoasis/nerd-fonts#font-patcher) script resulting in "Consolas Nerd Font".

Commands used to create the files:
```
fontforge -lang=py -script font-patcher --complete --mono --output-dir ./fonts/consolas_patched consola.ttf
fontforge -lang=py -script font-patcher --complete --mono --output-dir ./fonts/consolas_patched consolab.ttf
fontforge -lang=py -script font-patcher --complete --mono --output-dir ./fonts/consolas_patched consolai.ttf
fontforge -lang=py -script font-patcher --complete --mono --output-dir ./fonts/consolas_patched consolaz.ttf
```

I don't understand licensing so I have no idea if Microsoft permits this.

This repo was derived from https://github.com/banDeveloper/Consolas-Nerd-Font
