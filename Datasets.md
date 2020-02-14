These are the solutions to the questions.

## Describe some data sets that you would use to test any proposed implementation and its accuracy

To test the accuracy of the proposed implementation I have performed some automated testing using Jest and following are my test datasets: 

### Scenario 1: Exactly 1 unique combination of toppings.

`{ email: email@example.com, toppings: ["Beef", "Chicken", "Tomatoes"] },`

`{email:"", toppings:["Chilly", "Oregano", "Tomatoes"]},` 

`{ email: "example@gmail.com", toppings: ["Chicken", "Oregano"] },`

`{ email: "", toppings: ["Chicken", "Parmesan", "Tomatoes"] },`

`{ email: "jane@gmail.com", toppings: [] },`

`{ email: "doe@gmail.com", toppings: ["Beef", "Chicken", "Hummus"] },`

`{ email: "john@gmail.com", toppings: ["Beef"] },`

`{ email: "", toppings: ["Chicken", "Parmesan", "Tomatoes"] },`

`{ email: "smith@gmail.com", toppings: ["Beef", "Chicken", "Hummus"] }`

`{email:"andrew@gmail.com", toppings:["Chilly", "Oregano", "Tomatoes"]},`

### Expected Result

The email "email1@example.com" is printed. Both the algorithms print the correct results for this test case.
***
### Scenario 2: Multiple Winners because of multiple unique topping combinations.

`{ email: "email@example.com", toppings: ["Beef", "Chicken", "Tomatoes"] },`

`{ email: "example@gmail.com", toppings: ["Chicken", "Oregano"] },`

`{ email: "", toppings: ["Chicken", "Parmesan", "Tomatoes"] },`

`{ email: "jane@gmail.com", toppings: [] },`

`{ email: "doe@gmail.com", toppings: ["Beef", "Chicken", "Hummus"] },`

`{ email: "john@gmail.com", toppings: ["Beef"] },`

`{ email: "", toppings: ["Chicken", "Parmesan", "Tomatoes"] },`

`{ email: "smith@gmail.com", toppings: ["Beef", "Chicken", "Hummus"] },`

`{ email: "john@gmail.com", toppings: ["Beef", "Oregano", "Tomatoes"] }`

### Expected Result
The emails "email1@example.com" and "john@gmail.com" is printed. Both the algorithms print the correct results for this test case.
***

### Scenario 3: The topping combination has appeared before but without an email address - ("Chilly", "Oregano", "Tomatoes"). Bug in the second implementation.

`{ email: "email@example.com", toppings: ["Beef", "Chicken", "Tomatoes"] },`

`{email:"", toppings:["Chilly", "Oregano", "Tomatoes"]},`

`{ email: "example@gmail.com", toppings: ["Chicken", "Oregano"] },`

`{ email: "", toppings: ["Chicken", "Parmesan", "Tomatoes"] },`

`{ email: "jane@gmail.com", toppings: [] },`

`{ email: "doe@gmail.com", toppings: ["Beef", "Chicken", "Hummus"] },`

`{ email: "john@gmail.com", toppings: ["Beef"] },`

`{ email: "", toppings: ["Chicken", "Parmesan", "Tomatoes"] },`

`{ email: "smith@gmail.com", toppings: ["Beef", "Chicken", "Hummus"] }`

`{email:"andrew@gmail.com", toppings:["Chilly", "Oregano", "Tomatoes"]},`

### Expected Result

The email "email@example.com" should be printed. The first implementation gives the correct result. However, this is a bug in the second implementation which also prints "andrew@gmail.com". It happens because the second implementation simultaneously checks for a particular combination and the email. If an email is not present for a particular combination it is never recorded by the second implementation. Since the first implementation sorts the combinations first and then compares, this situation does not arise.
***

### Scenario 4: The last topping combination in the sorted order is unique - ("Chilly", "Oregano", "Tomatoes"). Bug in the first implementation.

`{ email: "email@example.com", toppings: ["Beef", "Chicken", "Tomatoes"] },`

`{ email: "example@gmail.com", toppings: ["Chicken", "Oregano"] },`

`{ email: "", toppings: ["Chicken", "Parmesan", "Tomatoes"] },`

`{ email: "jane@gmail.com", toppings: [] },`

`{ email: "doe@gmail.com", toppings: ["Beef", "Chicken", "Hummus"] },`

`{ email: "john@gmail.com", toppings: ["Beef"] },`

`{ email: "", toppings: ["Chicken", "Parmesan", "Tomatoes"] },`

`{ email: "smith@gmail.com", toppings: ["Beef", "Chicken", "Hummus"] }`

`{email:"andrew@gmail.com", toppings:["Chilly", "Oregano", "Tomatoes"]},`

### Expected Result

The emails "email@example.com" and "andrew@gmail.com" should be printed. The second implementation handles this situation since it uses a map that stores combinations as the keys. However, this is a bug in the first implementation where the email "andrew@gmail.com" is not printed. This happens because the first implementation sorts the topping combinations and then compares each item in the sorted list with its previous one. This means that if the current topping combination is unique it will be detected in the next iteration. So, if the last topping combination in the sorted list, it will be detected in the next iteration which does not happen because the loop exits.
***

### Scenario 5: No unique topping combinations.
`{ email: "example@gmail.com", toppings: ["Chicken", "Oregano"] },`

`{ email: "", toppings: ["Chicken", "Parmesan", "Tomatoes"] },`

`{ email: "jane@gmail.com", toppings: [] },`

`{ email: "doe@gmail.com", toppings: ["Beef", "Chicken", "Hummus"] },`

`{ email: "john@gmail.com", toppings: ["Beef"] },`

`{ email: "", toppings: ["Chicken", "Parmesan", "Tomatoes"] },`

`{ email: "smith@gmail.com", toppings: ["Beef", "Chicken", "Hummus"] }`

### Expected Result

No emails are printed. Both the algorithms print the correct results for this test case.
***
### Scenario 6: There is a unique topping combination but email is not present.

`{ email: "", toppings: ["Beef", "Chicken", "Tomatoes"] },`

`{ email: "example@gmail.com", toppings: ["Chicken", "Oregano"] },`

`{ email: "", toppings: ["Chicken", "Parmesan", "Tomatoes"] },`

`{ email: "jane@gmail.com", toppings: [] },`

`{ email: "doe@gmail.com", toppings: ["Beef", "Chicken", "Hummus"] },`

`{ email: "john@gmail.com", toppings: ["Beef"] },`

`{ email: "", toppings: ["Chicken", "Parmesan", "Tomatoes"] },`

`{ email: "smith@gmail.com", toppings: ["Beef", "Chicken", "Hummus"] }`

### Expected Result

No emails are printed. Both the algorithms print the correct results for this test case.