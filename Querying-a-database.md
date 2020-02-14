## If we were querying a database instead of working with an in-memory structure, would we use a significantly different algorithm to find the winners? If so, how would you expect that algorithm to differ in performance and why?

If we query a database, then we need to write SQL queries to get the result we wanted - to print the list of winners. The query would follow a combination of both the algorithms, where at some point it would sort the data and at some other point, it would find unique items. The biggest advantage of querying the database for such use cases is that not all the data needs to be present in the memory. Both the implementations require that the entire list should be in memory at the time of calculating the results. However, it is not possible to have the entire list in memory for large sizes. There is a strong possibility of these lists being large since there would be plenty of orders across all outlets in a month.

Hence, querying the database would be a much better solution than performing the calculations in memory. Consider the following database structure that can be used.

