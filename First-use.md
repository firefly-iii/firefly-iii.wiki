# First launch
When you launch Firefly, you'll be asked to login. Since you have no account, please register yourself.

# Registering
Enter an email address and set a password. Firefly will subsequently log you in. You should get an email as well, confirming your registration.

# Start from scratch
Once you have a new account, you'll need at least _one_ [asset account](Asset-accounts) to continue.

Create a new asset account by clicking "Start from scratch". _Only_ fill in the "Name". Leave the other values alone for now. Press "Store new asset account".

The list you see contains one account, the one you just made. Continue by creating your other asset accounts, if this applies to you. Most people also have a savings account. To create it, select ``Actions`` (on the right in the bar that says ``Asset accounts`` and click ``New asset account``.

# Create a new budget
Create a budget called "Groceries". This will contain transactions that are groceries, like food and household items. Click ``Budgets``, then ``Create new budget``. Fill in "Groceries" and press ``Store new budget``.

# Creating withdrawals
Create a new withdrawal to see if everything works. Go to ``Create new``, and click ``Withdrawal``. Fill in the fields as follows:

- Description: My first expense!
- Asset account: _Select one of your accounts_
- Expense account: Type the name of your nearest supermarket.
- Amount: € ($) 19.50
- Date: date of today. Leave as is.
- Budget: select "Groceries".
- Category: Enter "Daily groceries".

Press ``Store new withdrawal``.

# Validate
Go to the homepage / index. On the right, the withdrawal should be listed. The balance of the account should have dropped. The following pages should reflect your new withdrawal:

- **Budgets**, also when you select "Groceries";
- **Categories** when you select "Daily groceries";
- **Expense accounts** (under **Accounts**) should have a negative balance for the account you used in the form.
- **Reports**, in both the yearly, monthly and budget reports;

You should be able to find the relevant entries and the same withdrawal over and over again. This should help you verify that the system works and the withdrawal is reflected in various forms and fields.

# Continue into "the past"
First, remove the transaction you've made as a test. You can also delete the "Daily groceries"-category and the "Groceries"-budget but that is up to you.

To work in "the past", pick a day (last week, last month). Remember the date you picked. Start creating all withdrawals, deposits and transfers that have occurred since that date, up until today. You will end up with a full history of transactions for the past period. 

The balance(s) of your asset account(s) is probably wrong, because you started your new asset accounts at 0 instead of on a proper opening balance.

Go to **Accounts** > **Asset accounts** and read the balance for each account. For each account, apply the following sum:

> ActualBalance - FireflyBalance = **CorrectedBalance**

Example: Your actual balance is 375,20. Firefly reports a balance of 230,10:

> 375,20 - 230,10 = **145,10**

Another example: Your actual balance is 548,34. Firefly reports a balance of 891,50.

> 548,34 - 891,50 = **-343,16**

Edit the account using the pencil button. Take the date you've remember earlier and enter it in "opening balance date". Enter the result of the sum as the "opening balance". Firefly should now correctly reflect your account balance, and will continue to do so.

## Or continue into "the present"

First, delete the test withdrawal, if you did not already do so. Then, edit your asset accounts to reflect your most recent balance.

Remember the most recent transaction your bank statements show you. When you receive new statements (on paper) or when new ones appear on your bank's website, simply enter them. Firefly will reflect your balance accurately.

# Next steps..


Then, continue with [budgeting](https://github.com/JC5/firefly-iii/wiki/Budgeting), [saving money](https://github.com/JC5/firefly-iii/wiki/Saving-money), [big expenses](https://github.com/JC5/firefly-iii/wiki/Big-expenses), accounts (TODO), bills (TODO) or one of the other features (TODO).