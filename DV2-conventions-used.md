This plugin uses many conventions for building the DV2 data warehouse. Using these conventions reduces the effort of describing the data warehouse.

The data warehouse may have more than one data source. The load data from every data source will be read from CSV files in a data source specific data directory in the Docker environment. These CSV files will be loaded into a data source specific schema in the DB.

The DV2 data warehouse is defined as a dbt project with a specific model structure. Here is an example:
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

The models directory uses a structure like this:
* s01_psa_stage - the models used for publishing the PSA stage tables
* s02_raw_stage - the models used for publishing the raw stage tables
* s03_stage - the models used for publishing the stage tables
* s04_raw_vault - the models used to publish the RawVault objects
* s07_business_vault - the models used to publish the BusinessVault objects

((to be continued))