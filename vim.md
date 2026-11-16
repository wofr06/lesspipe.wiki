If `lesspipe.sh`, `lesspipe` (the default on Debian and derivatives, such as Ubuntu, which, among others, falls short of displaying archives) or `run-mailcap` (with a suitable [~/.mailcap](https://gist.github.com/Konfekt/9797372146e65a70a44c1e24a35ae0a2) file) is installed, then Vim shows the text of binary files, such as PDF files, office documents or archives, by a file `plugin/lesspipe.vim` in your vimfiles folder `~/.vim` or `$XDG_CONFIG_HOME/vim` (or `~/.config/nvim` for Neovim) reading

```vim
if &compatible || exists('g:loaded_lesspipe') | finish | endif
let g:loaded_lesspipe = 1

if exists('g:lesspipe_cmd')
  let s:lesspipe_cmd = g:lesspipe_cmd
elseif executable('lesspipe.sh')
  let s:lesspipe_cmd = 'LESSQUIET=1 lesspipe.sh'
elseif executable('lesspipe')
  let s:lesspipe_cmd = 'lesspipe'
elseif executable('run-mailcap')
  let s:lesspipe_cmd = 'run-mailcap --action=cat'
endif

" Require a usable lesspipe command and file(1) to tell text from binary files.
if !exists('s:lesspipe_cmd') || !executable('file') | finish | endif

" Optional upper bound to avoid expensive conversions; override as needed.
if !exists('g:lesspipe_max_bytes')
  let g:lesspipe_max_bytes = 80 * 1024 * 1024  " 80 MiB
endif

function! s:IsTextMime(path) abort
  let mime = trim(system('file -b --mime-type ' . shellescape(a:path)))
  " If file(1) fails, leave the file alone.
  if v:shell_error != 0 | return 1 | endif
  if mime =~# '\v^%(text|message|inode)/' | return 1 | endif
  if mime =~# '\v%(json|xml|javascript|ecmascript|x-%(%(ba|c|k|z)?sh|shellscript)|yaml|toml)$' | return 1 | endif
  return 0
endfunction

function! s:Lesspipe() abort
  " A converted buffer is converted again when reloaded by :edit.
  let done = get(b:, 'lesspipe_done', 0)
  let force = done || get(b:, 'lesspipe_force', 0)
  " Respect existing filetype detection and skip special buffers.
  if !force && (!empty(&l:filetype) || did_filetype()) | return | endif
  if (!done && !empty(&l:buftype)) || &l:binary | return | endif

  " Resolve absolute path; require a regular readable file.
  let path = resolve(expand('%:p'))
  if getftype(path) !=# 'file' || !filereadable(path) | return | endif

  " Size guard to avoid heavy processing; getfsize() is -2 if too large to tell.
  let size = getfsize(path)
  if size == 0 | return | endif
  if size < 0 || size > g:lesspipe_max_bytes
    echomsg 'lesspipe: skipping large file ' . path
    return
  endif

  if !force && s:IsTextMime(path) | return | endif

  " Run the command on the file itself, neither piping the buffer into it nor
  " letting :! expand % or # in the file name. Ignore its exit status, as
  " lesspipe.sh exits 1 if $LESSOPEN starts with ||, and keep the file as read
  " if there is no output, as less does.
  let lines = systemlist(s:lesspipe_cmd . ' ' . shellescape(path) . ' 2>/dev/null')
  if empty(lines) | return | endif
  " Drop color escapes, as added for example if $LESS contains -R.
  call map(lines, {_, line -> substitute(line, '\e\[[0-9;?]*[[:alpha:]]', '', 'g')})

  " Replace the buffer without keeping the original in the undo history, then
  " lock the buffer down for viewing.
  let undolevels = &l:undolevels
  setlocal modifiable noreadonly undolevels=-1
  silent %delete _
  call setline(1, lines)
  let &l:undolevels = undolevels
  setlocal nomodifiable readonly
  setlocal buftype=nowrite bufhidden=hide noswapfile
  let b:lesspipe_done = 1
  setlocal filetype=text
endfunction

augroup lesspipe
  autocmd!
  " Vim sets a filetype for PDF files; uncomment to convert them nonetheless.
  " autocmd BufReadPost *.{PDF,pdf} let b:lesspipe_force = 1
  autocmd BufReadPost * call s:Lesspipe()
augroup END
```

It needs `file` to tell text from binary files and uses the first of `lesspipe.sh`, `lesspipe` and `run-mailcap` that is installed, unless set by, for example, `let g:lesspipe_cmd = 'run-mailcap --action=cat'`.
Files larger than `g:lesspipe_max_bytes` and files Vim detects a filetype for, such as PDF files, are left alone; uncomment the `*.{PDF,pdf}` line, or add more such lines, to convert them nonetheless.
The text is read-only and `:edit` converts the file again.

To ensure that Vim displays the text contained in a Microsoft Office, OpenDocument or EPUB document instead of listing the files it archives (by the `zipPlugin`, see `:help zip`), either

- add a file `after/plugin/lesspipe.vim` reading

  ```vim
  " Let lesspipe show the text of office documents and EPUB books instead of
  " zipPlugin listing the files they archive; other zip files stay with zipPlugin.
  silent! autocmd! zip BufReadCmd *.docm,*.docx,*.dotm,*.dotx,*.epub,*.odp,*.ods,*.odt,*.otp,*.ots,*.ott,*.potm,*.potx,*.ppsm,*.ppsx,*.pptm,*.pptx,*.xlsb,*.xlsm,*.xlsx,*.xltm,*.xltx
  ```

  so that other zip files are still listed by the `zipPlugin`, or
- disable the `zipPlugin` altogether by `let g:loaded_zipPlugin = 1` in your vimrc.

See also the [vim-office](https://github.com/konfekt/vim-office) plug-in to display the text of such binary files in Vim without `lesspipe`.
