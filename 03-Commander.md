![](https://user-images.githubusercontent.com/77888923/124293867-62bb1e80-db57-11eb-889b-b5dd9d877b34.png)
# Central input of Recoda Workspace `BETA`
## What is commander?
Commander is Recoda Workspace command-line inspired by Auto CAD command-line, this is central input for doing various tasks inested of seraching that options through the interface. 

## How do you use commander?
1. press key `G` or click on the command-line
1. write command without whitespaces (`SPACE` key in command-line = `ENTER`)
1. press `SPACE` or `ENTER` to execute command


## What can commander do?
Currently commander works only with div element and custom tags, and can do common task as:
* add class
* add multiple classes
* Add multiple items with custom tags
* Add multiple items with custom tags and classes
* One level of grouping

## What is plan for the?
Make this the most powerfull feature of recoda-ws so you could write command syntax for HTML, CSS, attributes, have combo class prests like `$btn-primary` which will add classes `.mx-2.my-1..br-1.bg-primary `or `.btn.btn-primary` and you could automate your workflow using commands and 

## Why it is only working with divs?
You wanna add `<a>` tag, Oxygen has button, text link and link wrapper which are using that tag, so it in future we need to decide which component will add >a command  (eg. `a` = > link wrapper, `abutton` = > button component with a tag, `alink` => text link with <a> tag)

## What commands are currently supported?
`>` add child  ||
`+` add sibling  ||
`()` group  ||
`*` multiply  ||
`.` add classs
## Syntax examples
### Add multiple classes
`.class1.class2.class3`
### Add multiple elements with custom tags
`>ul>li+li>a`
### Add multiple elements with custom tags + grouping one level + multiply
`>ul>(li+li>a)*5`
### Add multiple elements with custom tags + grouping one level + multiple classes
`>ul.myclass.class1>(li.class2+li.myclass>a.other-class)*5+p.class1`