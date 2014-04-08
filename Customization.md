## Callbacks for GVim

```vim
function! g:goyo_before()
  if has('gui_running')
    set fullscreen
    set background=light
    set linespace=7
  elseif exists('$TMUX')
    silent !tmux set status off
  endif
endfunction

function! g:goyo_after()
  if has('gui_running')
    set nofullscreen
    set background=dark
    set linespace=0
  elseif exists('$TMUX')
    silent !tmux set status on
  endif
endfunction

let g:goyo_callbacks = [function('g:goyo_before'), function('g:goyo_after')]
```

## Disabling plugins

### MiniBufExpl with `g:miniBufExplBuffersNeeded` set

```vim
function! s:goyo_before()
  MBEClose
  wincmd w
endfunction

let g:goyo_callbacks = [function('s:goyo_before')]
```

### lightline.vim

```vim
function! g:goyo_before()
  call lightline#disable()
  set statusline=
endfunction

function! g:goyo_after()
  call lightline#enable()
endfunction

let g:goyo_callbacks = [function('g:goyo_before'), function('g:goyo_after')]
```

### ZoomWin

- by [EPNGH](https://github.com/EPNGH)

```vim
function! g:goyo_before()
  delcommand ZoomWin
  delcommand <Plug>ZoomWin
endfunction

function! g:goyo_after()
  command! ZoomWin call ZoomWin()
  command! <Plug>ZoomWin call ZoomWin()
endfunction

let g:goyo_callbacks = [function('g:goyo_before'), function('g:goyo_after')]
```

## Ensure `:q` to quit even when Goyo is active

Suggested by [mm2703](https://github.com/mm2703) and [axelGschaider](https://github.com/axelGschaider) in [#16](https://github.com/junegunn/goyo.vim/issues/16)

```vim
" Quitting whether Goyo is active or not
ca wq :w<cr>:call Quit()<cr>
ca q :call Quit()<cr>
function! Quit()
  if exists('#goyo')
    Goyo
  endif
  quit
endfunction
```

Or you can use `:qa` or `:wqa` instead of `:q` and `:wq`.