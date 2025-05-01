Everything that is needed to describe the Raw Vault is defined in the configuration file src/main/xml/RawVault.xml.

```
<?xml version="1.0" encoding="UTF-8"?>
<!--
  Example XML configuration for the RawVault

  @schemaVersion - the schema version of this configuration file (current version is 3)
  @company - the name of the company for which the DWH is built
  -->
<raw_vault schema_version="3" company="ExampleCom" >
    <!--
      Information on the DWH system
      For a system different targets can be defined.
      -->
    <system>
       ...
    </system>
    <!--
      The business keys of the data vault

      They are named nat_keys here because they should be the natural keys used from the business.
      -->
    <nat_keys>
       ...
    </nat_keys>
    <!--
      Definition of the DB sources and all DV2 objects served from these DB sources
      -->
    <db_sources>
       ...
    </db_sources>
```

There are three sections in the file:

* system - describes the parameters of the DWH system, different targets can be defined
* nat_keys - describes the business keys of the DWH
* db_sources - describes all the DB sources used to fill the DWH and the Raw Vault artifacts generated from these DB sources

## Section system
In section system the parameters of the DWH system are defined.

Because a DWH system can have several target environments, like dev, test and prod, the parameters are defined for each target. At least one target must be defined.

```
        <!--
          Information on the DWH system
          For a system different targets can be defined.
          -->
        <system>
            <!--
              Information on a system target

              @name - name of the target (usually dev, test, prod)
              @server - hostname of the DB server
              @database - name of the Postgres database
              @schema - Name of the DV2 schema in the database
              @dbms - Name of the dbms (currently only postgresql)
              -->
            <target name="dev"
                    server="db"
                    database="DataVault"
                    schema="DATAVAULT"
                    dbms="postgresql">
                <!--
                  Information on all sources used for this target

                  The different data sources for the data warehouse are loaded into data source specific schemas
                  @name - name of the data source
                  @database - name of the database containing the data source specific schema
                  @schema - name of the data source specific schema
                  @dbms - name of the dbms (currently only postgresql)
                  -->
                <source name="opsys1"
                        database="DataVault"
                        schema="OPSYS1"
                        dbms="postgresql"/>
                <!--
                  Import directory on the DB server with exports from the data sources

                  This definition is used by /db_sources/file_import
                  -->
                <import_dir name="examplecom" dir="/opt/datavault/import"/>
            </target>
        </system>
 
```

For every target the following parameters are defined:
* @name - name of the target (usually dev, test, prod)
* @server - hostname of the DB server
* @database - name of the Postgres database
* @schema - Name of the DV2 schema in the database
* @dbms - Name of the dbms (currently only postgresql)
* source - the sources from which the data for the target is retrieved
* import_dir - the import directory on the DB server, where the exports from the sources can be found

For every source the following parameters are defined for the target:
* @name - name of the data source
* @database - name of the Postgres database containing the data source schema
* @schema - name of the schema containing the data of the data source
* @dbms - Name of the dbms (currently only postgresql)

for the import directory the following parameters are defined for the target:
* @name - name of the import directory for all data sources for this target
* @dir - directory on the DB server containing the load data for all data sources for this target

## Section nat_keys
In section nat_keys the Business Keys of the DWH are defined:
```
    <!--
      The business keys of the data vault

      They are named nat_keys here because they should be the natural keys used from the business.
      -->
    <nat_keys>
        <!--
          Every nat_key has an ID and a Name.
          The ID is referenced in this configuration.

          @id - ID of the Natural Key
          @name - Name of the Natural Key
          -->
        <nat_key id="customer" name="Customer"/>
        <nat_key id="product" name="Product"/>
        <nat_key id="order" name="Order"/>
    </nat_keys>
```

## Section db_sources

((to be continued))
