New article unter  https://github.com/kartevonmorgen/kartevonmorgen.ts/wiki/Customization#dropdowns

# This in archived

The key regions can be defined as CSV file. The search filters shows these regions as a Select dropdown that when a client click on the desired option, the map flies to the specified region

## File Directory
Please check [How to customize: structure directories](https://github.com/kartevonmorgen/kartevonmorgen.ts/wiki/How-to-customize:-structure-directories#dropdowns)
- `public/projects/${project}/dropdowns/regions.csv`

### Sample File for regions csv
[A sample file for the regions CSV](https://github.com/kartevonmorgen/kartevonmorgen.ts/blob/develop/public/projects/main/dropdowns/regions.csv)

#### CSV Preview
| label                                        | value     | headline | bold | underline | italic | fontSize |
|----------------------------------------------|-----------|----------|------|-----------|--------|----------|
| … Bitte Ortsnamen eingeben und Enter drücken |           |          |      |           |        |          |
| Baden-Württemberg:                           |           | true     |      |           |        |          |
| Stuttgart                                    | Stuttgart |          |      |           |        |          |
| Karlsruhe                                    | Karlsruhe |          |      |           |        |          |
| Freiburg                                     | Freiburg  |          |      |           |        |          |


#### Image Preview
![Regions Dropdown](https://user-images.githubusercontent.com/7106251/144585506-f33a6e84-ce50-4bff-bbcc-964a24084018.png)

## Technical Discussion
Issues: [#364](https://github.com/kartevonmorgen/kartevonmorgen/issues/364) and [#776](https://github.com/kartevonmorgen/kartevonmorgen/issues/776)