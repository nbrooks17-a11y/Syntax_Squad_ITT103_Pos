Authors: Kasim Williams and Najay Brooks
Date Created: April 4, 2026
Course: ITT103
GitHub URL:


Purpose: This program is a Point of Sale (POS) System developed for the Best Buy Retail Store. It allows cashiers to process customer purchases through a menu-driven interface. This system manages a product catalog, handles the shopping cart, calculates totals with taxes and discounts, accepts payments, and prints receipts. 

How to run:
1. Ensure Python 3 is installed on your computer.
2. Open a terminal or command prompt in the folder containing the file.
3. Run the program with the name: python syntax_squad_ITT103.py
4. The POS menu will appear on the screen
5. Use the on-screen menu (options 1-7) to operate the system.

Program Features
. Product catalog with 12 items (name, price, stock quantity)
. Add items to the cart with stock validation
. Remove items from cart (stock is restored automatically)
. View cart with itemised list and running subtotal
. Checkout with:
    * 10% sales tax applied after any discount
    * 5% discount automatically applied when subtotal exceeds $5,000
    * Payment validation; the cashier cannot enter less than the total due
    * Change calculation
. Formatted receipt printed after every successful transaction
. Low-stock alerts when any product falls below 5 units
. Multiple transactions are supported in a single session
. Full input validation throughout (non-numeric and out-of-range inputs handled)

Assumptions and Limitations
. All prices are in Jamaican Dollars (JMD)
. Tax rate is fixed at 10% and discount rate at 5%, which are defined as constants
. Discount threshold is $5,000 JMD (can be adjusted in the constants section)
. Stock quantities reset each time the program is restarted (no file storage)
. Items are removed from the cart entirely because partial quantity removal is not supported
. The system is designed for single-cashier use (no multi-user/network support)
. No transaction history is stored
. No database integration
. No barcode scanning functionality
