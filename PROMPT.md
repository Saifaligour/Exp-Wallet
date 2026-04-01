Vault Balance Logic (Improved Specification)
The Main Vault is the primary source of all funds.
Any amount added is always credited to the Main Vault balance.
Initial State
When ₹1000 is added to the Main Vault:
Main Vault Total Balance = ₹1000
Main Vault Available Balance = ₹1000
All Child Vaults start with:
Balance = ₹0
Fund Transfer
When transferring ₹300 from Main Vault to a Child Vault (e.g., Home Expenses):
Main Vault Total Balance = ₹1000 (unchanged)
Main Vault Available Balance = ₹700
Child Vault (Home Expenses) Balance = ₹300
Spending Rules
Spending from a Child Vault reduces its balance:
If ₹200 is spent from Home Expenses:
Child Vault Balance = ₹100
The Main Vault Total Balance remains unchanged, but available balance reflects transfers.
Minimum Balance / Insufficient Funds Rule
If a Child Vault does not have enough balance to spend:
The system must prompt the user to transfer funds from the Main Vault first
Direct spending without sufficient balance in the Child Vault is not allowed
Key Principles
Main Vault = source of truth for total funds
Child Vaults = allocated budgets
Spending is only allowed from Child Vaults (not directly from Main Vault, unless explicitly designed)