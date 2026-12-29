## Macros
- Logic that needs to be defined once and referenced across other models.
- Think of python function.
- Instatiated by being wrapped in `jinja template`
-

## Models
- Diiferent data landing zones: `raw, staging, mart`. 
- Could be named anything based on company.

## Seed
- Static data are kept as mapping table/data in this folder
- Usually for small data


## Snapshot
- Record of all chnages; think `scd` models

## Test
- ### Singular test: Typically applied to one model/table
- ### Generic Test


```
When it comes to writing tests, the indentation that takes - is dependent on if that attribute is a member of a list of items or not.
For instance: In the case of models (tables), it is likely to be a list of other tables; Hence, the table name itself would take the hyphen, but the list's name (let's call it variable)  does not. Reference below

The idea is more structuring a yaml file. What needs to be indented, what needs to have hyphen. 
Three things: 
_A list's variable or parent name like `models`_
_The list items_
_The attributes of the list items as in columns(attribute) of table (list item).
```

![alt text](../../asset/dbt2.png)


## Analyses
- Could be for storing archived models

## Workflow of setup
- install database adapter : `pip install dbt-<database>`
- init project with name and specify profile directory or skip-setup : `dbt init <project-name> --skip-profile-setup`
