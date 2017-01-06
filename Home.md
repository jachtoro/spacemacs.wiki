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
