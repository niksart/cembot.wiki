# Architecture of the *new* tgbot-spese

## schema

* `Transactions`
  * `Id`
  * `Payer` # User Id
  * `Amount` # numero _intero_ in centesimi!
  * `Timestamp`
  * `GroupId` # Group Id NULLABLE
* `Payees`
  * `Id`
  * `TransactionId` # FK `Transactions.Id`
  * `Payee` # User Id
* `Authorizations`
  * `Authorizer` # User Id
  * `Authorized` # User Id

## Caching layer

We add a `redis` (or similar) key value store, where the key is a couple
`(user1,user2)`, with `user1.id<user2.id` and the value is the balance between
the two (may be negative) plus a timestamp.

Example (scenario between two users):
1) fgaz authorizes niksart (niksart can now charge over fgaz expenses!)
2) niksart writes in a group (made by niksart, fgaz and the bot): `/spent 10`
3) what happens in caching? The tuple `(fgaz, niksart)` is incremented by 10/2: `(fgaz, niksart) += 5`. Semantically, fgaz has to give niksart 5 euro. Therefore the number can be negative (niksart has to give fgaz n euro) or zero (equilibrated balance).

Maybe add an expiration to save RAM space

## Commands:

`/authorize @userid`  
Authorize an user to set you as a payee.
Will create an `Authorizations(Authorizer=@you,Authorized=@userid)` record

`/deauthorize @userid`  
maybe will print "Warning: this will delete all your transactions with that
                  user. If you are sure type /deauthorize @userid yesiamsure"

`/spent amount`  
When used in a group will add a
`Transactions(Payer=@you,GroupId=group)`
record and a
`Payees(TransactionId=id of the transaction previously created, Payee=@member)`
record for each @member of the group **INCLUDED @you**

`/given amount @userid` (maybe reverse arguments)  
Will add a
`Transactions(Payer=@you,GroupId=null)`
record and a
`Payees(TransactionId=id of the transaction previously created, Payee=@userid)`
record (note that we do not include @you)
