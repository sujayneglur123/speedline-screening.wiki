## Did you identify any bugs in these proposed implementations?

Two bugs were identified - one in each of the proposed implementations. The following are the identified bugs.

### Scenario 1: The last topping combination in the sorted order is unique - ("Chilly", "Oregano", "Tomatoes"). Bug in the first implementation.

`{ email: "email@example.com", toppings: ["Beef", "Chicken", "Tomatoes"] },`

`{ email: "example@gmail.com", toppings: ["Chicken", "Oregano"] },`

`{ email: "", toppings: ["Chicken", "Parmesan", "Tomatoes"] },`

`{ email: "jane@gmail.com", toppings: [] },`

`{ email: "doe@gmail.com", toppings: ["Beef", "Chicken", "Hummus"] },`

`{ email: "john@gmail.com", toppings: ["Beef"] },`

`{ email: "", toppings: ["Chicken", "Parmesan", "Tomatoes"] },`

`{ email: "smith@gmail.com", toppings: ["Beef", "Chicken", "Hummus"] }`

`{email:"andrew@gmail.com", toppings:["Chilly", "Oregano", "Tomatoes"]},`

