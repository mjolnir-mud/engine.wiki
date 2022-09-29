The [`templates`]() plugin provides Mjolnir the ability to render themed templates. The plugin has three primary
components to it, `templates`, `themes`, and `styles`.

## Templates
A Template implements the [`Template`]() interface. Templates are responsible for rendering a template to a string. Like
many other components within the Mjolnir engine, templates have to be registered with the engine before they can be used.
This can be done by calling the `templates.RegisterTemplate` function.

The interface is made up of three functions, `Name`, `Style`, and `Render`. The `Name` function returns the name of the
template, it is used by the template registry to identify the template. The `Style` function returns the name of the [`style`]()
that the template uses. When the template is rendered the identified style is used from the set theme when rendering the
template. The `Render` function is responsible for rendering the template to a string. The function takes a single `interface{}`
parameter which is used to pass data to the template.

## Styles
The templates plugin implements styles using [lipgloss](https://github.com/charmbracelet/lipgloss). Global styles are
typically defined in the [`theme`]().

## Themes
Themes are used to define the look and feel of the game. Themes are made up of a set of predefined styles with specific
keywords representing the domain of the style. 