Supermarket Itemized Billing & Receipt System

1. Project Overview

The Supermarket Itemized Billing & Receipt System is a C-language project used to manage product inventory and generate customer bills. It calculates item totals, discounts, taxes, and the final payable amount.

2. Objectives

- Manage supermarket product inventory.
- Add multiple products to the shopping cart.
- Calculate item-wise prices.
- Apply discounts based on purchase amount.
- Calculate tax.
- Generate an itemized customer receipt.
- Update stock after successful checkout.

3. Technologies Used

- Programming Language: C
- Concepts: Structures, Arrays, Loops, Conditional Statements, Functions and String Handling.

4. Data Structures

Product Structure

- code – Product code
- name – Product name
- unitPrice – Price per unit
- stockQty – Available stock

CartItem Structure

- code – Product code
- name – Product name
- qty – Purchased quantity
- lineTotal – Total price of the item

5. Features

1. Display available products.
2. Add products to cart.
3. Check product availability.
4. Calculate subtotal.
5. Apply 5% discount above ₹500.
6. Apply 10% discount above ₹1,000.
7. Calculate 5% tax.
8. Generate customer receipt.
9. Confirm checkout and update stock.

6. Discount and Tax Calculation

- Subtotal = Sum of all item totals.
- Discount = Based on purchase amount.
- Tax = 5% of discounted amount.
- Final Bill = Subtotal - Discount + Tax.

7. How to Compile and Run

Compile the program:

gcc main.c -o supermarket

Run the program:

./supermarket

For Windows:

supermarket.exe

8. Sample Output

===== SUPERMARKET BILLING SYSTEM =====

1. Display Products
2. Add Item to Cart
3. Generate Bill
4. Exit

Subtotal      : Rs. 900.00
Discount      : Rs. 45.00
Tax (5%)      : Rs. 42.75
Final Payable : Rs. 897.75

Checkout successful!
Thank you for shopping!

9. Conclusion

This project demonstrates the use of C programming concepts to manage supermarket inventory and generate accurate customer bills. It provides a simple way to calculate discounts, taxes, and final payments while maintaining stock information.

10. Future Enhancements

- Add customer details.
- Store product information in files.
- Add more products dynamically.
- Generate printable receipts.
- Add an admin login system.
