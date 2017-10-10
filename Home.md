# dotspacemacs
## Alternativ ESC
```elisp
   dotspacemacs-additional-packages
   '(
    key-chord
    )

(defun dotspacemacs/user-config ()
  (require 'key-chord)
  (key-chord-mode 1)
  (key-chord-define-global "fd" 'evil-escape)
)
```

# Texteditering
## Gör om 3 eller fler blankrader til 2
`SPC` `p` `%` `^` `C-q C-j` `C-q C-j` `C-q C-j` `+` `RET` `C-q C-j` `C-q C-j` `RET`
## Byt textsträng i projekt
> You can search for the thing to be replaced with `SPC /`. This will show you all of the results. Then you can hit `C-c C-e` to pull the hits into a special buffer
In that special buffer, you can change the text in any way you want, e.g. with vim's `:s` command, or you can use spacemacs iedit mode
You can even delete lines
When you're happy, you hit `C-c C-c` and all the changes are committed back to the files they came from


>> There are a number of neat tricks that combine with this btw:
1) SPC / is basically an ag command. So you can use the ag flag -G to restrict your search and replace to certain filetypes
(if you don't have ag installed it may use grep/ack/pt, I'm not sure which of these have -G, I always use ag because it's fast)
2) You can also pass the flag -C to SPC /. This will give you the lines 2 above and below your hits so you can see more of what 's going on, that you are not making mistakes
3) You can actually do C-SPC to select a subset of the hits. If you do that, then when you hit C-c C-e only the selected hits gets pulled into the special buffer. So this lets you manually select replacements basically, project wide.

# File/buffer/window manipulation
* `SPC <n>`
    * go to nth window
* `SPC u SPC <n>`
    * close nth window
* `SPC b <n>`
    * move buffer to nth window
* `SPC u SPC b <n>`
    * swap buffer with nth window

