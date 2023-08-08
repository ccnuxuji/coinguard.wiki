## `users`
**column name**|**data type**|**details**
:-----:|:-----:|:-----:
`id`|integer|not null, primary key
`firstName`|string|not null
`lastName`|string|not null
`email`|string|not null, unique, indexed
`hashedPassword`|string|not null
`createdAt`|datetime|not null
`updatedAt`|datetime|not null
* `user` `has_one` `portfolio`
* `user` `has_many` `watchlists`
* `user` `has_many` `transactions`
* `user` `has_many` `orders`

## `portfolios`
**column name**|**data type**|**details**
:-----:|:-----:|:-----:
`id`|integer|not null, primary key
`userId`|integer|not null, foreign\_key, indexed
`cashValue` |integer|not null
`created_at`|datetime|not null
`updated_at`|datetime|not null
* `portfolio` `belongs_to_one` `user`
* `portfolio` `has_many` `investments`

## `investments`
**column name**|**data type**|**details**
:-----:|:-----:|:-----:
`id`|integer|not null, primary key
`stockId`|not null, foreign\_key, indexed
`ownedShares`|integer|not null
`created_at`|datetime|not null
`updated_at`|datetime|not null
* `investment` `has_one` `portfolio`
* `investment` `has_one` `stock`

## `stocks`
**column name**|**data type**|**details**
:-----:|:-----:|:-----:
`id`|integer|not null, primary key
`symbol`|string|not null, unique
`createdAt`|datetime|not null
`updatedAt`|datetime|not null
* `stock` `belongs_to` `watchlist`

## `orders`
**column name**|**data type**|**details**
:-----:|:-----:|:-----:
`id`|integer|not null, primary key
`userId`|integer|not null, foreign\_key, indexed
`stockId`|integer|not null, foreign\_key, indexed
`numShares`|integer|not null
`orderType` |string| not null
`marketPrice`|integer|not null
`createdAt`|datetime|not null
`updatedAt`|datetime|not null
* `order` `belongs_to` `user`
* `order` `has_one` `stock`

## `transactions`
**column name**|**data type**|**details**
:-----:|:-----:|:-----:
`id`|integer|not null, primary key
`userId`|integer|not null, foreign\_key, indexed
`transactionType`|string|not null
`amount`|integer|not null
`createAt`|datetime|not null
`updatedAt`|datetime|not null
* `transaction` `belongs_to` `user`

## `watchlists`
**column name**|**data type**|**details**
:-----:|:-----:|:-----:
`id`|integer|not null, primary key
`userId`|integer|not null, foreign\_key, indexed
`createdAt`|datetime|not null
`updatedAt`|datetime|not null
* `watchlist` `belongs_to` `user`
* `watchlist` `has_many` `stocks`

## `watchlist_stocks`
**column name**|**data type**|**details**
:-----:|:-----:|:-----:
`id`|integer|not null, primary key
`watchlistId`|integer|not null, foreign\_key, indexed
`stockId`|integer|not null, foreign\_key, indexed
`createdAt`|datetime|not null
`updatedAt`|datetime|not null

