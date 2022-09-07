# Welcome to the pyAccountant wiki!
**A Breath from Mr. Charles Dickens**
![Charles Dickens](https://www.historic-uk.com/wp-content/uploads/2017/05/life-of-charles-dickens.jpg)
Credit: CopyRight: all image credits goes to [Historic-Uk](https://www.historic-uk.com/CultureUK/Charles-Dickens/) , All Rights Reserved 

## Quick Tutorial 

"I would then take **a sheet of paper** & write across the top of it *in a neat hand* the  **"Memorandum of pip's debts"**
With **Barnett's Inn** & date it very carefully 

**Note:** in this Demo, Assume the role of Proprietor `Barnett Inn's` is Assumed 

Pip write's in his Memorandum book the following  👍 


| Debit Account |Amount | Credit Account | Amount
| ------------- |------ |------------- | --------- | 
| Dr Pip's Debt |100 | cr **serviceRendered** | 100 |

**Comment:** an increase in pip's Debt, owning a 100 shillings, to "Barnett Inn's", as `serviceRendered` a `Revenue` to their capital 

**code**
       # this transaction awaiting  implementation of static debit, credit functions
       ~pipDebt.debit(100)~ Reason :   still early (a bit )
       ~serviceRendered.credit(100)~ 

       # the following works
       pipDebt = AccountReceivable("Pip's Debt","Pip", 100) [+100] (to Balance Sheet) [Dr ]
       serviceRendered = RevenueAccount("Service Rendered",100)  [+100] (to SOCI report ) [Cr]

       print("Being writing Mr. pip's Debt, for service Rendered, by 100 Shillings")

Barnett Inn's Write down the above, twice, in 2 books:
(1) Accounts Receivable [Debit Account book]
(2) Service Rendered [Credit Account book]

so does Pip, he had to write down the entry above, in his books, as well  

- Pip's Debt is an expense for him i.e. he has to pay for it  ( in exchange of service rendered i.e. the liquor at 
Barnett's Inn), as the conservation law of energy states: something like "life adds & subtracts, whatever happens, it seems it's back to the middle, were all things fall down" 

Meanwhile, Barnett's Inn is the Account Payable'
it is a liability on pip, it surely is , thus it's a Liability Account 
(Liability is an account of burden on the account owner, that sooner pr later pip has to pay back 
 )
timing: it's a good time to mention that **there are 2 types of a Liability** : 
    
    **Short-Term:** within 1 year (this account belongs to, as it's of a `small sum`(i.e. for only paying off few beers )
    **Long-Term Liability:** returnable  with a period of more than 1 year 
    
    Liabilities normally come along with a `fee` (for carrying the liability)

It can be nicely coded like this: 

**code**

    pipDebt = DebitAccount("pip's Debt", 100)

    barnettInn = CreditAccount("Barnett's Inn", 100)

    cashBarnettInn = DebitAccount("Cash", 100) # [+100] used instead of  Cash [as `cashBarnettInn`] # [+100] #up by 100 [+100] #  Dr barnettInn 100
    pipDebt.total = decrement(pipDebt.total, 100) [-100] <Closed> # down by 100 [-100]  # Cr pipDebt 100 # [-100]

Pip can remove his debt, by paying it back, in full, to `barnettInn`, say for the **same starting amount, 100** 

pip pays off his amount, as follows: 

| Debit Account |Amount | Credit Account | Amount
| ------------- |------ |------------- | --------- | 
| Dr Barnett Inn's |100 | cr **pip's Debt ** | 100 |

**Comment:** Mr. Pip paying off his debt, in full


**code**

    pipDebt.credit(100)      # paying # account is closed for Mr. pip & amount has been paid, in full) 
    barnettInn.debit(100)    # closing account for Mr. Pip (account is closed for mr pip, on barnettInn's end)

## 3 Hurbert's Debt as a `BadDebt`

At it Herbert would also take a sheet of paper, and write across it with similar formalities, 
“Memorandum of Herbert's debts.”.


| Debit Account |Amount | Credit Account | Amount
| ------------- |------ |------------- | --------- | 
| Dr AccountRecievable *(Herbert's Debt)* |100 | cr Service Rendered *(Revenue)* | 100 |

which is coded in this way: 

**code**

    # Adding a debt Account for Mr. Herbert


    ~herbertDebt = DebitAccount("Herbert's Debt", 100)~

    ~barnettInn = CreditAccount("Barnett's Inn", 100)~

    #Initialize accounts, by  Adding a debt Account (Expense) for Mr. Herbert
    herbertDebt = AccountRecievable("Herbert's Debt","Herbert", 100) #dr   [+100]
    serviceRendered = RevenueAccount("Service Rendered", 100) #cr    [+100]

    print("Comment: being payment on Service rendered, on Account ")

the same formula, of incrementing an expense account, for Mr. Herbert, along with incrementing the Liability Account for `Barnett's Inn`
Say, now, `Herbert`, pip's friend, couldn't pay off his Debt on time ,&  Pip had to step in, to help a friend of his, what would pip do?

In the next Tutorial, we go  into the [Transfer of Liability](Transfer of Liability)

# References 

Dickens, Charles. Great Expectations. Wordsworth Editions, 1992.
