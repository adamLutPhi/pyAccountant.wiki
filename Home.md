# Welcome to the pyAccountant wiki!
**A Breath from Mr. Charles Dickens**
![charles Dickens](https://www.historic-uk.com/wp-content/uploads/2017/05/life-of-charles-dickens.jpg)
Credit: all image credits goes to [historic-Uk](https://www.historic-uk.com/CultureUK/Charles-Dickens/) , All Rights Preserved 

## Quick Tutorial 

"I would then take **a sheet of paper** & write across the top of it *in a neat hand* the  **"Memorandum of pip's debts"**
With **Barnett's Inn** & date it very carefully 

Pip write's in his Memorandum book the following  👍 


| Debit Account |Amount | Credit Account | Amount
| ------------- |------ |------------- | --------- | 
| Dr Pip's Debt |100 | cr **Barnett's Inn** | 100 |

**Comment:** an increase in pip's Debt, him owning a 100, belonging to the firm "Barnett's Inn", a lability account] (Account Payable, also A/c Payable)

**code**

       pipDebt.debit(100)
       barnettInn.credit(100)


Pip had to write down the entry above, in his books. 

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

Pip can remove his debt, by paying it back, in full, to `barnettInn`, say for the **same starting amount, 100** 

pip pays off his amount, as follows: 

| Debit Account |Amount | Credit Account | Amount
| ------------- |------ |------------- | --------- | 
| Dr Barnett Inn's |100 | cr **pip's Debt ** | 100 |

**Comment:** Mr. Pip paying off his debt, in full


**code**

    pipDebt.credit(100)      # paying # account is closed for Mr. pip & amount has been paid, in full) 
    barnettInn.debit(100)    # closing account for Mr. Pip (account is closed for mr pip, on barnettInn's end)

At it Herbert would also take a sheet of paper, and write across it with similar formalities, 
“Memorandum of Herbert's debts.”.

| Debit Account |Amount | Credit Account | Amount
| ------------- |------ |------------- | --------- | 
| Dr Herbert's Debt |100 | cr **Barnett's Inn** | 100 |

which is coded in this way: 

**code**

    # Adding a debt Account for Mr. Herbert


    herbertDebt = DebitAccount("Herbert's Debt", 100)

    barnettInn = CreditAccount("Barnett's Inn", 100)

the same formula, of incrementing an expense account, for Mr. Herbert, along with incrementing the Liability Account for `Barnett's Inn`
Say, now, `Herbert`, pip's friend, couldn't pay off his Debt on time ,&  Pip had to step in, to help a friend of his, what would pip do?

To go to the next Tutorial head to [Transfer of Liability](Transfer of Liability)

# References 

Dickens, Charles. Great Expectations. Wordsworth Editions, 1992.
