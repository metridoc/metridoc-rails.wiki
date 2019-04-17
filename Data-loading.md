Once you have created a new data model and defined its data source loading configuration, you are ready to begin loading data into MetriDoc.

### Requirements
* A data model with resources generated
* A definition for the data model's import data source

### Steps

1. First, confirm that data source files are in place at the location and filename defined in the data_source directory's YML configs.
#### Example

```bash
$ ls -la /tmp/lunch/
total 16
drwxr-xr-x   4 kate  wheel  128 Apr 17 14:31 .
drwxrwxrwt  16 root  wheel  512 Apr 17 14:34 ..
-rw-r--r--@  1 kate  wheel  235 Apr 17 14:37 beverages.csv
-rw-r--r--@  1 kate  wheel  302 Apr 17 14:42 entrees.csv
```

2. Run the import rake task like so:
```bash
$ bundle exec rake import -c $MODELNAME
```
Where $MODELNAME is the name of the base model for the data source.

#### Example

```bash
$ bundle exec rake import -c lunch
2019-04-17 16:00:13 -0400 - Started executing step [/metridoc-rails/config/data_sources/lunch/01_beverages.yml]
2019-04-17 16:00:13 -0400 - Starting to import beverages.csv
2019-04-17 16:00:13 -0400 - Imported 10 records.
2019-04-17 16:00:13 -0400 - Finished importing beverages.csv.
2019-04-17 16:00:13 -0400 - Ended executing step [/metridoc-rails/config/data_sources/lunch/01_beverages.yml]
2019-04-17 16:00:13 -0400 - Started executing step [/metridoc-rails/config/data_sources/lunch/02_entrees.yml]
2019-04-17 16:00:13 -0400 - Starting to import entrees.csv
2019-04-17 16:00:13 -0400 - Imported 10 records.
2019-04-17 16:00:13 -0400 - Finished importing entrees.csv.
2019-04-17 16:00:13 -0400 - Ended executing step [/metridoc-rails/config/data_sources/lunch/02_entrees.yml]
```
4. Preview your data in the MetriDoc database or front-end.

[[images/beverages_populated.png]]
***
[[images/entrees_populated.png]]



Blog
About
