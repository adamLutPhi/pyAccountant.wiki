*(this example is a continuation of the first tutorial , it 's your first time, press [here](https://github.com/adamwillisMastery/pyAccountant/wiki)
to go back to lesson 1)*

what can barnettInn's manager do , in this case?
First, they have to close the account for `Mr. Herbert`
(the only way to fully close the (Liability) account (credit Account) is to set to back to 0 
(while also setting what they owe from him, in their account, to 0 , as well) 


**In general:** to close any thing, you have to revert Herbert's Debt `herbertDebt` to it's stable `state of Nature`, i.e. back to 0

| Debit Account |Amount | Credit Account | Amount |
| ------------- |------ |------------- | --------- | 
| Dr ExpenditureAccount |100 | cr **Herbert's Debt** | 100 |

Comment: closing Mr. Herbert's Debt

**code**

    # closing Herbert Debt: 

    ~barnettInn.debit(100)     # closing the account in barnett's Inn book~
    ~herbertDebt.credit(100)   # his account goes back to 0, as well  [ as cr debitAccount(100) = -1 * 100] ~ Reason: not yet  


    badDebtExpense = ExpenditureAccount("Bad Debt Expense", 100) #   [+100] #[Expenditure, to SOCI]
    herbertDebt.total = decrement(herbertDebt.total, 100) # down by 100  # Cr herbertDebt 100 [-100] # # [now Closed ]

**Comment:** *Being Debt by Mr. Herbert of 100 shillings  as a badDebt Expense*

Now that `herbertDebt` is closed, `barnettInn` haven't recieved their (100) yet

So to do that , they have 'somehow' to `Transfer the Burden` (Liability) to his pious friend, 
`Mr. pip` )

**Recall**, increasing a Debit account is by debiting it, 
Increasing a RevenueAccount (which is  a capital Account ( in turn is a Credit Account) is by crediting it 
(Remember: like attracts like) - while, the opposite is also quite true 


| Debit Account |Amount | Credit Account | Amount |
| ------------- |------ |------------- | --------- | 
| Dr cashBarnettInn |100 | cr **RevenueAccount** | 100 |

Comment: Being Herbert's Debt repayment, by Mr. **(by 100)** by Mr. pip's Account 

**code**

    cashBarnettInn.Dr(100)       #added Debt to Mr.Pip
    herbertRepayment.Cr(100)    #added Liability to Barnett IN

"(It’s) Difficult to distinguish between this **edifying Business Proceeding** *(accounting)8 and actually *paying the money*
In point of meritorious character, the two things seem to be about equal"


By this, the Transfer of Liability, & herbert's Debt Repayment is over 
