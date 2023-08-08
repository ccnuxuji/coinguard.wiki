## `users`
**column name**|**data type**|**details**
:-----:|:-----:|:-----:
`id`|integer|not null, primary key
`first_name`|string|not null
`last_name`|string|not null
`email`|string|not null, unique, indexed
`password_digest`|string|not null
`session_token`|string|not null, unique, indexed
`birthdate`|datetime|not null
`created_at`|datetime|not null
`updated_at`|datetime|not null
* `user` `has_one` `portfolio`
* `user` `has_one` `cash`
* `user` `has_many` `watchlists`
* `user` `has_many` `fund_transfers`
* `user` `has_many` `orders`

## `portfolio`
**column name**|**data type**|**details**
:-----:|:-----:|:-----:
`id`|integer|not null, primary key
`user_id`|integer|not null, foreign\_key, indexed
`investment_id`|integer|not null, foreign\_key, indexed
`num_shares`|integer|not null
`market_value`|integer|not null
`created_at`|datetime|not null
`updated_at`|datetime|not null
* `portfolio` `belongs_to` `user`
* `portfolio` `has_many` `investments`

## `investments`
**column name**|**data type**|**details**
:-----:|:-----:|:-----:
`id`|integer|not null, primary key
`investment`|string|not null
`investment_symbol`|string|not null
`market_value`|integer|not null
`created_at`|datetime|not null
`updated_at`|datetime|not null
* `investments` `belongs_to` `portfolio`

## `order`
**column name**|**data type**|**details**
:-----:|:-----:|:-----:
`id`|integer|not null, primary key
`investment_id`|integer|not null, foreign\_key, indexed
`user_id`|integer|not null, foreign\_key, indexed
`num_shares`|integer|not null
`market_price`|integer|not null
`created_at`|datetime|not null
`updated_at`|datetime|not null
* `order` `belongs_to` `user`

## `wallet`
**column name**|**data type**|**details**
:-----:|:-----:|:-----:
`id`|integer|not null, primary key
`user_id`|integer|not null, foreign\_key, indexed
`balance`|integer|not null
`created_at`|datetime|not null
`updated_at`|datetime|not null
* `wallet` `belongs_to` `user`

## `fund_transfer`
**column name**|**data type**|**details**
:-----:|:-----:|:-----:
`id`|integer|not null, primary key
`user_id`|integer|not null, foreign\_key, indexed
`wallet_id`|integer|not null, foreign\_key, indexed
`transfer_type`|string|not null
`amount`|integer|not null
`create_at`|datetime|not null
`updated_at`|datetime|not null
* validates `:transfer_type`, `inclusions: {in: %w(withdraw deposit)}`
* `fund_transfer` `belongs_to` `user`

## `watchlist`
**column name**|**data type**|**details**
:-----:|:-----:|:-----:
`id`|integer|not null, primary key
`user_id`|integer|not null, foreign\_key, indexed
`created_at`|datetime|not null
`updated_at`|datetime|not null
* `watchlist` `belongs_to` `user`
* `watchlist` `has_many` `watchlists`

## `watch`
**column name**|**data type**|**details**
:-----:|:-----:|:-----:
`id`|integer|not null, primary key
`investment_id`|integer|not null, foreign\_key, indexed
`watchlist`_id|integer|not null, foreign\_key, indexed
`created_at`|datetime|not null
`updated_at`|datetime|not null
* `watch` `belongs_to` `watchlist`

