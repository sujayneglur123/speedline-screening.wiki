## Did you identify any bugs in these proposed implementations?

Two bugs were identified - one in each of the proposed implementations. The following are the identified bugs.

### Scenario: The last topping combination in the sorted order is unique - ("Chilly", "Oregano", "Tomatoes"). Bug in the first implementation.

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

The emails "email@example.com" and "andrew@gmail.com" should be printed. This is a bug in the first implementation where the email "andrew@gmail.com" is not printed. It happens because the first implementation sorts the topping combinations and then compares each item in the sorted list with its previous one. This means that if the current topping combination is unique it will be detected in the next iteration. So, if the last topping combination in the sorted list, it will be detected in the next iteration which does not happen because the loop exits.