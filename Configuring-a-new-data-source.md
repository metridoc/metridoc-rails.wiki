Once you have [created a new data type and generated its models and resources](Creating-a-new-data-type), you will need to configure the data source information.  For the example below, we are using CSV inputs as the example.

Each data source's config is defined in a series of YML files.  The required global YML file defines behaviors for the entire data source, and alphanumerically-sorted additional YML files, one per table defined in the model, add configuration information specific to each table's data source.

### Available data source types (adapters)

* CSV
* MSsql
* XML

### Steps

1. Create the `data_source` directory in the application's config directory:

```bash
$ mkdir config/data_sources/$MODELNAME
```

Where $MODELNAME matches the name of the newly-created model.

#### Example

```bash
$ mkdir config/data_sources/lunch
```

2. Create and populate the YML files.

#### Example

```bash
$ touch config/data_sources/lunch/global.yml
$ touch config/data_sources/lunch/01_beverages.yml
$ touch config/data_sources/lunch/02_entrees.yml
```

#### File contents

##### config/data_sources/lunch/global.yml

```yml
---
target_adapter:   'csv'
import_folder:    '/tmp/lunch'
```

Where `target_adapter` defines the source type for the data source, and `import_folder` defines the absolute file path where files containing import data extracted from the data source for loading will be placed on the host filesystem.

##### config/data_sources/lunch/01_beverages.yml

```yml
load_sequence:         1
target_model:          "Lunch::Beverage"
target_adapter:        "csv"
truncate_before_load:  "yes"
file_name:             "beverages.csv"
```

##### config/data_sources/lunch/02_entrees.yml

```yml
load_sequence:         2
target_model:          "Lunch::Entree"
target_adapter:        "csv"
truncate_before_load:  "yes"
file_name:             "entrees.csv"
```
Where `load_sequence` is an integer value for the order in which this table loads during import (defaults to alphnumeric sorting by filename if this is not defined), `target_model` is the model derived from the model's base that the data source is populating, `target_adapter` is the data source type for the table, `truncate_before_load` determines whether data import is additive or records-unaware, and `file_name` is the name and extension of the file to be imported in the import folder.
