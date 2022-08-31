Welcome to the pyAccountant wiki!

    "I would then take **a sheet of paper** & write across the top of it *in a neat hand* the  "Memorandum of pip's debts"
With **Barnett's Inn** & date it very carefully 

Pip write's in his Memorandum book the following  👍 


| Debit Account |Amount | Credit Account | Amount
| ------------- |------ |------------- | --------- | 
| Dr Pip's Debt |100 | cr **Barnett's Inn** | 100 |

Comment: an increase in pip's Debt, him owning a 100, belonging to the firm "Barnett's Inn", a lability account] (Account Payable,also A/c Payable)

Pip had to write down the entry above, in his books. 

- Pip's Debt is an expense for him i.e. he has to pay for it  ( in exchange of service rendered i.e. the liquor at 
Barnett's Inn), as the conservation law of energy states: something like "life adds & subtracts, whatever happens, it seems it's back to the middle, were all things fall down" 

MeanWhile Barnett's Inn is the Account Payable'
it is a liability on pip, it surely is , thus it's a Liability Account 
(Liability is an account of burden on the account owner, that sooner pr later pip has to pay back 
 )
timing: there are 2 types of a Liability : 
    
    Short-Term : within 1 year (this account belongs to, as it's of a `small sum`(i.e. for only paying off few beers )
    Long-Term Liability : returnable  with a period of more than 1 year 
    
    Liabilities normally come along with a `fee` (for carrying the liability)

it can be nicely coded like this: 
    
    pipDebt = DebitAccount("pip's Debt", 100)

    barnettInn = CreditAccount("Barnett's Inn", 100)

pip removes his debt, by paying it back, in full, to barnettInn, say for the same starting amount, 100 
pip pays off his amount 

**transaction:** 

    pipDebt.credit(100)      # paying # account is closed for Mr. pip & amount has been paid, in full) 
    barnettInn.debit(100)    # closing account for Mr. Pip (account is closed for mr pip, on barnettInn's end)

At it Herbert would also take a sheet of paper, and write across it with similar formalities, 
“Memorandum of Herbert's debts.”.

| Debit Account |Amount | Credit Account | Amount
| ------------- |------ |------------- | --------- | 
| Dr Herbert's Debt |100 | cr **Barnett's Inn** | 100 |

which is coded in this way: 

    # Adding a debt Account for Mr. Herbert

    herbertDebt = DebitAccount("Herbert's Debt", 100)

    barnettInn = CreditAccount("Barnett's Inn", 100)

the same formula, of incrementing an expense account for Mr. Herbert, along with incrementing the Liability Account `Barnett's Inn`
Say, now, Herbert, pip's friend, couldn't pay the Debt on time , & say Pip stepped in, to help a friend of his , what would pip do?


# References 

Great Expectations, Charles Dickens 