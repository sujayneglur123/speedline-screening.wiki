## Once any small bugs are fixed, will either of these approaches give us the output we're looking for?

Yes once the bugs are fixed, these implementations will give us the correct results. 

## First Implementation Fix

```
function printWinners1Fixed(inputArray) {
  // Perform a QuickSort on the array. We provide an anonymous function to do the comparisons.
  inputArray.sort((a, b) => {
    // Convert each toppings array to a string and do a string comparison
    return a.toppings.toString().localeCompare(b.toppings.toString());
  });
  let previousEmail = "";
  let previousToppingsAsString = "";
  let previousToppingCount = 0;
  let numberOfSimilarOrders = 0;
  // Iterate through the array, with "order" being each item in the array.
  inputArray.map(order => {
    let toppingsAsString = order.toppings.toString();
    if (toppingsAsString === previousToppingsAsString) {
      numberOfSimilarOrders++;
    } else {
      if (
        numberOfSimilarOrders === 1 &&
        previousToppingCount === 3 &&
        previousEmail !== ""
      ) {
        // Print out the email.
        console.log(previousEmail);
      }
      previousToppingsAsString = toppingsAsString;
      previousEmail = order.email;
      previousToppingCount = order.toppings.length;
      numberOfSimilarOrders = 1;
    }
  });

  /**
   * The fix of the bug.
   * This will check if the final order is unique
   */

  if (numberOfSimilarOrders === 1 && previousToppingCount === 3 &&previousEmail !== "") {
    // Print out the email.
    console.log(previousEmail);
  }
}
```
***
### Second Implementation Fix

```
function printWinners2Fixed(inputArray) {
  let hashTable = new Map();
  // Iterate through the array, with "order" being each item in the array.
  inputArray.map(order => {
    /**
     * The fix of the bug.
     * The condition to check the email is removed as the first step is to only find the combinations.
     */
    if (order.toppings.length === 3) {
      let toppingsAsString = order.toppings.toString();
      let matchingValue = hashTable.get(toppingsAsString);
      if (matchingValue) {
        // This key was already in the hash table.
        // matchingValue is a reference to the object in the hash table.
        matchingValue.duplicate = true;
      } else {
        // Insert into the hash table, using the toppings as the key and an object containing the email as the value.
        hashTable.set(toppingsAsString, {
          email: order.email,
          duplicate: false
        });
      }
    }
  });
  // Iterate through the values in the hash table, with "value" being each value.
  hashTable.forEach(value => {
    /**
     * The fix of the bug.
     * Check the email here after the combinations are found.
     */
    if (!value.duplicate && value.email) {
      // Print out the email.
      console.log(value.email);
    }
  });
}

```