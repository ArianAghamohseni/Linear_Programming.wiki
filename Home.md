
![image](https://github.com/ArianAghamohseni/Linear_Programming/assets/97909214/4bc20ab2-dec1-4407-8d0b-8664e358779f)



Description:

- We need to fulfill the demand in each period, assuming that it is necessary.

- There are a total of 18 variables: 12 variables for producing a specific product using a machine in a particular period, and 6 variables representing the quantity of each product stored at the end of each season.

- In this problem, we assume that both machines can produce all three products.

- The objective function takes into account the revenue generated from selling the products and the potential cost of storing them. We do not consider labor and machine costs since they are not mentioned in the problem.

- Each product, except for the machine, requires a certain amount of labor in each period.

- We assume that there is a demand for each product in every period. After fulfilling the demand for a product a period, any remaining products are stored in a warehouse with a specific capacity. The storage cost for each product is provided below.

- To simplify matters, we assume that the price of a product sold from the warehouse in the next period remains the same as the previous period.







In this exercise, we consider 2 scenarios:

1 - In the first case, we assume that a product should not be stored in the warehouse in the second period. For this, we consider a large number of storage costs for all three products at the end of the second period

2 - In the second case, we assume that whatever is left in the warehouse at the end of the season will be sold in the third hypothetical period at the same price as the second period, and we assume that the third period has no demand limit.



Sensitivity Analysis on Worker Constraints :


- It can be seen that if we reduce the number of workers in the second period until it reaches zero, in the first period it will be produced and stored in the warehouse to meet the demand in the second period.

- If this amount is also reduced for the first period, the demand for the first period will not be satisfied and we do not have a product in the warehouse that can satisfy the demand; So one of the constraints is not satisfied and the problem is unsolvable.



Sensitivity Analysis on Machine Constraints :



- In this case, it can be seen that each machine produces less time for a product and also has more time capacity, it produces all the products in each period.

- The advantage can be changed by changing the random data fixed at the beginning


- But by reducing the times, it can be seen that the amount of production of products is divided between two machines according to the time required for the product and the optimal mode is allocated.

- If in the first period, this time is less than a certain amount, the demand is not met and the problem cannot be solved!