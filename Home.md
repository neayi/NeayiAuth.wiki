Pour supprimer des comptes spam :  

`php wiki.php --prod removeSpamAccounts.php --email="37.FR,a.mustdoindubai.com,ysquima.bizml.ru" --ignore-touched=0 --delete`

Voir https://docs.google.com/spreadsheets/d/1RYlnD0fNe5-6EttvQtVr6vWjOvhEwvkfhHfWQpMvutA/edit pour la liste des utilisateurs spam

Pour supprimer les comptes sur insights : 

`DELETE users, user_characteristics, interactions, contexts FROM users LEFT JOIN user_characteristics ON user_characteristics.user_id = users.id LEFT JOIN interactions ON interactions.user_id = users.id LEFT JOIN contexts ON users.context_id = contexts.id WHERE users.email LIKE '%teauducsiofi.bizml.ru';`
