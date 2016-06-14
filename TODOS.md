List of requirements and their current perceived status. These issues should be added and updated in waffle.
KEY: 
--completed  
??in progress/should check on this  
no mark: not started/status unknown  
 
UNAUTHENTICATED
Checkout  
	--Purchase items from cart  
	--Specify shipping address and email address  
	-- Receive confirmation email  
	-- Receive notification emails upon order shipping, then order delivery  

AUTHENTICATED USERS  
--Logout  
Account management  
	--View past order list  
	?? View order detail
		??Current order status  
		??Items with quantity and subtotal  
		??Link to the original product detail page  
		??Date/time order was created  
Product reviews  
	?? Leave a review (with text and a 5-star rating) for a product --> need to limit to logged in users  

ADMIN USERS  
Product management  
	--Create and edit products with name, description, price and one or more photos  
	??Create categories for items, each item can have multiple categories  
	--Manage the availability of a product. If a product is no longer available, users will not see it while browsing, but they can view the product detail page if they've ordered it previously or have a direct link. On that product detail page, it should say "Currently Unavailable"  
	??Add/remove categories from items  

Order management  
	--View a list of all orders  
	--Filter orders by status (Created, Processing, Cancelled, Completed)  
	--Change the status of the order (Created -> Processing, Processing -> Cancelled || Completed)  
	--View details of a specific order  

User management  
	--Promote other user accounts to have admin status  
	--Delete a user  
	??Trigger password reset for users (if user can log in—with old password, they are prompted for a new pw)  


DATA VALIDATIONS  
Products  
	?? Must belong to at least one category  
	?? If there is no photo, there must be a placeholder photo used  

Users  
	?? Users email must be unique  

Order  
	?? Orders must belong to a user OR guest session (authenticated vs unauthenticated)  
	?? If a user completes an order, that order should keep the price of the item at the time when they checked out even if the price of the product later changes  


*****Make sure every member of the team codes out at least five automated tests.  
*****You should set yourselves up with a continuous integration tool such as Codeship or Travis. Utilize Code Climate for automatic feedback on improvements to your code. And though optional, we recommend you configure with Coveralls using node-coveralls to publish how much of your application is covered by your specs. Include badges (e.g. a Code Climate badge) on your Github's README.  