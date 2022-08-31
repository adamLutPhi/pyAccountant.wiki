*(this example is a continuation of the first tutorial , it 's your first time, press [here](https://github.com/adamwillisMastery/pyAccountant/wiki)
to go back to lesson 1)*

what can barnettInn's manager do , in this case?
First, they have to close the account for `Mr. Herbert`
(the only way to fully close the (Liability) account (credit Account) is to set to back to 0 
(while also setting what they owe from him, in their account, to 0 , as well) 


**In general:** to close any thing, you have to revert it back to it's stable `state of Nature`, i.e. back to 0

| Debit Account |Amount | Credit Account | Amount |
| ------------- |------ |------------- | --------- | 
| Dr Barnett's Inn |100 | cr **Herbert's Debt** | 100 |

Comment: closing Mr. Herbert's Debt


**code**

    # closing Herbert Debt: 

    barnettInn.debit(100)     # closing the account in barnett's Inn book
    herbertDebt.credit(100)   # his account goes back to 0, as well  [ as cr debitAccount(100) = -1 * 100]



**comment:** *unable to pay back, closing Mr. Herbert's Account*

Now that `herbertDebt` is closed, `barnettInn` haven't recieved their (100) yet

So to do that , they have 'somehow' to `Transfer the Burden` (Liability) to his pious friend, 
`Mr. pip` )

**Recall**, increasing a Debit account is by debiting it, 
increasing a Credit Account is by crediting it 
(just remember: like attracts like) - the opposite is also quite true 


| Debit Account |Amount | Credit Account | Amount |
| ------------- |------ |------------- | --------- | 
| Dr Pip's Debt |100 | cr **Barnett's Inn** | 100 |

Comment: transferring the debt to `Mr.pip`, by adding the unpaid Sum **(of 100)** to Mr. pip's Account 

**code**

    pipDebt.Dr(100)       #added Debt to Mr.Pip
    barnettInn.Cr(100)    #added Liability to Barnett IN

Now, owes Mr. pip ows BarnettInn   a 100 (& the latter is 
by this, the Transfer of Liability is over 
