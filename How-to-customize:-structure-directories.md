All Information added to https://github.com/kartevonmorgen/kartevonmorgen.ts/wiki/Customization

# This is an archive Version

To manage Karte von Morgen well-structured we keep all of data related to a project will be under directories with the name of the project

## Styles
- Styles: `/styles/${project}`

## Dropdowns
- [Categories dropdown](https://github.com/kartevonmorgen/kartevonmorgen.ts/wiki/How-to-customize:-categories-dropdown): `public/projects/${project}/dropdowns/categories.csv`
- [Regions dropdown](https://github.com/kartevonmorgen/kartevonmorgen.ts/wiki/How-to-customize%3A-regions-dropdown): `public/projects/${project}/dropdowns/regions.csv`

## Checkboxes
- [Main Tags checkboxes](https://github.com/kartevonmorgen/kartevonmorgen.ts/wiki/How-to-customize:-main-tags-checkboxes): `public/projects/${project}/checkboxes/main-checkboxes.csv`

## Burger Menu
- Burger menu: `public/projects/${project}/burger-menu.json`
- Burger menu icon: `/public/projects/${project}/icons/burger-menu-icon.webp`

## Map Config
- Config: `public/projects/${project}/config.json`

## Icons
- Burger menu: `public/projects/${project}/icons/burger-menu-icon.webp`

## Pins
- Pins: `public/projects/${project}/pins`


The 'public* folder is just needed for development purposes. The Enduser accesses the csv file without the 'public' folder in the domain. i.e. https://dev.kartevonmorgen.org/projects/main/dropdowns/categories.csv