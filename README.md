#Project Name : 

e-commerce-and-online-order-manegment-system

##The Online E-Commerce and Order Management System Is a Web Based Platform that enables customer to search products and manage shopping carts ,secure digital payment and track real order in real time

##Stakeholders

1.Customer

2.Product Owner

3.Store Admin

4.Development Team

5.Scrum Master

4.Payment GateWay Provide  

##User Story Creation

Us1|As a Customer,Iwant to search and filter products,so that i can easily find the product i need.|

Us2|As a Customer i want to add and remove items from my shopping cart,so that i can manage my order before checkout.|

Us3|As a Customer,i want to make sure online payment,so that i can complete my purchase safely.|

Us4|As a Customer,i want to track my order,so that i can know that current delivery status.|

Us5|As a admin,i want to add,edit and delete product listings,so that i can manage product catlog.|

Us6|As a store admin,i want to receive low stock alerts,so that i can restock product on time.|

Us7|As a customer,i want to give product rating and reviews ,so that i can share my shopping experience with others.|

Us8|As a customer,i want to request return and refund 7 days delivery,so that i can get a refund for defective product.|

##Acceptance Criteria(Given-When-Then)

###US1:Search and filter product

Given:A customer is on the homepage.
When:The customer enters a product name in the serach box.
Then:The system display matching products.

###US2:Shopping cart management

Given:A customer is viewing and available product.
When:The customer clicks the add to cart button.
Then:The product is added to a shopping cart and the cart count is updated.

###US3:Secure Online Payment

Given:A customer has added product to a cart.
When:The customer selected a payment method and complete the payment.
Then:The system confirm the order and generate and the order id.

###US4:Order Tracking:

Given:A customer has successfully placed an order.
When:The customer opens the my order page.
Then:The system display the current order status and expected delivery date.

###US5:Manage Product Listings:

Given:A store admin is logged into the admin dashboard.
When:The admin adds a new product with the valid details.
Then:The product is saved and displayed in the product catlog.

###US6:Low Stock Alert:

Given:A product has minimum stock limit of 5  units.
When:The product stock becomes less than 5 units.
Then:The system sends a low stock notification to the store admin

###US7:Product Rating And Reviews:

Given:A customer has purchased and received a product.
When:The customer submits a rating and review.
Then:The system saves and display the reviews.

###US8:Retain and Refund:

Given:A customer has received a product within a last 7 days.
When:The customer submits a valis request.
Then:The system register the return request and display its status.

###Definition of Ready(DoR)checklist

-Description is clear.

-Acceptance criteria are defined.

- Story is estimated.

-Dependencies are identified.

-Story is prioritized.

###7Definition of Done (DoD)

- Coding is completed.

- Code is reviewed.

- Unit testing is completed.

- Quality testing is passed.

- Documentation is updated.

-Feature is deployed to staging

