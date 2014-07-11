## Callbacks for GVim

```vim
function! Goyo_before()
  if has('gui_running')
    set fullscreen
    set background=light
    set linespace=7
  elseif exists('$TMUX')
    silent !tmux set status off
  endif
endfunction

function! Goyo_after()
  if has('gui_running')
    set nofullscreen
    set background=dark
    set linespace=0
  elseif exists('$TMUX')
    silent !tmux set status on
  endif
endfunction

let g:goyo_callbacks = [function('Goyo_before'), function('Goyo_after')]
```

## Disabling plugins

### MiniBufExpl with `g:miniBufExplBuffersNeeded` set

```vim
function! GoyoBefore()
  MBEClose
  wincmd w
endfunction

let g:goyo_callbacks = [function('GoyoBefore')]
```

### ZoomWin

- by [EPNGH](https://github.com/EPNGH)

```vim
function! GoyoBefore()
  delcommand ZoomWin
  delcommand <Plug>ZoomWin
endfunction

function! GoyoAfter()
  command! ZoomWin call ZoomWin()
  command! <Plug>ZoomWin call ZoomWin()
endfunction

let g:goyo_callbacks = [function('GoyoBefore'), function('GoyoAfter')]
```

## Ensure `:q` to quit even when Goyo is active

Suggested by [mm2703](https://github.com/mm2703) and [axelGschaider](https://github.com/axelGschaider) in [#16](https://github.com/junegunn/goyo.vim/issues/16)

```vim
function! GoyoBefore()
  let b:quitting = 0
  let b:quitting_bang = 0
  autocmd QuitPre <buffer> let b:quitting = 1
  cabbrev <buffer> q! let b:quitting_bang = 1 <bar> q!
endfunction

function! GoyoAfter()
  " Quit Vim if this is the only remaining buffer
  if b:quitting && len(filter(range(1, bufnr('$')), 'buflisted(v:val)')) == 1
    if b:quitting_bang
      qa!
    else
      qa
    endif
  endif
endfunction

let g:goyo_callbacks = [function('GoyoBefore'), function('GoyoAfter')]
```
