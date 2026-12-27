# Dictionary with PHP and MySQL

A dictionary web page: type a word, and PHP looks it up in a MySQL database and shows its meanings, part of speech, syllables, pronunciation and an example sentence.

## Files

| File | What it is |
|---|---|
| `_con.php` | The page: search form, database connection and query (PDO with a bound parameter) |
| `Ayush.sql` | MySQL dump of the `dict` database: words, meanings, parts of speech, synonyms, antonyms, and Hindi, Gujarati and Tamil tables |
| `Screencast ... .webm` | A short demo recording |

## Run it

```bash
mysql -u <user> -p -e "CREATE DATABASE dict"
mysql -u <user> -p dict < Ayush.sql
# set your MySQL user name and password in _con.php
php -S localhost:8000
```

Then open http://localhost:8000/_con.php and search for a word.
