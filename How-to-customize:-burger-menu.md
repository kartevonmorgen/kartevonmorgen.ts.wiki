The burger menu appears on the top right corner of the map and is responsible for showing primary links. This menu is configurable through its config file

## File directory
Please check [How to customize: structure directories](https://github.com/kartevonmorgen/kartevonmorgen.ts/wiki/How-to-customize:-structure-directories#burger-menu)

## Sample files
- [A sample file](https://github.com/kartevonmorgen/kartevonmorgen.ts/blob/develop/public/projects/main/burger-menu.json) for the burger menu config
- [A sample file](https://github.com/kartevonmorgen/kartevonmorgen.ts/blob/develop/public/projects/main/icons/burger-menu-icon.webp) for the burger menu icon

## JSON Scheme (Technical)
[Here on the repository](https://github.com/kartevonmorgen/kartevonmorgen.ts/blob/f13cb2e7d472d7044c7ae00e1cb146bf13252db7/pages/api/v0/maps/%5Bproject%5D/config/burger-menu.ts#L36) you can find the actual type of burger menu config <br>
Here is the link to LinksWithIcon data transfer object: [link](https://github.com/kartevonmorgen/kartevonmorgen.ts/blob/develop/dtos/LinkWithIcon.ts)

## JSON Scheme (Non-Technical)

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

## Image Preview
![Burger Menue](https://user-images.githubusercontent.com/7106251/148426859-78dfccf3-de2d-41d2-9732-980488873c04.png)