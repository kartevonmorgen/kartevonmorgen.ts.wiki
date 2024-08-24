This is archived version.
Current version here: https://github.com/kartevonmorgen/kartevonmorgen.ts/wiki/Customization#checkboxes


It's possible to facilitate the search options by providing a set of tags as checkboxes. These checkboxes render at the search filter area and the add/edit entity forms. The data for the checkboxes from a configurable CSV file.

## File Directory
Please check [How to customize: structure directories](https://github.com/kartevonmorgen/kartevonmorgen.ts/wiki/How-to-customize:-structure-directories#checkboxes)

## Sample File
[A sample file for the checkboxes CSV](https://github.com/kartevonmorgen/kartevonmorgen.ts/blob/develop/public/projects/main/checkboxes/main-checkboxes.csv)

## CSV Preview
| label                    | value                            |
|--------------------------|----------------------------------|
| regionale Einkaufsführer | einkaufsführer                   |
| Lebensmittel             | bio,Lebensmittel,vegan,weltladen |

## Image Preview
![Checkboxes in the search filters](https://user-images.githubusercontent.com/7106251/144588320-f6ac7faf-9a1d-4a8b-83a2-626597ff11e7.png)

![Checkboxes in the forms](https://user-images.githubusercontent.com/7106251/144588337-1714d6d4-ecfa-4fd0-9bdf-3f43c5f3f090.png)

## Technical Discussion
Issue [#760](https://github.com/kartevonmorgen/kartevonmorgen/issues/760)