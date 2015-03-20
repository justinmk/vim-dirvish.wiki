Improve your productivity with these mappings:

```VimL
augroup my_dirvish_events
    au!
    au User DirvishEnter let b:dirvish.showhidden = 1
    au User DirvishEnter nmap <buffer> l <Plug>(dirvish_visitTarget)
    au User DirvishEnter nmap <buffer> h <Plug>(dirvish_focusOnParent)
    au User DirvishEnter nmap <buffer> <expr> N feedkeys(':e ' . bufname("%"))
augroup END
```