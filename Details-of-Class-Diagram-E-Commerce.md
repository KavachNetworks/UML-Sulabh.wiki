                                         **Welcome To E-Commerce Site**

This Page contains a brief details of all modals used in Class Diagram Of E-Commerce :

Total Number of Modals = 23

1. **User Modal**

*  This Modal will Contain Details of all Users that are connected with our E-Commerce site.
*  Information like User name , email , password, status, registered date ,  activation key etc. 
*    This modal will use to verify login of users, users registered can create, update , delete post and comments.

2. **Admin Modal**

*  This Modal will contain Details of Admin user for our E-Commerce site.
*  Admin are also User and need to be registered in User Modal.
*  Admin Can Perform various administrative actions like update Catalog, update and delete  User etc.

3. **Customer Modal**

*   This Model Will contain Details of all users that are Customers of our E-Commerce site.
*   It includes Id, Customer name, email, phone , address etc.
*   Customer can register, login, update profile ,find product etc.

4. **Product Modal**

*   This Model Will contain Details of all the Products For our E-Commerce .
*   It includes Product Name , Id, description , quantity, image, etc.
*   It will Perform Function like update_price(), restock(), get Details of Product, display Product  etc.

5. **Category Modal**

*   This Model Will contain Details of Product in form of their Categories so that customer can find products easily.
*   It will Perform functions like add product ,get product , remove product , find product, etc.

6.  **Post Modal**

*    All the details of each posts will be stored in this modal i.e. post of every user on various products are stored 
     here.
*    one user can add more than one Post.

7. **Comment Modal**

*   All the details of Comments done by users on each post is stored with user id and post id also.
*   one user can add more than one comment.

8. **Order Modal**

*   This Modal will store information of all orders done by customer along with customer id and order id.
*   It will store information such as total price , list of ordered products, shipping information,payment method , 
    order status, etc.
*   It will perform functions like place order , cancel order , etc.

9. **Selected Product  Modal**

*   This Modal will contain details of products that are selected or added by user by user for purchase.
*   It will includes quantity selected and selling price of product.
*   It has function of updating quantity also.

10. **Shopping Cart**

*   This Modal will contains all the product that have been selected by customer and ready for ordering.
*   It will contain information such as customer id , product id, total quantity, date when product  added, list of 
    product etc.
*   It will perform functions like add , update , delete cart items , empty , checkout, get total price, etc.

11. **Address Modal**
      
*   It will store address information of customer such as street , city, state , country , zip code, etc.   

12. **Shipment Modal**

*   It will Store shipment information such as shipment , address, type, shipped Date , shipment tracking, etc.
*   It will perform function get shipment tracking, shipped or not , shipment price, shipment type , etc.

13. **Session Modal**

*   It will contain all the session information with department name of users login.
*   The function of this modal is to get user along with department name.

14. **Department Modal**

*   It will contain information of all the departments of our E-Commerce site such as department id , department name 
    description.
*   It will perform function such as get categories in our department.

15. **Catalog Modal**
*   It will store a catalog of Product along with their categories.
*   This Modal  will use to display the product and category on our E-Commerce web page .
      
16. **Card Modal**

*  This Modal will contains card details of customers such as card type , card name , card number , card status , 
   expiry date , etc.

17. **Order_status**

*    This contains enumeration literals which has distinct values for order_status such as New, Hold, delivered , 
     shipped , etc.

18. **Sub_Category**

* The Sub_category modal will store all the subcategories details , sub_category id , sub_category name, description , list of products.
* The function will be to add product ,get product , remove product , find product, etc.

19. **Product_Specification**

* This Modal will store the specifications of all the products such as color , size, weight, brand_names etc.

20. **Warranty**

* This modal will store the warranty details of the Products.

21. **Availability** 

* This Modal will store the availability of that product in particular area.

22. **Review**

* This modal will store the the review i.e rating of the product given by customers, users.

23. **Image**

* This modal will store the information of images of the product such as image name , image etc.

**Meta Classes**

Meta Class are also used which defines the behavior of certain classes and their instances.For example- user_meta defines behavior of user modal and their instances , customer model defines behavior of customer modal and their instances, etc.


**Aggregation between:**
 *   Product Modal - Shopping Cart Modal

**Composition Between :**
*    User Modal - Session Modal
*    Department Modal - Session Modal
*    Category Modal - Department Modal
*    Product Modal - Category Modal 
*    Shopping Cart Modal - Customer Modal
*    Order Modal - Customer Model
*    Shipment Modal - Order Modal



       


