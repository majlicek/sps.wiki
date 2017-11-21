<img src="https://newrelic.com/assets/pages/apm/php/php-elephant-logo-bd4f9d83be8c8563248fe4793f90bae7.png" width="150">

# O php:
* (Personal Home Page)
* server-side skriptovací jazyk
* najskôr ako procedurálny programovací jazyk ktorý vychádzal hlavne z C, Pearl
* špeciálne navrhnutý na tvorbu web stránok bežiacich na webovom serveri
* mnoho dostupných frameworkov pre rýchlejší vývoj aplikácií
  * CakePHP
  * Symfony
  * CodeIgniter
  * Yii Framework
  * Zend Framework

# História
* Založený v roku 1994 tvorcom Rasmus Lerdorf
* Prvá verzia PHP/FI 1.0 (Personal Home Page/Forms Interpreter) 8. jún 1995
* PHP 3 prepísaný parser a nová skratka z akronymu Hypertext PreProcessor 1998
* PHP 4 prepísané jadro za pomoci Zend Engine 1. v roku 2000 
  * ľahká podpora OOP
* PHP 5 - Zend engine 2, 2004
  * plná podpora OOP
* ~~PHP 6~~
* PHP 7 - Zend engine 3
  * 7.1.11 - aktuálna verzia
  * Deklarácia typu vo funkciách
  * Deklarácia návratového typu vo funkciách
  * Spájanie Null operátora
```php
<?php 
$username = $_GET['user'] ?? $_POST['user'] ?? 'nobody';
?>
```






```php
<?php 
echo "ahoj";
asd = 5;
for i=1; i<10; i++ {
 echo "volam sa Igor a : $asd"
}
?>
```