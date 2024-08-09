# [Catppucin](https://github.com/catppuccin/emacs)

Users of this theme can set their colors using the =catppuccin-get-color= function, as noted on the example below:

#+begin_src emacs-lisp
    (prism-set-colors
      :lightens '(0 5 10)
      :desaturations '(-2.5 0 2.5)
      :colors (-map #'catppuccin-get-color '(
                                             red
                                             peach
                                             yellow
                                             green
                                             sapphire
                                             lavender
                                             mauve)))
#+end_src

This snippet of code changes Prism colors to something akin to the colors used by the theme for Org's headings.