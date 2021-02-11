# Templating-engines

I've worked with multiple templating engines over the course of time. Here are the three I've used and looked into

## EJS
I've used EJS the least. The syntax of EJS is `<% {insert code} %>`. Otherwise is writes similarly to regular HTML.
Variables get add through the following syntax: 

#### What I like about EJS:
* Uses plain HTML syntax for default HTML elemtens
#### What I don't like about EJS:
* Complicated syntax for anything dynamic, using different kinds of follow ups after `<%`
* **Very** barebones documentation

## Handlebars
#### What I like about HBS:
* Uses plain HTML syntax for default HTML elemtens
* Using `{{ variable }}` is not unlike common Frontend Frameworks I work with.
* Feels a lot like JS
* I've used it before

#### What I don't like about HBS:
* It still looks a lot like HTML which can be hard to read.


## Pug
#### What I like about Pug:
* Indentation based formatting. Makes for clean/understandable code that also works.
* Keywords for things such as `include` or `mixin` don't require much additional syntax
* I've used it before
#### What I don't like about Pug:
* There is learning curve about using Pug, even when not having used it in some time.

## Conclusion
I'm using Pug because I'm comfortable with it enough to make this project. The complete difference compared normal HTML syntax helps me mentally separate this from writing HTML. Good bonus point is that there are good conversion tools for HTML to/from PUG and that the Docs are really extensive with a lot of good examples.