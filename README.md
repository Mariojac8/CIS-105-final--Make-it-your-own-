# CIS-105-final--Make-it-your-own-

This program tracks customer orders and inventory for a coffee shop. It calculates order totals, applies loyalty discounts and sales tax, prints receipts, and shows which products need to be reordered. It also allows orders to be searched by customer name.

How to Run

Download order_tracker.py.

Open the file in a Python IDE.

Run the program.

Bugs I Found and Fixed

The loyalty discount was adding money instead of subtracting it. I changed the addition sign to a subtraction sign.

The average order amount was incorrect because the program was dividing by the wrong number of orders. I removed the minus one.

The program crashed because the word address was misspelled. I corrected the spelling.

The low stock report skipped the last item in the inventory. I fixed the loop so that every product was checked.

What I Changed
I created functions to calculate individual order totals and the grand total. I also changed some variable names to make the program easier to understand.

I added a function called find_orders(customer) that returns a list of orders matching a customer's full or partial name. I tested the search feature using Ava's name.
