# Templates
This section tells you on how to use templates.
## Import templates
Import the main CSS file into your HTML file then add the link to the CSS for your template by using the `readme.md` of that template.
For example, for the `Coding` template, you would paste this:
```html
<link rel="stylesheet" src="https://gonerogueproductions.github.io/chordcss/templates/coding/main.css">
```
## More details
More details on Templates.
### Manual vs. Auto
The manual.css file inside each folder means that styles will not be automatically applied, but requiring a class to do it.
- To import a manual.css simply just replace `main.css` in the URL of the `<link>` to `manual.css`, like this for the `Coding` template:
```html
<link rel="stylesheet" src="https://gonerogueproductions.github.io/chordcss/templates/coding/manual.css">
```
### Combine Templates
To combine templates both templates will have to be manual or one can be manual.
Simply just import both CSS files.
