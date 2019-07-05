If you have lesspipe installed (as it is by default on Ubuntu, albeit a version under different authorship), adding these lines 
```vim
if exists('g:did_load_filetypes')
  if executable('lesspipe.sh')
    let s:lesspipe_cmd = 'LESSQUIET=1 lesspipe.sh'
  elseif executable('lesspipe')
    let s:lesspipe_cmd = 'lesspipe'
  endif
  if exists('s:lesspipe_cmd')
	  augroup lesspipe
	    autocmd!
      autocmd BufReadPost * 
            \ if empty(&l:buftype) && filereadable(bufname('%')) && !did_filetype() && !&l:binary |
            \ exe '%!' . s:lesspipe_cmd . ' ' . shellescape(expand('%')) |
            \ setlocal filetype=text nomodifiable readonly |
            \ endif
      " autocmd Filetype pdf
      "       \ exe '%!' . s:lesspipe_cmd . ' ' . shellescape(expand('%')) |
      "       \ setlocal filetype=text nomodifiable readonly |
	  augroup END
  endif
endif
```
to your `vimrc` lets you view all unrecognized files in Vim through lesspipe, if not explicitely intended otherwise, for example, by passing the parameter `-b` (for binary) on the command line.

Since Vim sets a filetype for `pdf` files, to view them, too, add
```vim
    autocmd Filetype pdf
          \ exe '%!' . s:lesspipe_cmd . ' ' . shellescape(expand('%')) |
          \ setlocal filetype=text nomodifiable readonly |
```
before `augroup END` above. 