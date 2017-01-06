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
## Byt textsträng i projekt
>
You can search for the thing to be replaced with `SPC /`. This will show you all of the results. Then you can hit `C-c C-e` to pull the hits into a special buffer
In that special buffer, you can change the text in any way you want, e.g. with vim's `:s` command, or you can use spacemacs iedit mode
You can even delete lines
When you're happy, you hit `C-c C-c` and all the changes are committed back to the files they came from
