In every iframe you can load a predefined set of tags, which is shown like categories
- as a dropdown in the search bar [364](https://github.com/kartevonmorgen/kartevonmorgen/issues/364) and [776](https://github.com/kartevonmorgen/kartevonmorgen/issues/776)
- as a checkbox-list below the search-field (in the filter area) [68](https://github.com/kartevonmorgen/kartevonmorgen.ts/issues/68)
- as a dropdown in the tags field while editing
- as a checkbox-list above the tagfield while editing [760](https://github.com/kartevonmorgen/kartevonmorgen/issues/760)

These csv-files need to be on the frontend domain under the path like public/dropdowns/main/categories.csv ( in diskussion [364](https://github.com/kartevonmorgen/kartevonmorgen/issues/364#issuecomment-979065633) )

If you just have a static file, you can plase the csv to the server just by ftp-upload.
But if you have many csv-files from all your clients, which they should be able to update it frequently, then the best way of placing the csv file under your domain is by [installing Syncthing on your server](https://github.com/kartevonmorgen/kartevonmorgen/issues/804). This tool can syncronize any local folder to your server. And if you select a local Nextcloud-folder, you can share the access to the folder, or their subfolders, to your clients, so they can edit their csv files autonomously any time, and it gets updated, as long as your computer with the syncthing installed is running.
