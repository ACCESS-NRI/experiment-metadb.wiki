A PostgreSQL DB that stores the  variables associated with an experiment from [access-nri intake catalog](https://access-nri-intake-catalog.readthedocs.io/en/latest/). The DB is hosted on [NEON](https://neon.tech/) under the project name [variable_info](https://console.neon.tech/app/projects/yellow-violet-48279414). 

# Database Design
The DB contains three tables:
* **experiments**: it contains the experiments from the intake catalog. The columns are extracted using [metadata](https://access-nri-intake-catalog.readthedocs.io/en/latest/management/building.html#metadata-yaml-files) of an intake experiment. A mapped column named "variable" is added to join all the variables present in the experiment from the "variables" table.

* **variables**: it contains info of variables extracted from experiment intake.

* **expVars**: it is the many to many association table between "experiments" and "variables" table

# Script
A [script](https://github.com/ACCESS-NRI/experiment-metadb/tree/dev/variable_info) saves the experiment and variable info to the db. `model.py` contains the definition of all the tables. `save_exp_var.py` takes a experiment as input and extract its intake catalog. Itsaves the metadata of the experiment and maps the variable present in the experiment to the "variables" table. If no such variable is found in "variables" table it adds it to the table.

# Hasura APIs
To make the data available, it has been linked with the [Hasura](https://hasura.io/).
It can be accessed through graphql endpoint https://boss-thrush-10.hasura.app/v1/graphql using any graphql Explorer. One such explorer can be accessed [here](https://cloud.hasura.io/public/graphiql?endpoint=https%3A%2F%2Fboss-thrush-10.hasura.app%2Fv1%2Fgraphql)

Example queries:
- To get variable info and experiments the variable present in:
```
query Variables {
    variables(where: {name: {_ilike: variable_name}}) {
        id
        long_name
        name
        standard_name
        units
        expVars {
            experiment {
                name
                realm
                experiment_uuid
            }
        }
    }
}
```

- To get experiment details including variable present in it.
```
query Experiments {
    experiments(where: {name: {_ilike: "1deg_jra55_iaf_omip2_cycle6"}}) {
        contact
        created
        description
        email
        experiment_uuid
        frequency
        id
        keywords
        license
        long_description
        model
           variable {
                id
                long_name
                name
                units
            }
        }
    }     version
        expVars {
            variable {
                id
                long_name
                name
                units
            }
        }
    }
}

```

There are some restapi in case someone don't prefer working with graphqL explorer:
- To get details of all the experiments:
```
https://boss-thrush-10.hasura.app/api/rest/experiments 
```
- To get details of a specific experiment:
```
https://boss-thrush-10.hasura.app/api/rest/get-experiment-by-name?name=exp_name
 ```
- To get details of all the variables:
``` 
https://boss-thrush-10.hasura.app/api/rest/variables
```
- To get details of a specific variable:
```
https://boss-thrush-10.hasura.app/api/rest/get-variable-by-name?variableName=name_of_variable 

