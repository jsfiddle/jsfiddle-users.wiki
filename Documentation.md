# Getting started

How to get started with JSFiddle

## New fiddle or a Boilerplate

Opening an empty fiddle will give you the option to start fresh or create a fiddle from our boilerplates:

<img src="https://github.com/jsfiddle/jsfiddle-users/assets/34213/2458bcff-a6dc-4a5f-bea9-2a5f6201c48d" width="600">

## Entering and running code

JSFiddle has the notion of panels (or tabs if you switch into the tabbed layout), there are 4 panels, 3 where you can enter code, and 1 to see the result.

- **HTML** - structure code, no need to add body doctype head, that's added automatically
- **CSS** - styles. You can switch pre-pocessor to SCSS
- **JavaScript** - behavior. There are many frameworks and code pre-processors you can use

Once you enter code, just hit Run in the top actions bar, and the fourth panel with results will appear. 

## Saving and Forking code

- **Save / Update** will do what you think, it'll save a new fiddle or update an existing one (and add a version number to it)
- **Fork** will split out an existing fiddle into a new one

## Setting fiddle as Base Version

> This action is available for logged in users only.

If you're working a fiddle and updating it, the version number will increase, sometimes if you're satisfied with the code you have it's good to save it so that the version numbers are hidden, and the version you've set as base will become the default one.

For example if you have a fiddle `jsfiddle.net/oskar/aba321/23` setting as base will make the 23 version accessible at `jsfiddle.net/oskar/aba321`

# Panels settings

## HTML panel

- **Language** – `HTML` or `HAML`
- **Doctype** – documents doctype, ie. `HTML5`, `XHTML`, etc
- **Body tag attributes** – additional attributes on the `<body>` tag, for example adding `data-custom-theme="dark"` would produce `<body data-custom-theme="dark">`

<img src="https://github.com/jsfiddle/jsfiddle-users/assets/34213/709c460c-439d-49ae-bc10-5a645d954664" width="350">

## CSS panel

- **Language** – `CSS` or a few preprocessors `SCSS`, `SASS`, `PostCSS`
- **Options** – additional options, like the ability to normalize (reset) CSS

<img src="https://github.com/jsfiddle/jsfiddle-users/assets/34213/a0064f30-43ef-432d-bf7d-285e05437398" width="350">

## JavaScript panel

- **Language** – Preprocessor, ie `CoffeeScript`, `TypeScript`, `Babel`, `Vue`, `React`, etc.
- **Frameworks & Extensions** – many commonly used JS frameworks (and their extensions)
- **Framework `<script>` attribute** – attribute added to the included framework script tag, ie `<script src="..." data-angular-custom-thingy>`

<img src="https://github.com/jsfiddle/jsfiddle-users/assets/34213/266c7af7-7336-4319-8904-1523840699d6" width="350">

# Editor settings

## Layout and themes

JSFiddle allows you to switch the layout of the editor from the classic 2x2 grid to something that suits your needs. In addition to the grids mode it also has a **tabbed mode**.

Grids are fully resizable. As an addition resizing the **Results panel will tell you its width** (handy for working on media queries).

There are two themes to choose from: **Dark** (default) and **Light**. 

<img src="https://github.com/jsfiddle/jsfiddle-users/assets/34213/47f2fe6d-ae58-459a-9950-f23052866965" width="600">

# Fiddle meta

- **Title** – Title of the fiddle will be displayed on your public profile
- **Description** – well, the description of the fiddle. It will be displayed in your public fiddle list

> NOTE: description field will be retired in 2024, in favor of a single title field.

# External resources

Add resource by:

- **URL from the web** – this will embed the specific URL in your fiddle.
- **CDNJS** – just start typing a library name and an auto-compelete will suggest libraries you and insert:

<img src="https://github.com/jsfiddle/jsfiddle-users/assets/34213/4f1564be-2924-49b1-8a29-1f4d3749645d" width="350">

# Embedding fiddles

<img src="https://github.com/jsfiddle/jsfiddle-users/assets/34213/e6a607ed-0e41-42f8-a3d9-a25f6231f2d1" width="600">

## Embed options

Embed has a few visual options:

- **Tabs** – Pick which tabs to include in the embed
- **Visual** – Light or dark theme, and specific color accents (hex code)
- **Embed snippet** – embed can be used as an `iframe` or `script`. The benefit of using script is that it's not blocking rendering and height can be automatically adjusted, so it fits the code in each tab.

## Changing tabs order

In example if to show the result as the first tab add `result,js,html,css` to the URL: `<iframe src="http://jsfiddle.net/zalun/NmudS/embedded/result,js,html,css/">`