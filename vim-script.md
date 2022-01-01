<!-- vim: set filetype=markdown: -->

<!-- vim-markdown-toc GFM -->

+ [Ex command output into a variable](#ex-command-output-into-a-variable)
+ [Shell command output into a variable](#shell-command-output-into-a-variable)
+ [List content into a file](#list-content-into-a-file)
+ [Code content](#code-content)
+ [Normal mode](#normal-mode)
+ [Expression content](#expression-content)
+ [Pointer : variable name](#pointer--variable-name)
+ [Function name](#function-name)
+ [Function arguments](#function-arguments)
+ [Function references](#function-references)
+ [Closure](#closure)

<!-- vim-markdown-toc -->

# Ex command output into a variable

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

# Shell command output into a variable


With `system*()` :

```
let var = system('ls -l')
echo var
let list = systemlist('ls -l')
echo list
```

# List content into a file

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

# Code content

With `:execute` :

```
let code = 'let var = range(5)'
execute code
echo var
```

# Normal mode

With `:normal` :

```
let delta = 2
execute 'normal! ' . delta . "\<c-o>"

```

# Expression content

```
let expression = "strftime('%H:%M')"
echo eval(expression)
```

Revert `string()` :

```
let list = range(10)
let str = string(list)
" returns 1 = string
echo type(str)
let new_list = eval(str)
" returns 3 = list
echo type(new_list)
```
# Pointer : variable name

Variable containing the name of another variable :

```
let var = 'hello'
let ptr = 'var'
echo {ptr}
```

# Function name

Variable containing a function name :

```
let fun = 'strftime'
echo {fun}('%H:%M')
```

# Function arguments

Function `call(function, argument-list)` :

```
let list = range(5)
let element = 'new'
" add(list, element)
echo call('add', [list, element])
echo list
```

# Function references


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

# Closure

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
