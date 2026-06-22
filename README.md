USER MANUAL: PROJECT TESTING GUIDE

1. DATABASE SETUP

* Run all queries from the SQL script in the exact order written.
* Ensure data is inserted into users, categories, suppliers, and sales (requires at least 2 days of sales data for the forecast feature).
* Admin credentials are located inside the SQL script.
* Change the server name in the connection string in the code and your own server's name.

2. ACCOUNTS & LOGIN

* Sign Up: Run the app, click "Create an Account" on the login form, fill details, and submit to create a Sales Agent account.
* Admin Role: Log in with the script credentials for full access to all features.
* Sales Agent Role: Log in to access only the POS system for placing orders.

3. DASHBOARD FEATURES (ADMIN)

POS (Top-Left Button)

* Add Items: Select a product from the dropdown, set the quantity, and click "Add to Cart" (repeat as needed). Alternatively, use a product barcode.
* Clear Cart: Removes all items from the current cart.
* Checkout: Click "Generate Checkout". A QR code and message box will appear. Click "Yes" for successful payment (generates an invoice report) or "No" if it fails.

Inventory (Below POS Button)

* Manage: Enter product name, category, supplier, price, and quantity to Add, Update, or Delete items.
* Search: Use the right-hand search bar to find products by name.

Forecast (Below Inventory Button)

* View: Displays past revenue in a left table and a right line graph.
* Predict: Click "Generate Forecast" to predict the next 30 days of revenue using linear regression. This updates the graph/table and saves the data.
* Reset: Click "Reload Data" to return to past revenue views.

Sales History (Below Forecast Button)

* View: The top table shows overall sales; the bottom table shows specific details. Click a row in the top table to see its details below.
* Refresh Data: Click the left refresh data button to pull the latest database data.

4. LOGOUT

* Click "Secure Logout" at the bottom-left of the dashboard to safely close the application.
