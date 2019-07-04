If you have lesspipe installed (as it is by default on Ubuntu, for example), adding these lines 
```vim
if exists('g:did_load_filetypes') && executable('lesspipe.sh')
  augroup lesspipe
    autocmd!
    autocmd BufReadPost * 
          \ if empty(&l:buftype) && filereadable(bufname('%')) && !did_filetype() && !&l:binary |
          \ exe '%!LESSQUIET=1 lesspipe.sh ' . shellescape(expand('%')) |
          \ setlocal filetype=text nomodifiable readonly |
          \ endif
    augroup END
endif
```
to your `vimrc` lets you view all unrecognized files in Vim through lesspipe, if not explicitely intended otherwise, for example, by passing the parameter `-b` (for binary) on the command line.

Since Vim sets a filetype for `pdf` files, to view them, too, add
```vim
    autocmd Filetype pdf
          \ exe '%!LESSQUIET=1 lesspipe.sh ' . shellescape(expand('%')) |
          \ setlocal filetype=text nomodifiable readonly |
```
before `augroup END` above. 