STEP 1. Creating Shipping Zone & Adding to Product:

One of the most important steps to capturing an order is determining the logistics of how you will ship your products. You need to answer questions like: Where will I ship? How much will I charge? Will it be a flat fee to place A etc...

For this example, we will have 3 shipping zones: United States, Mexico, Canada. We will be charging a flat rate (see below) for each zone. In order to set this up, you must navigate to the Shipping Tab within your dashboard and click Add Zone.

Now that you've added the shipping zones you wish to ship to, including price — no add these zones to your product. Each product can have different shipping zones, but for simplicity you shhould add all three zones to every product in the catalogue.

Add Zone to Product

Navigate to each individual product and click the enable zone button. This will enable a specific shipping option for the product. You can also add any extra shipping cost such as an amount for one order vs multiple orders.
This is an important step and must be completed before you can capture a checkout. As you will see further in this guide, the shipping option is needed for Chec to process and finalize an order. You also want to give customers a shipping price so they have a total amount due. In our checkout form, once the customer chooses their country – the shipping options available for that country will be presented.

Step 2. Add Checkout Button & Setup Route to Form

Next, add a checkout button to the cart modal where all your products are listed. Adding the button is pretty straight forward, but this button will have an onClick which will call a function with a few triggers - one of them is routing to your checkout form.

// *** CartModal.js *** <Button floated='left' size='big' color='blue' onClick={goToCheckout} > Checkout </Button> // *** CartModal.js *** const goToCheckout = e => { history.push(/checkout/${props.cart.id}) localStorage.setItem('cart-id', props.cart.id) props.setModalOpen(false) props.setCheckout(true) } 

React Router has a history object that you can use to 'push' the customer to the page of your choice. In our case, the checkout page. Next, add the cart_id to the URL. The cart_id is needed for important SDK helper function calls, so adding it the URL makes it easy to access in the next component.

Add the cart-id to local storage as a trigger for the private route. If there's no cart-id in local storage - you can't route to this page. props.setModalOpen(false) is the trigger to close the modal and props.setCheckout(true) is the trigger to NOT show the cart icon in the Nav (You want to hide the icon during checkout).

Setting up your Route

As previously mentioned, this is not a deep dive into React or React Router, but here's an overview on setting up some routes. First you need to install the proper dependencies:

// This package provides the core routing functionality for React Router npm install react-router - or - yarn add react-router // DOM bindings for React Router. npm install react-router-dom - or - yarn add react-router-dom 

In the index.js file you need to import the BrowserRouter:

// *** index.js *** import { BrowserRouter as Router } from "react-router-dom"; ReactDOM.render( <Router> <App /> </Router> ,document.getElementById('root')); 

Here you are wrapping the <Router> component around the <App /> component so everything in your <App /> component can access any routes you setup. All the routes for your app will be setup in the App /> component. If you take a look in the App.js you'll notice a Route import:

import { Route } from 'react-router-dom' 

This component will be used to render the <CheckoutContainer> component based on a few properties ...

// *** App.js *** <PrivateRoute component={CheckoutContainer} path={/checkout/:id} setCheckout={setCheckout} setModalOpen={setModalOpen} setReceipt={setReceipt} /> 

*** Note ** <PrivateRoute /> (check PrivateRoute.js) is a Higher Order Component create
tep 3. Create Checkout Form

Before you create your form, it's good to determine what data is needed in order to process an order. There are four main properties needed: Customer (name, email etc...), Shipping (address, country etc...), Payment (card info, payment gateway), Fulfillment (whatever shipping method was selected). Head over to the docs to get a better look at the final object you'll be sending to the Chec dashboard.

*** Note ** There's also Billing but it holds the same 'sub-properties' as Shipping - so for this example we have logic setup to only include Billing if the customer's billing address is different than their shipping.*

Each main property is an object which contains more properties 'sub-properties' of data that needs to be collected. Take a look!

customer: { firstname: 'Van', lastname: 'Williams', email: 'van.doe@example.com', }, shipping: { name: 'Van Williams', street: '123 Fake St', town_city: 'Nashville', county_state: 'TN', postal_zip_code: '94103', country: 'US', } 

We will be building our form using Semantic UI components instead of the standard <input /> element. It is essentially the same implementation except you will see extra properties specific to the custom component provided by Semantic UI. Let's look at each main property:

Customer

￼

// *** CheckoutForm.js *** <Form.Input fluid name="firstname" label='First Name' placeholder='John' /> <Form.Input fluid name='lastname' label='Last name' placeholder='Smith' /> <Form.Input fluid name='email' label='Email' placeholder='xyz@example.com' type='email' /> 

As you can see, the properties are the same like name, placeholder that you would use for a normal <input /> element.

Shipping

￼
Step 4. Handling Form Data/Validation/Errors

Typically speaking at this point you would need to apply some onChange events to each of your inputs and dropdowns. Then build a function that takes the input data and stores it into state. After that you would probable write an onSubmit function to grab all the data in state and finally do something with it. Within your onSubmit function is where you would handle errors and things of that nature.

Let's make your programming lives easier by using a third party library called React Hook Form. This is a form validation and form error handling library that makes the handling of data much easier. When configured properly you don't have to apply change handler functions to each input and manually program errors in the event field data is missing.

This is very important for UX (user experience) that the customer is informed visually if they left something blank or typed something incorrectly. We want to apply as much data validation as possible before sending data to be processed by Chec dashboard. When programming our onSubmitfunction we know the data coming in has been validated.

Let's add the dependency npm install react-hook-form or yarn add react-hook-form. Bring in a component and a hook from the library:

import { useForm, Controller } from 'react-hook-form' 

*** Note ** The power of this library is quite intense and this guide by no means explains this libarary in detail. You may find another library for validation better such as formik or yup. But this is a lightweight simple option for what we need to accomplish.*

In order to configure everything properly we need to wrap our input elements with the <Controller /> component from react-hook-form. We also will use a few helpful properties from within the useForm() hook:

const { register, handleSubmit, errors, control, reset } = useForm() 

These properties and how they work further explained

Let's take a look at some inputs to see how we configured them using react-hook-form:
 //*** CheckoutForm.js *** <Controller fluid id='customer' name="firstname" label='First Name' placeholder='John' control={control} as={Form.Input} rules={{ required: "Please enter Firstname" }} error={errors.firstname && errors.firstname.message} />
