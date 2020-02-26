users
|col_name|data_type|details|
|---|---|---|
|id|integer|not_null, primary_key|
|username|string|not_null, indexed, unique|
|email|string|not_null, indexed, unique|
|cash|float|not_null|
|password_digest|string|not_null|
|session_token|string|not_null, indexed, unique|