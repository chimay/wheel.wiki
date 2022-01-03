<!-- vim: set filetype=markdown: -->

<!-- vim-markdown-toc GFM -->

+ [Numbers](#numbers)
+ [Output](#output)
	* [Ex command output into a variable](#ex-command-output-into-a-variable)
	* [Shell command output into a variable](#shell-command-output-into-a-variable)
	* [List content into a file](#list-content-into-a-file)
+ [Variable containing code](#variable-containing-code)
	* [Ex command](#ex-command)
	* [Expression](#expression)
+ [Normal mode](#normal-mode)
+ [Pointer : variable name](#pointer--variable-name)
+ [Functions](#functions)
	* [Function name](#function-name)
	* [Function arguments](#function-arguments)
	* [Function references](#function-references)
	* [Lambda](#lambda)
	* [Method](#method)
	* [Closure](#closure)
	* [Dict functions](#dict-functions)
+ [Buffers](#buffers)
+ [Tabs & windows](#tabs--windows)
	* [Introduction](#introduction)
	* [Tab number](#tab-number)
	* [Local window number](#local-window-number)
	* [Global id](#global-id)
	* [Find a window](#find-a-window)

<!-- vim-markdown-toc -->

# Numbers

Float to integer with `float2nr()` :

```
let float = 2.01
echo float2nr(float)
```

Integer to float with `round()` :

```
let int = 2
echo round(int)
```

# Output
## Ex command output into a variable

With `execute()` :

```
let var = execute('tabs')
echo var
let list = split(var, "\n")
echo list
```

With `:redir` :

```
redir => var
tabs
redir END
let list = split(var, "\n")
echo list
```

## Shell command output into a variable


With `system*()` :

```
let var = system('ls -l')
echo var
let list = systemlist('ls -l')
echo list
```

## List content into a file

With `writefile()` :

```
let list = ['first line', 'second line', 'third line']
let file = expand('~/Documents/list-file')
" replace content
call writefile(list, file)
" add content
call writefile(list, file, 'a')
```

With `:redir` :

```
let list = ['first line', 'second line', 'third line']
let content = join(list, "\n")
let file = expand('~/Documents/content-file')
execute 'redir! >' file
silent! echo content
redir END
execute 'redir! >>' file
silent! echo content
redir END
```

Note the distinction between the function `execute()`
and the command `:execute`

# Variable containing code
## Ex command

With `:execute` :

```
let code = 'let var = range(5)'
execute code
echo var
```

## Expression

With `eval()` :

```
let expression = "strftime('%H:%M')"
echo eval(expression)
```

Can be used to revert `string()` :

```
let list = range(10)
let str = string(list)
" returns 1 = string
echo type(str)
let new_list = eval(str)
" returns 3 = list
echo type(new_list)
```
# Normal mode

With `:normal` :

```
let delta = 2
execute 'normal! ' . delta . "\<c-o>"

```

# Pointer : variable name

Variable containing the name of another variable :

```
let var = 'hello'
let ptr = 'var'
echo {ptr}
```

# Functions
## Function name

Variable containing a function name :

```
let fun = 'strftime'
echo {fun}('%H:%M')
```

## Function arguments

Function `call(function, argument-list)` :

```
let list = range(5)
let element = 'new'
" add(list, element)
echo call('add', [list, element])
echo list
```

## Function references


```
let list = range(3)
let Fun = function('add')
echo Fun(list, 4)
echo list
```

With predefined argument(s) :

```
let list = range(3)
" add(list, element)
let Fun = function('add', [list])
echo Fun(4)
echo Fun(5)
echo list
```

## Lambda

```
let list = [2, 3, 5, 4, 1]
echo filter(list, {index, value -> value >= 4})
let list = [2, 3, 5, 1, -1]
echo map(list, {index, value -> index + value})
```

## Method

```
let number = -3.14
echo number->abs()
echo number->abs()->cos()
echo number->abs()->cos()->acos()
```

Lambda method :

```
let number = 3
echo number->{ x -> 2 * x }()
echo number->{ x, y -> x + y }(4)
```


## Closure

TODO : test

```
fun! Fonctional(fn, value)
	fun! Function(arg) closure
		return a:fn(a:arg, a:value)
	endfun
	return funcref('Function')
endfun

let list = range(10)
" add(list, element)
echo Fonctional(function('add'), 3)(list)
let F = Fonctional(function('add'), 5)
echo F(list)
```

## Dict functions

Generic dict function :

```
fun! Fundict (arg) dict
	echo self.name a:arg
endfun
" associate it with a dict
let dict = {'name' : 'John'}
let dict.fn = function('Fundict')
" call it
call dict.fn('Doe')
" function ref
let F = function('Fundict', dict)
call F('Smith')
" with empty arg
let G = function('Fundict', [], dict)
call G('Foo')
" with predefined arg
let H = function('Fundict', ['Bar'], dict)
call H()
```

Dict with a function :

```
let dict = {'name' : 'John'}
fun! dict.iam (arg) dict
	echo self.name a:arg
endfun
call dict.iam('Will')
```

# Buffers

Name from number :

```
echo bufname(1)
```

Number from name :

```
let name = bufname(1)
echo bufnr(name)
```

# Tabs & windows
## Introduction

Each window has a :

- local tab number
- global unique ID (until you restart vim, of course)

## Tab number

```
let current_tab = tabpagenr()
let last_tab = tabpagenr('$')
```

## Local window number

Get id :

```
let win_nr = winnr()
echo win_nr
```

Current local number in a given tab :

```
let tab_nr = 2
let win_nr = tabpagewinnr(tab_nr)
let last_win_nr = tabpagewinnr(tab_nr, '$')
let num_win_on_tab = last_win_nr
```

Go to it :

```
let win_nr = 2
execute win_nr 'wincmd w'
```

## Global id

Get id :

```
let win_local_nr = 2
let tab_nr = 3
let win_id = win_getid(win_local_nr, tab_nr)
echo win_id
let current_win_id = win_getid()
echo current_win_id
```

Go to id :

```
let win_id = 1012
call win_gotoid(win_id)
```

## Find a window

```
let win_list = win_findbuf(buf_nr)
```
