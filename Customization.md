Clients are motivated to have their own customization. Having that on mind, Karte von Morgen is designed to be highly flexible. Hence, we respect the [Open-Closed Principle](https://en.wikipedia.org/wiki/Open%E2%80%93closed_principle#:~:text=In%20object%2Doriented%20programming%2C%20the,without%20modifying%20its%20source%20code.) in every aspect of project. By that we mean adding a customization should be possible by adding a file or few files, but not changing the code base. Which led us to separate configuration and styling files from the project.

# Flexible Modules & Styles
## Map Config
General configuration of map including the default center and zoom when map opens

# Styles
The general style of project is defined under [styles directory](https://github.com/kartevonmorgen/kartevonmorgen.ts/tree/develop/styles)

## Icons
For now only the burger menu's icon is dynamic. More flexible would be available as requested

## Pins
The balloons can be replaced with new images

## Burger Menu
The burger menu appears on the top right corner of the map and is responsible for showing primary links. This menu is configurable through its config file. The top right is dynamic in terms of link, title, icon, and policy. policy is the strategy whether to open the link in the current tab or open a new one

#### File directory
Please check [How to customize: structure directories](https://github.com/kartevonmorgen/kartevonmorgen.ts/wiki/How-to-customize:-structure-directories#burger-menu)

#### Sample files
- [A sample file](https://github.com/kartevonmorgen/kartevonmorgen.ts/blob/develop/public/projects/main/burger-menu.json) for the burger menu config
- [A sample file](https://github.com/kartevonmorgen/kartevonmorgen.ts/blob/develop/public/projects/main/icons/burger-menu-icon.webp) for the burger menu icon

#### JSON Scheme (Technical)
[Here on the repository](https://github.com/kartevonmorgen/kartevonmorgen.ts/blob/f13cb2e7d472d7044c7ae00e1cb146bf13252db7/pages/api/v0/maps/%5Bproject%5D/config/burger-menu.ts#L36) you can find the actual type of burger menu config <br>
Here is the link to LinksWithIcon data transfer object: [link](https://github.com/kartevonmorgen/kartevonmorgen.ts/blob/develop/dtos/LinkWithIcon.ts)

#### JSON Scheme (Non-Technical)

```typescript
[
  {
    link: string
    title: string
    icon: fontAwesomeIconName
    policy: "self" | "newTab"
  }
]
```

The type of icon is font-awesome `IconProp` but for the sake of simplicity let's consider that a font-awesome icon name 

#### Image Preview
![Burger Menue](https://user-images.githubusercontent.com/7106251/148426859-78dfccf3-de2d-41d2-9732-980488873c04.png)

## Predefined Tags
predefined set of tags, which is shown like categories:
- as a dropdown in the search bar [#364](https://github.com/kartevonmorgen/kartevonmorgen/issues/364) and [#776](https://github.com/kartevonmorgen/kartevonmorgen/issues/776)
- as a checkbox-list below the search-field (in the filter area) [#68](https://github.com/kartevonmorgen/kartevonmorgen.ts/issues/68)
- as a dropdown in the tags field while editing
- as a checkbox-list above the tagfield while editing [#760](https://github.com/kartevonmorgen/kartevonmorgen/issues/760)