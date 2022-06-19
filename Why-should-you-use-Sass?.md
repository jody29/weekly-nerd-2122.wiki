# Why should you use Sass?
Why should you use Sass? That's the question that I kept asking my self when I see that so many design agencies are using Sass. In this article I will show how you can use Sass and why it is better than CSS.

## What is Sass?
Sass was designed by Hampton Catlin and developed by Natalie Weizenbaum in 2006. It is a CSS preprocessor, this means that it wil generate a CSS file from a Sass file. It allows you to write dry code that will be faster, more efficient, and easier to maintain.

![sasstocss](https://user-images.githubusercontent.com/66092262/174149559-c787e5eb-18f3-4614-8573-db8516ed24d3.png)

## What are the advantages over CSS?
With Sass you'll be able to write clean, easy and less CSS in a programming construct. Sass is also more stable, powerful and elegant because it's an extension of CSS. This makes it easier for designers and developers to work more efficiently and quicky. Sass is also compatible with all versions of CSS. THis means that you can use any available CSS library. It also lets you use nested syntax and useful functions like color manipulation, math functions and other values.

## Installing Sass
Now that we know why we should use Sass over CSS, we want to install it and use it. To be able to convert your .sass or .scss files you have to install Sass on your terminal.

##### NPM

```bash
npm install -g sass
```

##### Chocolatey

```bash
choco install sass
```

##### Homebrew

```bash
brew install sass/sass/sass
```

When the installation is complete. Check if Sass is actually installed on your command line, just to be sure.
```bash
sass --version
```

## Sass versus SCSS
Now that we are ready to use Sass, we will have to decide whether we will be using a .sass or .scss file format. The sass syntax was designed first, then SCSS came and it stands for Sassy CSS. SCSS is the most used syntax because it is the most similar to regular CSS files. The main difference between the two is that Sass files work with identation and SCSS with curly brackets. A disadvantage of Sass is that it does not support multi-line expressions

<blockquote>Tip: you can convert sass to scss or scss to sass by using the sass-convert command in the terminal.</blockquote>

#### SCSS

```scss
nav {
  ul {
    margin: 0;
    padding: 0;
    list-style: none;
  }

  li { display: inline-block; }

  a {
    display: block;
    padding: 6px 12px;
    text-decoration: none;
  }
}
```

#### Sass
```sass
nav
  ul
    margin: 0
    padding: 0
    list-style: none

  li
    display: inline-block

  a
    display: block
    padding: 6px 12px
    text-decoration: none
```

## How do you use Sass?
### Preprocessing
To be able to use your scss code on your website, you will have to convert your scss file to a css file. The best way to do this is with your command line. Since we have sass installed on our command line, we wil now be able to compile a scss file to css by using the `sass input.scss output.css` command. The input is the .scss file that you want to convert and the output is the css file that you want to build from the .scss file.

You can also watch individual files or directories with the `--watch` flag. This will tell sass to check if a .scss file has been changed so it can re-compile your CSS each time you save your .scss file. This can be done by this command.

```bash
sass --watch input.scss output.scss
```
You can do the same with directories.
```bash
sass --watch app/scss:public/stylesheets
```
Sass will now watch all the .scss files in the app/scss directory and compile it to a CSS file in the public/stylesheets folder each time you save your .scss file.

### Variables
When you have information you think you want to reuse, you can store this in variables. You can store things such as colors, fonts or any other css value. You can define a variable with the $ symbol.

```scss
$font-stack: Helvetica, sans-serif;
$primary-color: #333;

body {
    font: 100% $font-stack;
    color: $primary-color;
}
```

Variables can be really powerfull when working with brand colors and keeping them consistent throughout the site.

### Nesting
With Sass you will be able to nest you CSS selectors in the same visual hierarchy as your HTML. This makes your CSS more readable and it is easier to organize.

For example. If you have a nav element with a ul, and a li element with an a tag. In css you would style it like this

```css
nav ul {
  margin: 0;
  padding: 0;
  list-style: none;
}
nav li {
  display: inline-block;
}
nav a {
  display: block;
  padding: 6px 12px;
  text-decoration: none;
}
```
Now in Sass, it would look like this.
```scss
nav {
  ul {
    margin: 0;
    padding: 0;
    list-style: none;
  }

  li { display: inline-block; }

  a {
    display: block;
    padding: 6px 12px;
    text-decoration: none;
  }
}
```
As you can see, the ul, li and a selectors are nested inside the nav selector with sass. This is so much more readable and it's easier to keep everything together.

### Partials
With Sass you can also modularize your CSS by creating partials. By naming a Sass file with a leading underscore you can create a partial.

<img width="154" alt="Schermafbeelding 2022-06-18 om 12 17 56" src="https://user-images.githubusercontent.com/66092262/174433419-184802a6-f8bd-42aa-8db3-7cf81cfef43f.png">

If you want to use a partial file in your sass file, you have to use the `@use` rule.

```scss
@use 'styling/header';
@use 'styling/main';
```

### Mixins 
If you are really used to functional programming in javascript, then mixins are the best feature for you in sass. It lets you make groups of CSS declerations that you can reuse throughout your site. It's almost the same as writing a javascript funtion. You can even pass in values.

```scss
@mixin theme($theme: Darkgrey) {
  background: $theme;
  box-shadow: 0 0 1px rgba($theme, .25);
  color: #fff;
}

.info {
  @include theme;
}

.alert {
  @include theme($theme: Red)
}
```
### Extend/Inheritance
When you want that some selectors have the same properties, but only one property has to have a different value, then you can use placeholder classes. You can write a placeholder class and reuse it on selectors.

```scss
%message-shared {
  border: 1px solid #ccc;
  padding: 10px;
  color: #333;
}

.message {
  @extend %message-shared;
}

.succes {
  @extend %message-shared;
  border-color: green;
}

.error {
  @extend %message-shared;
  border-color: red;
}

.warning {
  @extend %message-shared;
  border-color: yellow;
}
```
Now when you compile your .scss file to .css, your CSS file should look like this.

```css
.message, .success, .error, .warning {
  border: 1px solid #ccc;
  padding: 10px;
  color: #333;
}

.success {
  border-color: green;
}

.error {
  border-color: red;
}

.warning {
  border-color: yellow;
}
```

### Operators
It's really helpful to use math in your CSS. Sass has a handful of standard math operators like `+, -, *, math.div(), and %`. To use an operator, you have to use the `@use` rule.

```scss
@use "sass:math";

.container {
  display: flex;
}

article[role="main"] {
  width: math.div(600px, 960px) * 100%;
}

aside[role="complementary"] {
  width: math.div(300px, 960px) * 100%;
  margin-left: auto;
}
```
After converting it to CSS, it would look like this.

```css
.container {
  display: flex;
}

article[role="main"] {
  width: 62.5%;
}

aside[role="complementary"] {
  width: 31.25%;
  margin-left: auto;
}
```

## Are there any disadvantages for using sass?
Now ofcourse, Sass is great and you should definitely use it over regular CSS. However, there are some disadvantages to it. Using Sass may cause losing benefits of the browser's built-in element inspector. The code also has to be compiled and it's difficult for troubleshooting.

But I think that these disadvantages are so minimum, that I would still recommend to use it over regualar CSS.

## Sources
* Coron, T. (2020, 10 januari). What is Sass? Your guide to this top CSS preprocessor. Creative Bloq. Geraadpleegd op 16 juni 2022, van https://www.creativebloq.com/web-design/what-is-sass-111517618
* Sass: Sass Basics. (z.d.). Sass-Lang. Geraadpleegd op 15 juni 2022, van https://sass-lang.com/guide
* Sass Introduction. (z.d.). W3 Schools. Geraadpleegd op 15 juni 2022, van https://www.w3schools.com/sass/sass_intro.php
* Solutions, M. (2021, 12 december). What is Sass CSS? Advantages & disadvantages of using Sass CSS. Medium. Geraadpleegd op 15 juni 2022, van https://mobiosolutions.medium.com/what-is-sass-css-advantages-disadvantages-of-using-sass-css-61a753d63a01#:%7E:text=Sass%20Advantages,work%20more%20efficiently%20and%20quickly.









