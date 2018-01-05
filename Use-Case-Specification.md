## **1. USE CASE : MAKE REGISTRATION (FOS_01)**

**1.1	 BRIEF DESCRIPTION**
* This use case is initiated by the user. This use case will enable the user to make the registration.

**1.2	 PRE-CONDITIONS**
* Not applicable

**1.3	 CHARACTERISTIC OF ACTIVATION**
* Actors demand

**1.4	 FLOW OF EVENTS**
> **1.4.1	Basic Flow**
> * User shall insert email, password and re-enter password to register and access the system
> * User shall click SUBMIT button to confirm the registration process (E1: Incomplete Details)
> * The system shall save the user’s registration
> * User can make registration at any page such as home page, product page, contact page, FAQ page

> **1.4.2	Alternative Flow**
> * Not Applicable

> **1.4.3	Exceptional Flow**
> **E-1 : Incomplete Details**
> * The system shall display an error message “Please complete your details”
> * User will click OK button
> * User will complete the details
> * User will click SUBMIT button
> * The system shall save the user’s registration.

**1.5	 POST-CONDITIONS**
* The user can log in
* The system will get the user’s information

**1.6	 RULE(S)**
* User must complete the registration form

**1.7	 CONSTRAINT(S)**
* The user can only use one email for one registration


## **2	USE CASE : LOG IN (FOS_02)**
**2.1	 BRIEF DESCRIPTION**
* This use case is initiated by the user. This use case will enable the user to log in

**2.2	 PRE-CONDITIONS**
* The user have to register before the user can log in

**2.3	 CHARACTERISTIC OF ACTIVATION**
 * Actors demand

**2.4	 FLOW OF EVENTS**
>  **2.4.1	Basic Flow**
> * User shall insert email and password to login the system (E1: Wrong password )(E2: Wrong Email) (A1:Admin Log In)
> * User click LOG IN button to access the home page, make order and manage cart of the system when user already log in
> * The system will display user email, cart and logout at the top of page once login
> * User can access the home page menu of the system (A2: Change Password)

> **2.4.2	Alternative Flow**
  **A1: Admin Log In**
> * Admin must log in by enter email and password at I’M ADMIN 
> * System will display INSERT RECORD and DISPLAY RECORD
> * Admin can manage product information
> * System will update the information has been made

**A2: Change Password**
> * User can change their password once login at the setting by clicking their email at the top the page
> * User must enter the new password and click CHANGE MY PASSWORD button


> **2.4.3	Exceptional Flow**
**E1 : Wrong Password**
> * The system shall display an error message “Wrong password”
> * User will enter the password again
**E2 : Wrong Email**
> * The system shall display an error message “Wrong email”
> * User will enter the email again

**2.5	 POST-CONDITIONS**
* The user can make order

**2.6	 RULE(S)**
* The user must register first before log in
* Email and password must be correct to proceed

**2.7	 CONSTRAINT(S)**
* The system will ask to wait for 15 seconds before user can enter the password again after 3 attempts

## **3  USE CASE : MAKE ORDER (FOS_03)**

**3.1	 BRIEF DESCRIPTION**
* This use case is initiated by the user. This use case will enable the user to make order.

**3.2	 PRE-CONDITIONS**
* The user must register and log in the system

**3.3	 CHARACTERISTIC OF ACTIVATION**
* Actors demand

**3.4	 FLOW OF EVENTS**
> **3.4.1	Basic Flow**
> * User shall click products to make order
> * The system will display the list of products
> * The system will display categories of products (berries, citrus fruits, drupes, melons, tropical fruits) 
> * User can click which one of the products category that they want by clicking the categories  
> * The system will display the item with images in that products category
> * User can choose the products by clicking the IMAGE or click ADD TO CART button 
> * The system will display the product image, summary, brief description, price  and BUY THIS PRODUCT NOW button
> * The system will save the item to cart
> * The system will automatically display product in your cart with the name of product, price, quantity and total price (A1: Continue Shopping) (A2: Buy this Product)
 


> **3.4.2	Alternative Flow**
**A1: Continue Shopping**
> * User can continue shopping or add on to their order by clicking CONTINUE SHOPPING button
> * System will back to the product page
**A2: Buy this Product**
> * User can make payment by clicking BUY THIS PRODUCT button
> * System will display payment page


> **3.4.3	Exceptional Flow**
> * Not applicable

**3.5	 POST-CONDITIONS**
* The system will save the order in ‘my cart’

**3.6	 RULE(S)**
* User must register and log in to make order

**3.7	 CONSTRAINT(S)**
* The system will save the order in ‘my cart’ within 1 seconds

## **4	USE CASE : MANAGE ORDER (FOS_04)**

**4.1	 BRIEF DESCRIPTION**
* This use case is initiated by the user. This use case will enable the user to view and update their cart

**4.2	 PRE-CONDITIONS**
* User must make order to view the cart

**4.3	 CHARACTERISTIC OF ACTIVATION**
* Actors demand

**4.4	 FLOW OF EVENTS**
> **4.4.1	Basic Flow** 
> * User click in my cart to view the product that they order 
> * The system will display cart
> * The system shall display the list of the name of product, quantity and price of current order  (A1: Add On) (A2: Make Payment)
> * The system shall display the total price 
> * The system will save the update order
> * User can click CONFIRM button to confirm the order and make payment
> * The system will proceed to payment


> **4.4.2	Alternative Flow**
**A1 : Add On**
> * User can add on a new order by clicking CONTINUE SHOPPING button
> * The system will display product page back
**A2 : Make Payment**
> * User can continue to make payment by clicking BUY THIS PRODUCT button
> * The system will display payment page


> **4.4.3	Exceptional Flow**
> * Not applicable

**4.5	 POST-CONDITIONS**
* User can make payment 
**4.6	 RULE(S)**
* User cannot change the order after clicking CONFIRM button 

**4.7	 CONSTRAINT(S)**
* The system will save the update order within 1 seconds.

## **5	USE CASE : MANAGE PRODUCT INFO (FOS_05)**

**5.1	 BRIEF DESCRIPTION**
* This use case is initiated by the admin. This use case will enable the admin to manage product information.

**5.2	 PRE-CONDITIONS**
* The admin have to log in
	
**5.3	 CHARACTERISTIC OF ACTIVATION**
* Actors demand

**5.4	 FLOW OF EVENTS**
> **5.4.1	Basic Flow**
> * Admin shall click I’M ADMIN button to login
> * Admin can manage product once login 
> * Admin can add, delete, update price, and update additional information (description and photo)  product or product category to the home page 
> * Admin can click button CONFIRM to confirm all the changes
> * The system will update and save the new changes


> **5.4.2	Alternative Flow**
> * Not Applicable

> **5.4.3	Exceptional Flow**
> * Not applicable

**5.5	 POST-CONDITIONS**
* Not applicable

**5.6	RULE(S)**
* The admin must click CONFIRM to every changes that have been made

**5.7	 CONSTRAINT(S)**
* The system will save and update the new changes