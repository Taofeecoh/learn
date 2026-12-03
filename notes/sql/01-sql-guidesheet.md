# SQL DIARY

- Subquery
- CTE
- Window functions


## window functions
- `rank()`
    -
Assigns positions to each category of a field based on another field partition.

- find the 1st or 2nd most performing products by total spend within a product category
- find the top 2 earning employees across several departments
```sql
SELECT 
    field1, field2,
    RANK() OVER (
        PARTITION BY field_to_groupBy
        ORDER BY field_like_timestamp_orDate, another_field_likeId
        ) AS field_rank
FROM tableName
```

However, if there is a tie, it doesn't do sequential ordering. Two ties of the same rank for instance `1st and 1st` will automatically ignore the the `2nd` rank and move to the `3rd`. In the list above, if two products have the same total within the same category, `rank()` gives them both `1st` and assign `3rd` to the next performing product.

- `dense_rank()`:
    -
Does the same as `rank()` but manages ties more gracefully. It gives the same position to ties and continues to next number in the sequence.

```sql
SELECT 
    field1, field2,
    DENSE_RANK() OVER (
        -- PARTITION BY field_to_groupBy | we don't always need to partition
        ORDER BY field_like_timestamp_orDate, another_field_likeId
        ) AS field_rank
FROM tableName
```

- `row_number()`
    -
This ignores the rule of ties. Rather, it strictly follows the a sequential order to assign ranks to field categories.

```sql
SELECT 
    field1, field2,
    ROW_NUMBER() OVER (
        PARTITION BY field_to_groupBy
        ORDER BY field_like_timestamp_orDate, another_field_likeId
        ) AS field_rank
FROM tableName
```

