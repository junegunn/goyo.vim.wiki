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