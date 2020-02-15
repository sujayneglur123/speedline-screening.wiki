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

### Transformations Required To Generate the View

1. Find the number of orders of the previous month which have exactly 3 toppings. This can be obtained by joining the **_order_toppings_** and **_orders_** table, grouping by _order_id_ and filtering the _order_id_ with a _count=3_
1. Join the result of the previous step with the **_order_toppings_** table to get the topping ids of the orders which appear exactly 3 times in the **_order_toppings_** table.
1. Join the result of the previous step with the **_toppings_** table to get the topping names.
1. Group the result of the previous step on _order_id_ and for each _order_id_ sort the _topping names_ and concatenate them as a string. At the end of this step, we have _order_id_ and the _topping names_ which are concatenated into a string.
1. Join the result of the previous step to the **_orders_** table to get the email associated with the order. So the final columns of the view are _order_id_, _email_, and _topping_.


**View**

```
create or replace view intermediate as
select o.order_id, o.email, orders_toppings_data.topping_names
from orders o
         join (
    select orders_with_topping_names.order_id, group_concat(t.name order by t.name separator ',') as topping_names
    from toppings t
             join (select ot.order_id, ot.topping_id
                   from order_toppings ot
                            join (
                       select ot.order_id, count(ot.order_id) as order_count
                       from orders o
                                join order_toppings ot on o.order_id = ot.order_id
                       where o.date >= DATE(now()) - interval 1 month
                       group by ot.order_id
                       having order_count = 3
                   ) last_month_three_topping_orders
                    on ot.order_id = last_month_three_topping_orders.order_id
    ) as orders_with_topping_names
    on t.topping_id = orders_with_topping_names.topping_id
    group by orders_with_topping_names.order_id
) as orders_toppings_data on o.order_id = orders_toppings_data.order_id;

```
### Steps to generate the result from the view

1. Get a list of distinct toppings from the view.
1. Group the distinct list and filter the toppings which have appeared exactly once.
1. Join this list with the view itself on the toppings column.
1. Filter the orders which have an email

**Query**
```
select intermediate.email, intermediate.toppings from intermediate join (
    select distinct toppings, count(toppings) as count from intermediate
group by toppings
having count = 1
    ) as distinct_toppings
on intermediate.toppings = distinct_toppings.toppings
where intermediate.email is not null
```