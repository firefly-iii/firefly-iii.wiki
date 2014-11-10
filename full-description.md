# Full description

Firefly III is built on the following principles, and it has the following features.

Since Firefly III has been built on how _I_ manage my finances, please read this carefully so we match on how to do things.

## The general idea

After being a grownup for a while I noticed I was living from paycheck to paycheck and it kind of sucked. So I decided to clean house. First thing I did was simple: start living from the first day of the month until the last. This meant that I had to do a few things:

1. Get paid. _Immediately_ with no penny missing, I dropped this entire amount into my savings account.
2. That first month (I get paid on the 23rd) I had to stop spending money for a full week until the month was up. This was _hard_.
3. The money I had put in my savings account I had to put back on my checking account. So I moved it away on the 23rd, and moved it back on the 1st.
4. Then, I lived through the month. Up until the 23rd everything was going fine. I kept track of _all_ my expenses.
5. On the 23rd (the second time) I got paid again. Yay! Quickly move to step 1 and put all of that money on my savings account.
6. Finish the month. Preferably not in the red.
7. It was the first of the month again. Move the money to my checking account, and back to step one.

This procedure allowed me to program a very simple tool (the original Firefly) which held very simple things: transactions. Oh and some accounts to keep track of the money. But that was basically it. It showed me where my money went.

In those early, exciting days, all I did was live from the 1st to the 31st of the month. The rest followed. Read below!

## Accounts

There are three kinds of accounts:

* **Asset accounts**
  * Asset accounts hold your money. Your bank account is an asset account. Your savings account is an asset account. They would be called "Savings account" or "Checking account". These accounts can be created with an initial (negative) balance, which is useful since you won't be entering your entire financial history.
* **Expense accounts**
  * Expense accounts are stores, shops, online things, whatever. For example: "Target", "Thinkgeek" or wherever you get stuff.
* **Revenue accounts**
  * Revenue accounts are the places you get money from. Ie. "my mom", "my job" or "the gubberment".

This split is there because my Googling into accounting has learned me that you should split these up. Internally too, even accounts with the same name but different types are split up. For example, if you shop at the place you work at, you will have a revenue account called "Albert Heijn" from which your salary is drawn but _also_ an expense account called "Albert Heijn" where you pay your groceries.

## Transactions

A transaction is a very simple thing. Money moves from A to B. It doesn't matter if this is an expense, your salary or you moving money around: money moves from A to B.

``Savings account -> € 200 -> Checking account``

This is fine wen you transfer money from one account to another. But when you spend or earn money, where does it go? Where does it come from?

``Checking account -> € 15 -> Walmart (?)``

``Your boss? -> € 1000 -> You``

In accounting this is a problem. Money doesn't fall from the skies. It has to come from somewhere. It has to go somewhere. Money spent at Albert Heijn isn't lost. The Albert Heijn has it! Salary drawn from your boss doesn't appear out of thin air.. your boss lost that money (to you).

So in Firefly and most other systems this is called a "double-entry bookkeeping system". You get money and your boss loses it. You spend money and the Walmart earns it:

`` Your boss (-€1000) -> You (+€1000)``

``You (-€15) -> ``

## Budgets

## Categories

## Tags

## Piggy banks

## Recurring transactions

## Reports 