### The account opening balance is inconsistent.

If you have ever set an opening balance for your asset account before version 3.5.1, and you have subsequently added a transaction to that account _before_ the date of the opening balance, the edit-screen of that account will be inconsistent.

Consider these transactions on account "Main account":

* Groceries on 12 sep 2015 (10.12)
* **Account opening balance on 18 sep 2015 (112.00)**
* Coffee on 121sep 2015 (5.00)

If your installation of Firefly shows 0.00 as the opening balance (or simply an empty field) instead of 112.00 you will need a fix which I will write down at this spot very soon.

If you have not used Firefly before version 3.5.1 this bug will not affect you.