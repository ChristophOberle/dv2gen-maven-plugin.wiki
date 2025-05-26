This plugin uses many conventions for building the DV2 data warehouse. Using these conventions reduces the effort of describing the data warehouse.

### Only Postgres supported
The only database management system supported is Postgres. If you want to use dv2gen, use Postgres! Do not try to tweak it for an other dbms. The whole data warehouse is implemented in one Postgres DB.

### All data loads use CSV files
The interface to the data sources is CSV files. There are no other interfaces provided. If you want to use dv2gen, do not try to access the data sources through other interfaces. Or at least always generate a CSV file for the load data.

The CSV files do not use ``<CR>+<LF>`` at the line ends - what is standard on Windows. They use only ``<LF>`` as line ends - the Unix standard.

### All CSV files are loaded into data source specific schemas in the Postgres DB
The DWH software used (AutomateDV) expects the source data to be delivered as SQL tables. The CSV files are loaded into data source specific schemas in the DWH database.

### The data loading into the DWH is implemented as dbt processes
The processes to load the data from the data source specific schemas into the stage, the RawVault, the BusinessVault and the marts  is done through dbt commands.

### The DWH system is deployed as a Docker container
((to be done))The data warehouse system is deployed as a Docker container. The DWH processes are run inside the container.

At the moment you can run the DWH processes from the generated scripts at target/classes/DataVault/batch.

### The dbt project has a fixed model structure
The dbt models directory uses a structure like this:
* s01_psa_stage - the models used for publishing the PSA stage tables
* s02_raw_stage - the models used for publishing the raw stage tables
* s03_stage - the models used for publishing the stage tables
* s04_raw_vault - the models used to publish the RawVault objects
* s07_business_vault - the models used to publish the BusinessVault objects

Here is an example for the dbt_project.yml file :
```
name: dbtvault_Data_Warehouse
profile: dbtvault_Data_Warehouse
version: '5.3.0'
require-dbt-version: ['>=1.0.0', '<2.0.0']
config-version: 2

vars:
  # disable ghost records
  # ghost records are disabled, because the postgres implementation of ghost records in AutomateDV obviously generates wrong HASH_KEYs
  enable_ghost_records: false

analysis-paths:
  - analysis
clean-targets:
  - target
seed-paths:
  - seeds
macro-paths:
  - macros
model-paths:
  - models
test-paths:
  - tests
target-path: target

models:
  +on_schema_change: "fail"
  dbtvault_Data_Warehouse:
    s01_psa_stage:
      +schema: PSA
      tags:
        - 'psa'
      materialized: incremental
      +grants:
          select: ['dwh_admins']
      examplecom:
        tags:
          - 'psa_examplecom'
    s02_raw_stage:
      tags:
        - 'raw'
      materialized: view
      +grants:
          select: ['dwh_admins']
      examplecom:
        tags:
          - 'raw_examplecom'
    s03_stage:
      tags:
        - 'stage'
      enabled: true
      materialized: table
      +grants:
          select: ['dwh_admins']
    s04_raw_vault:
      tags:
        - 'raw_vault'
      materialized: incremental
      +grants:
          select: ['dwh_admins', 'dwh_users']
      hub:
        tags:
          - 'raw_hub'
      link:
        tags:
          - 'raw_link'
      sat:
        tags:
          - 'raw_sat'
      mas:
        tags:
          - 'raw_mas'
      xts:
        tags:
          - 'raw_xts'
      vlink:
        tags:
          - 'raw_vlink'
        materialized: view
      vsat:
        tags:
          - 'raw_vsat'
        materialized: view
      vmas:
        tags:
          - 'raw_vmas'
        materialized: view
      vxts:
        tags:
          - 'raw_vxts'
        materialized: view
    #s05_bv_raw_stage: # not yet used
    #  tags:
    #    - 'bv_raw'
    #  materialized: view
    #  +grants:
    #      select: ['dwh_admins']
    #s06_bv_stage: # not yet used
    #  tags:
    #    - 'bv_stage'
    #  enabled: true
    #  materialized: table
    #  +grants:
    #      select: ['dwh_admins']
    s07_business_vault:
      tags:
        - 'business_vault'
      materialized: incremental
      +grants:
          select: ['dwh_admins', 'dwh_users']
      as_of_date:
        tags:
          - 'as_of_date'
        materialized: table
      pit:
        tags:
          - 'pit'
        materialized: pit_incremental
        +grants:
            select: ['dwh_admins', 'dwh_users']

```

((to be continued))