
# NoSQL Mongodb

## Setup and configuration

Details
- location
- who has access
- how to get access

## Accessing the DB

### Download

API endpoints and how to access them

### Upload

How is the information updated?

# SQL - Postgres
A db contains information about variables present in a experiments. It has three tables:
- experiments: contains info about experiments
- variables: info about variables
- expVars: many-to-many mapping between experiments and variables

## Setup and configuration

Details
- location: graphqL endpoint https://boss-thrush-10.hasura.app/v1/graphql
- who has access: APIs are open for everyone, to change configuration: login to hasura cloud with credentials in bitwarden

## Accessing the DB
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
```
### Download

API endpoints and how to access them

### Upload

How is the information updated?