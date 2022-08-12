New article unter https://github.com/kartevonmorgen/kartevonmorgen.ts/wiki/Customization#dropdowns
# This in archived

When the search input is empty, the dropdown displays a set of important tags and categories based on its CSV file. This predefined list of categories (prominent tags) is customizable. Each iframe / URL can redirect to a different set by just changing the URL from  `/m/main?` to  `/m/${project}?` 
Example: https://new.kartevonmorgen.org/m/main?c=50,10&z=7.00 to https://new.kartevonmorgen.org/m/edu?c=50,10&z=7.00


## File Directory
Please check [How to customize: structure directories](https://github.com/kartevonmorgen/kartevonmorgen.ts/wiki/How-to-customize:-structure-directories#dropdowns)

- Categories: `public/projects/${project}/dropdowns/categories.csv`
- Regions: `public/projects/${project}/dropdowns/regions.csv`

### Sample File for category CSV
[A sample file for the categories CSV](https://github.com/kartevonmorgen/kartevonmorgen.ts/blob/develop/public/projects/main/dropdowns/categories.csv)

#### CSV Preview
| label                                   | value                                              | headline | bold | underline | italic | fontSize | icon |
|-----------------------------------------|----------------------------------------------------|----------|------|-----------|--------|----------|------|
| Aktion der Woche                        |                                                    | true     |      |           |        |          |      |
| regionale Einkaufsführer                | einkaufsführer                                     |          |      |           |        |          |      |
| Kleidung & secondhand (fairfashion)     | fair fairfashion Kleidung secondhand futurefashion |          |      |           |        |          |      |
| Beispiele zur erweiterten Suche         |                                                    | true     |      |           |        |          |      |
| #Fridays – filtern nur nach Stichworten | #Fridays                                           |          |      |           |        |          |      |


#### Image Preview
![Categories Dropdown](https://user-images.githubusercontent.com/7106251/144573959-e4c15655-3b93-4131-ac78-bc2315205c44.png)

## Technical Discussion
Issues: [#364](https://github.com/kartevonmorgen/kartevonmorgen/issues/364) and [#776](https://github.com/kartevonmorgen/kartevonmorgen/issues/776)