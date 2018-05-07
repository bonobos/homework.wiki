# Background
Your mission is to create a webpage that displays a list of e-commerce products. We expect it will take 3-4 hours to build this but you have multiple days to submit your solution. The reason we do homeworks is so that people can code in their natural environment where they are comfortable. This way we can rely less on in-person coding during an interview.

# Guidelines
Before starting the homework we recommend reading it in its entirety so that you have a broad understanding of what you're building. You can use any languages, databases and tools you want.
Submit your application on Github with a README file with build instructions, an explanation of the approach you took, and how you could potentially improve it in the future.

## Goal #1: Load the product and inventory data into a database
- Create a database for the data in [products.csv](https://github.com/bonobos/homework/blob/master/inventory_data/products.csv) and [inventory.csv](https://github.com/bonobos/homework/blob/master/inventory_data/inventory.csv)
  - [products.csv](https://github.com/bonobos/homework/blob/master/inventory_data/products.csv) contains a list of products and [inventory.csv](https://github.com/bonobos/homework/blob/master/inventory_data/inventory.csv) lists the inventory count for those products in various sizes and styles
- Load the data into a database

## Goal #2: Make an HTTP API to search the data
Create an HTTP API to search the data you loaded into the database in Goal #1 by product name.
- The response should include product and inventory data for **one** matched product.
  - When an empty search term is provided, no results should be returned
  - When the term matches a product's name exactly, return that product
    - Searching for "washed chinos" would return the "washed chinos" product for example
  - When there is no exact match on the product name, the closest product name should be returned
    - Searching for "washed chimps" would return the "washed chinos" product for example
    - Searching for "wish" would return the "washed chinos" product for example
    - Do not use any external libraries to accomplish this functionality
- The response should be in JSON
- Add tests to verify the HTTP API works as expected

## Goal #3: Make a webpage that displays the data

Create a webpage that allows a user to search for a certain term. You should then call the HTTP API you made for Goal #2 and display the returned product information including its associated inventory information.