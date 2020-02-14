## If we were querying a database instead of working with an in-memory structure, would we use a significantly different algorithm to find the winners? If so, how would you expect that algorithm to differ in performance and why?

If we query a database, then we need to write SQL queries to get the result we wanted - to print the list of winners. The query would follow a combination of both the algorithms, where at some point it would sort the data and at some other point, it would find unique items. The biggest advantage of querying the database for such use cases is that not all the data needs to be present in the memory. Both the implementations require that the entire list should be in memory at the time of calculating the results. However, it is not possible to have the entire list in memory for large sizes. There is a strong possibility of these lists being large since there would be plenty of orders across all outlets in a month.

Hence, querying the database would be a much better solution than performing the calculations in memory. Consider the following database structure that can be used.

### Table - orders

This table is used to store the order data. It has the following columns.

* order_id
* email

### Table - toppings

This table is used to store the topping information. It has the following columns

* topping_id
* name

### Table - order_toppings

This is the mapping table for orders and toppings. Since there is a many-to-many relationship between orders and mappings, this table is needed. It holds two foreign keys _order_id_ and _topping_id_ It has the following columns:

* order_toppings_id
* order_id
* topping_id

### Query

We need a view/temporary table to hold the transformed data on which further operations can be performed. Note that this is better than running the subquery multiple times which might hamper performance.

**View**

```
create view intermediate as
SELECT *
FROM
    (SELECT 
        o.order_id, o.email, data.topping_list
    FROM
        orders o
    JOIN (SELECT 
        ot_final.order_id,
            GROUP_CONCAT(ot_final.name
                ORDER BY ot_final.name ASC
                SEPARATOR ',') AS topping_list
    FROM
        (SELECT 
        ot_ready.order_id, t.name
    FROM
        toppings t
    JOIN (SELECT 
        ot.order_id, ot.topping_id
    FROM
        order_toppings ot, (SELECT 
        order_toppings.order_id,
            COUNT(order_toppings.order_topping_id) AS order_count
    FROM
        order_toppings
    GROUP BY order_toppings.order_id
    HAVING order_count = 3) AS ot_filtered
    WHERE
        ot.order_id = ot_filtered.order_id) AS ot_ready ON (ot_ready.topping_id = t.topping_id)
    ORDER BY ot_ready.order_id , t.name) AS ot_final
    GROUP BY ot_final.order_id) AS data ON (data.order_id = o.order_id)) AS final
```

**Query**
```
select * from intermediate join (
select distinct topping_list, count(topping_list) as count from intermediate
group by topping_list
having count = 1
) as distinct_list
on intermediate.topping_list = distinct_list.topping_list
where intermediate.email is not null
```