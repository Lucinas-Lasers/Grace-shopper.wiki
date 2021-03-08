Created/Update Store for Cart

-Created a fetch(getcartinfo) cart action:type/creator/thunk and state that goes to the order/userid api. (Thanks Yoshie!) Cart is retrieved based on userId and loads order info and product info

-Created a addtocart action:type/creator/thunk  that goes to the put orderId api. If item is new to Cart, this dispatch is run. Adds item to products array in cart. put orderId api route was edited*

--Created a updatetocart action:type/creator/thunk and that goes to the put orderId api. If item is already to Cart, this dispatch is run. Updates quantity in the products array in cart. put orderId api route was edited*

--If user is logged in, getcartinfo is run on every page. If user is not logged in, nothing happens. Had to use componentdidmount and componentdidupdate to do this. Would love for this to be refactored if anyone knows a more efficient method.

-Added association in db index model for order and product order tables.


------------------------------------------------------------------------------------------------------------------------------------------------------
Checkout:

Connected cart to redux 

Load redux onto the local state of cart component

Redid some of the variable names to hook into our server data.

Upon rendering page, cart information is loaded into the component.

Can increase, decrease items currently in cart.(Diego and Shawn, thank you!! I am interesting in whoever thought of the handleChange function in picking your brain)

Can enter item number into form of cart.

Price is automatically updated.

Submit Button does not work yet.- Maybe new action/thunk needs to be created to update server from open order to fufilled, generate new order id for customer.