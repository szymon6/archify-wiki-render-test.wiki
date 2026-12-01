# Archify wiki render test

Diagram exported with `archify export-svg … --theme both --preset classic` (shadcn/Geist fork).

## Theme-aware (`<picture>`)

<a href="images/web-app-light.svg"><picture><source media="(prefers-color-scheme: dark)" srcset="images/web-app-dark.svg"><img alt="Sample web app architecture" src="images/web-app-light.svg"></picture></a>

## Plain image, light

![Sample web app architecture, light](images/web-app-light.svg)

## Plain image, dark

![Sample web app architecture, dark](images/web-app-dark.svg)
