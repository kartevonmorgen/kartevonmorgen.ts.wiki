Moved to: https://github.com/kartevonmorgen/kartevonmorgen.ts/wiki/Customization#pin-colours

## Introduction
As requirement the pin colors should be adjustable based on tags easily. For that reason, we introduced a `csv` configuration in which tags and their colors can be defined, and the pins or markers will get that color dynamically.
A German End-User description of this function can be found here: https://blog.vonmorgen.org/pin-farben/

## File directory
The configuration file is under: `public/projects/{project}/pins/dynamic_colors.csv`

### Configuration structure
It has two columns of `tag` and `color`. the `tag` is a single string representing a tag. And, the color can be any valid css color like: `#ADFF2F`, `greenyellow`, or etc.

### File example

| tag            | color       |
|----------------|-------------|
| refill-station | #ffa500     |
| refill         | goldenrod   |
| cd             | greenyellow |

### Error-Handling
Most errors occur, if you have a spacing in the color-coloum.

## Details
When a map marker wants to get rendered it calls NextJS backend api with the tags from the entry to check whether there's any color associated with them or not. if there any tag of the entry exist in the `csv` file the first matching color will return to be used in the markers.

In the end if no matching color excited in the configuration, the default colors or icons will be used.

### Map markers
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

### API
endpoint: `/api/v0/maps/main/tags/markers/colors`
params: tags: string[] (optional)
returns:
- all tag colors `tags` params is not peresent
- first matching tag color if a tag from the `tag` param exists in the configuration
- otherwise, an empty array with the `hasData: false`

## Test Cases
- url: http://localhost:3000/en/m/main?c=50.9748%2C11.0285&z=17.00&search=refill-station
- configuration file:

| tag            | color       |
|----------------|-------------|
| refill-station | #ffa500     |
| refill         | goldenrod   |
| cd             | greenyellow |


## Screenshot
![customized map marker colors based on tags](https://user-images.githubusercontent.com/7106251/190867236-a9167c40-7102-459d-8018-094d7d031859.png)


## Technical discussion
issue: [#5](https://github.com/kartevonmorgen/kartevonmorgen.ts/issues/5)