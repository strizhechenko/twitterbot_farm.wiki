Нужно ≈64 базы (или больше, если ботов станет больше)

Структура:

0 - хранение информации для авторизации ботов.

```
key, value = @username, ['role', 'db_id', 'access_token, 'access_secret']
key, value = __app__, ['consumer_key', 'consumer_secret']
```

```
role in ['reader', 'writer', 'analyzer']
1 <= db_id <= 63
```

Нужно наследоваться от twitterbot_utils'овского twibot, либо расширить ему методы авторизации.