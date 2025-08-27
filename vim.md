If you have `lesspipe` (or `run-mailcap` with a suitable [~/.mailcap](https://gist.github.com/Konfekt/9797372146e65a70a44c1e24a35ae0a2) file) installed, as by default on Debian (and derivatives such as Ubuntu), add a file `plugin/lesspipe.vim` into your vimfiles folder `~/.vim` or `$XDG_CONFIG_HOME/vim` reading

```vim
if &compatible || exists('g:loaded_lesspipe') | finish | endif

if exists('g:lesspipe_cmd')
  let s:lesspipe_cmd = g:lesspipe_cmd
elseif executable('run-mailcap')
  let s:lesspipe_cmd = 'run-mailcap --action=cat'
elseif executable('lesspipe.sh')
  let s:lesspipe_cmd = 'LESSQUIET=1 lesspipe.sh'
elseif executable('lesspipe')
  let s:lesspipe_cmd = 'lesspipe'
endif

" Require a usable lesspipe command.
if !exists('s:lesspipe_cmd') || !executable('file') | let s:lesspipe_cmd = '' | endif

" Optional upper bound to avoid expensive conversions; override as needed.
if !exists('g:lesspipe_max_bytes')
  let g:lesspipe_max_bytes = 20 * 1024 * 1024  " 20 MiB
endif

function! s:Lesspipe() abort
  " Skip if already transformed or unsuitable buffer types.
  if exists('b:lesspipe_done') | return | endif
  if &l:buftype !=# '' || &l:binary | return | endif

  " Resolve absolute path; require a regular readable file.
  let abs = expand('%:p')
  if empty(abs) | return | endif
  if abs =~# '^\w\+://' | return | endif
  if !filereadable(abs) | return | endif
  let ftype = getftype(abs)
  if ftype !=# 'file' && ftype !=# 'link' | return | endif

  " Respect existing filetype detection.
  if &l:filetype !=# '' || did_filetype() | return | endif

  " Size guard to avoid heavy processing.
  let sz = getfsize(abs)
  if sz >= 0 && sz ># g:lesspipe_max_bytes | return | endif

  " Skip if 'file' says it's text/*.
  if !empty(s:lesspipe_cmd)
    " Use argv form to avoid shell and quoting issues.
    let mime = trim(system(['file', '-b', '--mime-type', abs]))
    if v:shell_error == 0 && mime =~# '^text/'
      return
    endif
  else
    " Fallback heuristic: if buffer already looks like text, skip.
    " Read a small prefix from disk to avoid relying on buffer encoding.
    " Note: readfile() returns text; still good enough to detect many binaries.
    let head = readfile(abs, '', 256)
    if !empty(head) && join(head, "\n") =~# '[^\t\r\n\ -~]'
      " Non-ASCII present: likely binary => let lesspipe handle it.
    else
      return
    endif
  endif

  " Apply lesspipe, then lock the buffer down for viewing.
  try
    " Use shellescape for path, keepjumps/keepmarks to avoid disturbing user state.
    execute 'silent keepjumps keepmarks %!' . s:lesspipe_cmd . ' ' . shellescape(abs)
    setlocal filetype=text buftype=nowrite bufhidden=hide noswapfile readonly nomodifiable
    let b:lesspipe_done = 1
  catch /.*/
    " Leave buffer unchanged on failure.
  endtry
endfunction

augroup lesspipe
  autocmd!
  autocmd BufReadPost * call s:Lesspipe()
augroup END
```
to your `vimrc` lets you view all unrecognized files in Vim through lesspipe, if not explicitely intended otherwise, for example, by passing the parameter `-b` (for binary) on the command line.

Since Vim sets a filetype for `pdf` files, to read their text by lesspipe, too, add
```vim
    autocmd Filetype pdf
          \ exe '%!' . s:lesspipe_cmd . ' ' . expand('%:S') |
          \ setlocal filetype=text nomodifiable readonly
```
before `augroup END` above.

To ensure that `Vim` displays the text contained in a Microsoft Office or EPUB document instead of listing the files it archives (by the `zipPlugin`, see `:help zip`),  edit your .vimrc choosing one of these 2 options:

- either exclude these file types from those handled by `zipPlugin`
- or disable the 'zipPlugin' altogether

Example of how to exclude some file types from those handled by `zipPlugin`

Check what is currently handled by the `zipPlugin`:

```vim
echo g:zipPlugin_ext
```

```vim
*.aar,*.apk,*.celzip,*.crtx,*.docm,*.docx,*.dotm,*.dotx,*.ear,*.epub,*.gcsx,*.glox,*.gqsx,*.ja,*.jar,*.kmz,*.odb,*.odc,*.od
f,*.odg,*.odi,*.odm,*.odp,*.ods,*.odt,*.otc,*.otf,*.otg,*.oth,*.oti,*.otp,*.ots,*.ott,*.oxt,*.potm,*.potx,*.ppam,*.ppsm,*.p
psx,*.pptm,*.pptx,*.sldx,*.thmx,*.vdw,*.war,*.wsz,*.xap,*.xlam,*.xlam,*.xlsb,*.xlsm,*.xlsx,*.xltm,*.xltx,*.xpi,*.zip
```

Remove the desired extensions, for example, jar?|epub|doc[xm]|xls[xmb]|pp[st][xm], so that they can be handled by lesspipe inside vim

```vim
" Remove extensions jar?|epub|doc[xm]|xls[xmb]|pp[st][xm] from g:zipPlugin_ext
" from Sep 13, 2016 and afterwards add back whenever converter unavailable
let g:zipPlugin_ext='*.apk,*.celzip,*.crtx,*.ear,*.gcsx,*.glox,*.gqsx,*.kmz,*.oxt,*.potm,*.potx,*.ppam,*.sldx,*.thmx,*.vdw,*.war,*.wsz,*.xap,*.xlam,*.xlam,*.xltm,*.xltx,*.xpi,*.zip'
```

Example of disabling it altogether

```vim
  let g:loaded_gzip = v:true
```

See also the [vim-office](https://github.com/konfekt/vim-office) plug-in to display meaningful text of a binary files read by Vim but without `lesspipe`.
