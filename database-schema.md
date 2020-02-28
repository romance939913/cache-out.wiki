### users
|col_name|data_type|details|
|---|---|---|
|`id`|integer|not_null, primary_key|
|`username`|string|not_null, indexed, unique|
|`email`|string|not_null, indexed, unique|
|`password_digest`|string|not_null|
|`session_token`|string|not_null, indexed, unique|
|`cash`|float|not_null|

### stocks
|col_name|data_type|details|
|---|---|---|
|`id`|integer|not_null, primary_key| 
|`ticker`|string|not_null, indexed, unique|

### holdings
|col_name|data_type|details|
|---|---|---|
|`id`|integer|not_null, primary_key|
|`user_id`|integer|not_null, indexed, foreign_key|
|`stock_id`|integer|not_null, indexed, foreign_key|
|`total_shares`|integer|not_null,|
* `user_id` references `users`
* `stock_id` references `stocks`

### watch_lists
|col_name|data_type|details|
|---|---|---|
|`id`|integer|not_null, primary_key|
|`user_id`|integer|not_null, indexed, foreign_key|
|`stock_id`|integer|not_null, indexed, foreign_key|
* `user_id` references `users`
* `stock_id` references `stocks`

### transactions
|col_name|data_type|details|
|---|---|---|
|`id`|integer|not_null, primary_key|
|`user_id`|integer|not_null, indexed, foreign_key|
|`stock_id`|integer|not_null, indexed, foreign_key|
|`transaction_amt`|integer|not_null|
|`transaction_price`|float|not_null|
* `user_id` references `users`
* `stock_id` references `stocks`