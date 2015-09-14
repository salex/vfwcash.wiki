Welcome to the VFWcash wiki!

## Using GnuCash for fund-based account.

If you download GnuCash and create a `New File`, it will create a set of default accounts that follow the [Accounting Equation](https://en.wikipedia.org/wiki/Accounting_equation). The root folders are:

* Assets
* Equity
* Expenses
* Income
* Liability

GnuCash is a full-fledged double entry accounting system, like Quickbooks, but you can use it for just managing Current Assets (Checking and Savings), like Quicken.

Each root account will have children, or sub-accounts. A new file for **Assets** would contain:

* Assets
  * Current Assets
    * Cash in Wallet
    * Checking Account
    * Savings Account

To use fund-bashed accounting, all you need to do is one name change and add sub-accounts to each current asset:

* Assets
  * Current Assets
    * Cash
      * Register
      * Bank
      * Change
    * Checking Account
      * General
      * Relief
      * Dues
      * Reserve
      * Temporary
    * Savings Account
      * CD
      * Exchange Bank

Your funds are defined by the children of **Checking Account**. You do not add transactions to the checking account, but to the fund accounts. GunCash has the ability to open up sub accounts. That will display all transactions for the children in one register. That gives you a running balance on the checking account, regardless of what fund the transaction was entered in.

You can modify any of the account names to suit you needs. All VFWCash needs to know is the account name for the `Checking Account` and `Savings Account`. Your funds are then defined as the children of those accounts. I suggest just keeping the default name, except for **Cash in Wallet** and change that to **Cash**!

I generally enter most transactions in the General fund and add Splits to other funds. An exception would be if you write a check out of another account and want the number displayed in that fund. But you can also just do a transfer in the General Fund in one or two transactions.

```
Date       Num    Desc                Account      Increase        Decrease 
8/30/2915  2034   Bob SMITH VIN       General      200.00
                  Transfer            Relief                       200.00
                  Food                Charity      200.00
                  Check               General                      200.00
```

Your preference, manage check numbers if all funds, or transfer funds. Regardless of how you enter data, it must balance, then the split register will display where the money came from and where it went.

Again, do not enter transactions in the Checking Account. There is a option in GnuCash to make Checking Account a `placeholder` that prevents you from entering in that account, but there was something I didn't like about that.
