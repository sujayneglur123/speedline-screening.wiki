## What are some advantages or disadvantages of these approaches?

### First Implementation

Time Complexity: _O(n* log n)_

The first implementation sorts the topping combinations and then iterates through the sorted list to find the unique combinations. This approach works and is one of the brute force approaches to the solutions. However, the major disadvantage of this approach is the sorting. Sorting is slow and consumes plenty of memory. Since the data includes all the orders across all the outlets for a month, the list will likely be very large and sorting the list would need memory and slow down the process. 

So, the first approach will give the correct solution but it is computationally expensive. The _O(n* log n)_ complexity is the sorting complexity after which another pass is made over the entire list to print the results. So, if there are _n_ elements in the list, the algorithm traverses _2n_ elements to find the solution.

### Second Implementation

Time Complexity: _O(n)_

The second implementation is efficient than the first implementation in terms of speed and memory. Since the second algorithm does not sort the list it is more efficient than the first. The second implementation uses a map to store the topping combinations as keys which it uses to determine if a combination is a duplicate. For every new combination, it enters it into the map and if the same combination is encountered again it sets the duplicate to true. So in the end, the map only has distinct combinations with each combination marked as appearing only once or more than once. For example,

List Size: **_n_**

Number of distinct combinations: **_d_**

Number of combinations that appear only once: **_k_**

At the end of the first pass, the map will contain **_d_** elements with **_k_** elements appearing exactly once in the list of size **_n_** and **_(d-k)_** elements appearing more than once.

In the second pass the implementation filters out the **_k_** elements and prints only those which have the email. So, the second implementation is better than the first one.

