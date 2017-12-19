## **1. USE CASE : MAKE REGISTRATION (FOS_01)**

**1.1	 BRIEF DESCRIPTION**
* This use case is initiated by the user. This use case will enable the user to make the registration.

**1.2	 PRE-CONDITIONS**
* Not applicable

**1.3	 CHARACTERISTIC OF ACTIVATION**
* Actors demand

**1.4	 FLOW OF EVENTS**
> **1.4.1	Basic Flow**
> * User shall insert email, password and re-enter password to register and access the system.
> *  User shall click SUBMIT button to confirm the registration process. (E1: Incomplete Details)
> * The system shall save the user’s registration.

> **1.4.2	Alternative Flow**
> * Not Applicable.

> **1.4.3	Exceptional Flow**
> **E-1 : Wrong table number**
>  * The system shall display an error message “Please complete your details”
>   * User will click OK button
>   * User will complete the details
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
* This use case is initiated by the user. This use case will enable the user to log in.

**2.2	 PRE-CONDITIONS**
* The user have to register before the user can log in.

**2.3	 CHARACTERISTIC OF ACTIVATION**
 * Actors demand

**2.4	 FLOW OF EVENTS**
>  **2.4.1	Basic Flow**
> * User shall insert email and password to login the system (E1: Wrong password) (A1: Forget password)
> * User click LOG IN button to access the home page
> * User can access the home page menu of the system

> **2.4.2	Alternative Flow**
> **A1: Forget Password**
> * User will click FORGET PASSWORD to reset the password
> * The system will display question for user to answer 
> * User will answer the question
> * User will enter new password and re-enter new password again
> * User will log in again using new password

> **2.4.3	Exceptional Flow**
> **E1 : Wrong Password**
> * The system shall display an error message “Wrong password”
> * User will enter the password again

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
> * The system shall display the product catalog (strawberry, banana, grape, kiwi and apple) 
> * The system shall display search product
> * The system shall display sitemap(contact number, address, email)
> * The system shall display my cart 
> * User can search for the product by clicking SEARCH button 
> * The system will display the image of all product that the user search including price 
> * User can choose the product by clicking the IMAGE
> * The system will display the product image, description, price, quantity that user want and add to cart button 
> * User can choose the quantity that user want by clicking + or – button
> * User can select the product by clicking ADD TO CART button
> * The system will save the item to cart and display successful message, and will proceed to payment after user requested it (A1: Continue Shopping) (A2: View Cart)

> **3.4.2	Alternative Flow**
> **A1 : Continue Shopping**
> * User shall click CONTINUE SHOPPING button if user want to continue shopping
> * The system will display the home page back
> **A2 : View Cart**
> * User shall click VIEW CART button if user want to check their cart
> * The system will display ‘my cart’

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
> * User click my cart to view the product that they order 
> * The system will display ‘my cart’
> * The system shall display the list of the current order (A1: Remove) (A2: Add On)
> * The system shall display the total price 
> * The system will save the update order
> * User can click CONFIRM button to confirm the order and make payment
> * The system will proceed to payment

> **4.4.2	Alternative Flow**
> **A1 : Remove**
> * User can remove a product or all product from the current order by clicking REMOVE button
> * The system will remove the product from ‘my cart’
> **A2 : Add On**
> * User can add on a new order by clicking ADD ON button
> * The system will display home page

> **4.4.3	Exceptional Flow**
> * Not applicable

**4.5	 POST-CONDITIONS**
* User can make payment 
**4.6	 RULE(S)**
* User cannot change the order after clicking CONFIRM button 

**4.7	 CONSTRAINT(S)**
* The system will save the update order within 1 seconds.

## **5	USE CASE : MAKE PAYMENT (FOS_05)**

**5.1	 BRIEF DESCRIPTION**
* This use case is initiated by the user and admin. This use case will enable the user to make payment and admin will get the notification.

**5.2	 PRE-CONDITIONS**
* The user must make order and confirm the order

**5.3	 CHARACTERISTIC OF ACTIVATION**
* Actors demand

**5.4	 FLOW OF EVENTS**
> **5.4.1	Basic Flow**
> * The user must click CONFIRM button to confirm the order and make payment
> * The system will display payment form (billing, shipping, payment information)
> * The system will display the list and total price of order 
> * User will fill all the form (E1: Blank Form)
> * User can select the payment through credit card or debit card (E2: Invalid Visa Card Number)
> * User will click CONFIRM button to make payment 
> * The system shall display the total payment receipt paid by the user and user’s delivery information
> * The system will save the customer details in ‘customer data’
> * Admin will get the notification once user click submit button

> **5.4.2	Alternative Flow**
> * Not Applicable.

> **5.4.3	Exceptional Flow**
> **E1: Blank Form**
> * The system will display error message “incomplete form” if user do not complete the form especially the starred form
> * The user must fill up the blank form

> **E2: Invalid Visa Card Number**
> * The system will display error message “invalid visa card number” if user enter invalid visa card number
> * The user will re-enter their visa card number

**5.5	 POST-CONDITIONS**
* The system will save the customer details in ‘customer data’

**5.6	 RULE(S)**
* The user must complete the form and enter valid visa card number to make payment
* The user must click CONFIRM button to make payment

**5.7	 CONSTRAINT(S)**
* The system will save the customer details in ‘customer data’ within 1 seconds

## **6	USE CASE : MANAGE PRODUCT INFO (FOS_06)**

**6.1	 BRIEF DESCRIPTION**
* This use case is initiated by the admin. This use case will enable the admin to manage product information.

**6.2	 PRE-CONDITIONS**
* Not Applicable
	
**6.3	 CHARACTERISTIC OF ACTIVATION**
* Actors demand

**6.4	 FLOW OF EVENTS**
> **6.4.1	Basic Flow**
> * Admin can add product or product category to the home page 
> * Admin can delete the selected product or product category from the home page 
> * Admin can update price for the product or product category from the home page 
> * Admin can update the additional information (description and photo) to the home page
> * Admin can click button CONFIRM to confirm all the changes
> * The system will update the new changes

> **6.4.2	Alternative Flow**
> * Not Applicable.

> **6.4.3	Exceptional Flow**
> * Not applicable

**6.5	 POST-CONDITIONS**
* Not applicable

**6.6	RULE(S)**
* The admin must click CONFIRM to every changes that have been made

**6.7	 CONSTRAINT(S)**
* The system will save and update the new changes


test test test