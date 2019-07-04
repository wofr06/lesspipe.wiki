Adding these lines 
```vim
if executable('lesspipe.sh')
  autocmd VimEnter * autocmd BufReadPost * 
        \ if empty(&l:buftype) && filereadable(bufname('%')) &&  empty(&l:filetype) && !&l:binary |
        \ exe '%!LESSQUIET=1 lesspipe.sh ' . shellescape(expand('%')) |
        \ setlocal filetype=text nomodifiable readonly |
        \ endif
endif
```
to your `vimrc` lets you view all unrecognized files in Vim through lesspipe, if not explicitely intended otherwise, for example, by passing the parameter `-b` (for binary) on the command line.