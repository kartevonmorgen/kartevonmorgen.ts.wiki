Clients are motivated to have their own customization. Having that on mind, Karte von Morgen is designed to be highly flexible. Hence, we respect the [Open-Closed Principle](https://en.wikipedia.org/wiki/Open%E2%80%93closed_principle#:~:text=In%20object%2Doriented%20programming%2C%20the,without%20modifying%20its%20source%20code.) in every aspect of project. By that we mean adding a customization should be possible by adding a file or few files, but not changing the code base. Which led us to separate configuration and styling files from the project.

To manage Karte von Morgen well-structured we keep all of data related to a project will be under directories with the name of the project
The 'public* folder is just needed for development purposes. The Enduser accesses the csv file without the 'public' folder in the domain. i.e. https://dev.kartevonmorgen.org/projects/main/dropdowns/categories.csv

# Predefined Tags
predefined set of tags, which is shown like categories:
- as a dropdown in the search bar [#364](https://github.com/kartevonmorgen/kartevonmorgen/issues/364) and [#776](https://github.com/kartevonmorgen/kartevonmorgen/issues/776)
  - as a dropdown in the tags field while editing
- as a checkbox-list below the search-field (in the filter area) [#68](https://github.com/kartevonmorgen/kartevonmorgen.ts/issues/68)
  - as a checkbox-list above the tagfield while editing [#760](https://github.com/kartevonmorgen/kartevonmorgen/issues/760)

## Dropdowns
This predefined list of categories (prominent tags) is customizable. Each iframe / URL can redirect to a different set by just changing the URL from  `/m/main?` to  `/m/${project}?` 
Example: https://new.kartevonmorgen.org/m/main?c=50,10&z=7.00 to https://new.kartevonmorgen.org/m/edu?c=50,10&z=7.00



**File directory**
- [Categories dropdown](https://github.com/kartevonmorgen/kartevonmorgen.ts/wiki/How-to-customize:-categories-dropdown): `public/projects/${project}/dropdowns/categories.csv`
- [Regions dropdown](https://github.com/kartevonmorgen/kartevonmorgen.ts/wiki/How-to-customize%3A-regions-dropdown): `public/projects/${project}/dropdowns/regions.csv`

### categories
When the search input is empty, the dropdown displays a adaptable set of important tags and categories based on its CSV file. 

**Sample File for category CSV**
[A sample file for the categories CSV](https://github.com/kartevonmorgen/kartevonmorgen.ts/blob/develop/public/projects/main/dropdowns/categories.csv)

**CSV Preview for category csv**
| label                                   | value                                              | headline | bold | underline | italic | fontSize | icon |
|-----------------------------------------|----------------------------------------------------|----------|------|-----------|--------|----------|------|
| Aktion der Woche                        |                                                    | true     |      |           |        |          |      |
| regionale Einkaufsführer                | einkaufsführer                                     |          |      |           |        |          |      |
| Kleidung & secondhand (fairfashion)     | fair fairfashion Kleidung secondhand futurefashion |          |      |           |        |          |      |
| Beispiele zur erweiterten Suche         |                                                    | true     |      |           |        |          |      |
| #Fridays – filtern nur nach Stichworten | #Fridays                                           |          |      |           |        |          |      |


**Image Preview**

![Categories Dropdown](https://user-images.githubusercontent.com/7106251/144573959-e4c15655-3b93-4131-ac78-bc2315205c44.png)

### regions 
Also key regions can be defined as CSV file, which will be promoted by clicking in the location searchfield below the content search. The search filters shows these regions as a Select dropdown that when a client click on the desired option, the map flies to the specified region.

**Sample File for regions csv**
[A sample file for the regions CSV](https://github.com/kartevonmorgen/kartevonmorgen.ts/blob/develop/public/projects/main/dropdowns/regions.csv)

**CSV Preview**
| label                                        | value     | headline | bold | underline | italic | fontSize |
|----------------------------------------------|-----------|----------|------|-----------|--------|----------|
| … Bitte Ortsnamen eingeben und Enter drücken |           |          |      |           |        |          |
| Baden-Württemberg:                           |           | true     |      |           |        |          |
| Stuttgart                                    | Stuttgart |          |      |           |        |          |
| Karlsruhe                                    | Karlsruhe |          |      |           |        |          |
| Freiburg                                     | Freiburg  |          |      |           |        |          |


**Image Preview**
![Regions Dropdown](https://user-images.githubusercontent.com/7106251/144585506-f33a6e84-ce50-4bff-bbcc-964a24084018.png)

**Technical Discussion on dropdowns**
Issues: [#364](https://github.com/kartevonmorgen/kartevonmorgen/issues/364) and [#776](https://github.com/kartevonmorgen/kartevonmorgen/issues/776)

## Checkboxes

This feature should help faster filtering and mapping. You can define a few checkboxes (we recommend less than 10) that help the user to filter for prominent topics and especially to map easily with the correct tags. Behind one checkbox can be many tags.
It's possible to facilitate the search options by providing a set of tags as checkboxes. These checkboxes render at the search filter area and the add/edit entity forms. The data for the checkboxes from a configurable CSV file.

**File directory**
- Main Tags checkboxes: `public/projects/${project}/checkboxes/main-checkboxes.csv`

**Sample File**
[A sample file for the checkboxes CSV](https://github.com/kartevonmorgen/kartevonmorgen.ts/blob/develop/public/projects/main/checkboxes/main-checkboxes.csv)

**CSV Preview**
label | value | headline
-- | -- | --
regionale Einkaufsführer | einkaufsführer |  
Lebensmittel | bio,Lebensmittel,vegan,weltladen |  
Handwerk | handwerk |  
Einzelhandel | einzelhandel |  
Café | café,kaffee | Gastronomie
Restaurant | restaurant,essen |  
Bar | bar,getränke |  
Yoga | yoga | Wellness & Gesundheit
Massage | massage |  
Fitness | fitness |  
Buchhandlung | bücher | Bildung & Kultur
Museum | museum |  
Theater | theater |  
Werkstatt | werkstatt |  
Second Hand | secondhand |  

**Examples, where Checkboxes get shown**
While Search
![Checkboxes in the search filters](https://user-images.githubusercontent.com/7106251/144588320-f6ac7faf-9a1d-4a8b-83a2-626597ff11e7.png)

While Mapping
![Checkboxes in the forms](https://user-images.githubusercontent.com/7106251/144588337-1714d6d4-ecfa-4fd0-9bdf-3f43c5f3f090.png)

**Technical Discussion**
Issue [#760](https://github.com/kartevonmorgen/kartevonmorgen/issues/760)

### Hide Checkboxes
If there is no csv file in the public checkboxes folder (`public/projects/${project}/checkboxes/main-checkboxes.csv`) than just no checkboxes will be shown anywhere.

Since 2025 you can partly hide the checkboxes by the following commands in the URL 
* **&boxes=mapping** only show checkboxes in the mapping dialogue (edit or add new entries) and hide it while search https://dev.kartevonmorgen.org/m/main?c=42.3786%2C24.4588&z=5.00&mapColorMode=gray&typechooser=no&ratings=hide&boxes=mapping
* **&boxes=search** hide checkboxes while mapping and only show below searchfield. https://dev.kartevonmorgen.org/m/main?c=42.3786%2C24.4588&z=5.00&mapColorMode=gray&typechooser=no&ratings=hide&boxes=search
* show: it shows on the searching and mapping
* hide: doesn't show anywhere

**Technical Discussion**
Issue [#235](https://github.com/kartevonmorgen/kartevonmorgen.ts/issues/235)


## Hide Type Buttons

You can control, if the 3 Type-Buttons below the searchline is visible or not via an ULR command. It is optional with the default value of show

- **typechooser=no** https://dev.kartevonmorgen.org/en/m/main?c=50.8129%2C5.5920&z=6.00&mapColorMode=gray&typechooser=no

<img width="933" height="364" alt="Image" src="https://github.com/user-attachments/assets/24814223-510c-41f7-ae4f-66da1f25b019" />

- **typechooser=hide** https://dev.kartevonmorgen.org/en/m/main?c=50.8129%2C5.5920&z=6.00&mapColorMode=gray&typechooser=hide

<img width="918" height="948" alt="Image" src="https://github.com/user-attachments/assets/34e6530c-54cc-4c05-9e0a-a91fb8a04195" />

- **typechooser=show** https://dev.kartevonmorgen.org/en/m/main?c=50.8129%2C5.5920&z=6.00&mapColorMode=gray&typechooser=show
Allways visible


**Technical Discussion**
Issue [#197](https://github.com/kartevonmorgen/kartevonmorgen.ts/issues/197) (Nov. 2025)

# Hide Ratings
By using the URL command "**&ratings=hide** at the end of the URL you can hide ratings and rating-buttons completly
https://dev.kartevonmorgen.org/m/main?c=51.7924%2C7.7751&z=5.00&mapColorMode=gray&typechooser=no&ratings=hide

# Map Config
General configuration of map including the default center and zoom when map opens
```
{
  "map": {
    "location": {
      "lat": 50.826,
      "lng": 5.6030,
      "zoom": 6
    },
	"colorStyle": "standard"
  },
  "popularTags": {
    "min_count": 2
  },
  "sidebar": {
    "title": 
   }
}

```

**File directory**
- Config: `public/projects/${project}/config.json`

## Map Color
Sometimes its better if the map-background is just grey to have less disturbance for website-visitors and to make especially green points more prominent.

In the `config.json` you can define, if the default view of the map is grey or colorful
![grafik](https://github.com/user-attachments/assets/8bde186e-5d0c-4389-bf85-6f064bb9301b)

- color: "colorStyle": "standard"
- grey: "colorStyle": "gray"

Every User can change the background color with the slider on the right side, and for each Iframe you can just define the background color by the following URL-Attribute:
- &mapColorMode=gray      Example: https://www.kartevonmorgen.org/m/main?c=50.8198%2C5.6030&z=6.00&mapColorMode=gray
- &mapColorMode=standard  Example: https://www.kartevonmorgen.org/m/main?c=50.8129%2C5.6030&z=6.00&mapColorMode=standard


**Technical discussion**
Issue: https://github.com/kartevonmorgen/kartevonmorgen.ts/issues/227

## Styles
The general style of project is defined under [styles directory](https://github.com/kartevonmorgen/kartevonmorgen.ts/tree/develop/styles)
**File directory**
- Styles: `/styles/${project}`

## Pins
The balloons can be replaced with new images
**File directory**
- Pins: `public/projects/${project}/pins`

### Pin-Type Colours and Left border color of the cards in the sidebar
- it is now fully configurable through the config.json inside the project folders
- the theme colors are optional and if not present it falls back to the default colors we already have
- **It is a breaking change since the variables in the main.js are modified**. So if for any customer we manually mount the main.js on the deployment stage they needs to get updated
- Since the color of the buttons of the type chooser and the borders are shared for keeping the consistency, changing this color will also change the color of the type choosers

Sample of the new config.json file. A new field of theme is added
```json
{
  "map": {
    "location": {
      "lat": 50.8129,
      "lng": 5.6030,
      "zoom": 6
    },
    "colorStyle": "gray"
  },
  "popularTags": {
    "min_count": 2
  },
  "sidebar": {
    "title": ""
  },
  "theme": {
    "categoryColors": {
      "initiative": "#a4c93e",
      "company": "#31a1b6",
      "event": "#eb80a9"
    }
  }
}
```


### Pin Colours by Hashtags
The Colour of pins are adjustable, based on their hashtags. 
As requirement the pin colors should be adjustable based on tags easily. For that reason, we introduced a `csv` configuration in which tags and their colors can be defined, and the pins or markers will get that color dynamically.
A German End-User description of this function can be found here: https://blog.vonmorgen.org/pin-farben/

**File directory**
The configuration file is under: `public/projects/{project}/pins/dynamic_colors.csv`

**Configuration structure**
It has two columns of `tag` and `color`. the `tag` is a single string representing a tag. And, the color can be any valid css color like: `#ADFF2F`, `greenyellow`, or etc.

**File example**

| tag            | color       |
|----------------|-------------|
| refill-station | #ffa500     |
| refill         | goldenrod   |
| cd             | greenyellow |

**Screenshot**
![customized map marker colors based on tags](https://user-images.githubusercontent.com/7106251/190867236-a9167c40-7102-459d-8018-094d7d031859.png)

**Error-Handling**
Most errors occur, if you have a spacing in the color-coloum.

#### Technical Details
When a map marker wants to get rendered it calls NextJS backend api with the tags from the entry to check whether there's any color associated with them or not. if there any tag of the entry exist in the `csv` file the first matching color will return to be used in the markers.

In the end if no matching color excited in the configuration, the default colors or icons will be used.

**Map markers**
there are two different map markers. circles and balloons.

- **circles**: the color will be used as is without any changes
- **balloons**: as the first iteration of test I realized using a single color for the balloons will cause the problem of inconsistency and decreases the quality of user interface as it will be flatted and will have no beautiful 3D shades. therefore, in order to keep the consistency as much as possible I used the `lightness` values from the default balloon SVGs. the lighnesses and offsets are:

```json
[
  {
    "offset": 0,
    "lightness": 0.94
  },
  {
    "offset": 0.1285,
    "lightness": 0.87
  },
  {
    "offset": 0.2977,
    "lightness": 0.79
  },
  {
    "offset": 0.4696,
    "lightness": 0.73
  },
  {
    "offset": 0.643,
    "lightness": 0.68
  },
  {
    "offset": 0.8186,
    "lightness": 0.66,
  },
  {
    "offset": 1,
    "lightness": 0.65,
  },
]
```

**API**
endpoint: `/api/v0/maps/main/tags/markers/colors`
params: tags: string[] (optional)
returns:
- all tag colors `tags` params is not peresent
- first matching tag color if a tag from the `tag` param exists in the configuration
- otherwise, an empty array with the `hasData: false`

**Test Cases**
- url: http://localhost:3000/en/m/main?c=50.9748%2C11.0285&z=17.00&search=refill-station
- configuration file:

| tag            | color       |
|----------------|-------------|
| refill-station | #ffa500     |
| refill         | goldenrod   |
| cd             | greenyellow |


**Technical discussion**
issue: [#5](https://github.com/kartevonmorgen/kartevonmorgen.ts/issues/5)

## Icons on Pins
You can add individual Icons to the Pins on the map. That gives your map an individual look and if you use clear Icons on the Pins, the user can find faster, what he/she is looking for.

It is a two step Process, to add the icons
1. Make the icons available in the code
2. Define which tag of an entry triggers which icon on the pin

#### Make Icons available

Not any icon can be just used, but we have to import it to our repo first in https://github.com/kartevonmorgen/kartevonmorgen.ts/blob/develop/components/MapMarkerIcon.tsx and deploy a new version.

You can choose any Icon from https://react-icons.github.io/react-icons/
You need to send us the link or name of your icon, so we can make it available in our code of the map

#### Make Icons visible on the map
you can choose hashtags and assign an icon to them via a csv file in the public folder, accessible via nextcloud.

**File directory**
- Config: `public/projects/${project}/pins/dynamic_icons.csv`

<html>
<body>

tag | icon
-- | --
refill | FaRegFutbol

</body>
</html>


https://github.com/kartevonmorgen/kartevonmorgen.ts/blob/develop/public/projects/main/pins/dynamic_icons.csv

**Technical discussion**
Issue: https://github.com/kartevonmorgen/kartevonmorgen.ts/issues/218

## Burger Menu
The burger menu appears on the top right corner of the map and is responsible for showing primary links. This menu is configurable through its config file. The top right is dynamic in terms of link, title, icon, and policy. policy is the strategy whether to open the link in the current tab or open a new one

**File directory**
- Burger menu Icons: `public/projects/${project}/icons/burger-menu-icon.webp`
- Burger menu: `public/projects/${project}/burger-menu.json`
- Burger menu icon: `/public/projects/${project}/icons/burger-menu-icon.webp`


**Sample files**
- [A sample file](https://github.com/kartevonmorgen/kartevonmorgen.ts/blob/develop/public/projects/main/burger-menu.json) for the burger menu config
- [A sample file](https://github.com/kartevonmorgen/kartevonmorgen.ts/blob/develop/public/projects/main/icons/burger-menu-icon.webp) for the burger menu icon

**JSON Scheme (Technical)**
[Here on the repository](https://github.com/kartevonmorgen/kartevonmorgen.ts/blob/f13cb2e7d472d7044c7ae00e1cb146bf13252db7/pages/api/v0/maps/%5Bproject%5D/config/burger-menu.ts#L36) you can find the actual type of burger menu config <br>
Here is the link to LinksWithIcon data transfer object: [link](https://github.com/kartevonmorgen/kartevonmorgen.ts/blob/develop/dtos/LinkWithIcon.ts)

**JSON Scheme (Non-Technical)**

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

**Image Preview**
![Burger Menue](https://user-images.githubusercontent.com/7106251/148426859-78dfccf3-de2d-41d2-9732-980488873c04.png)



