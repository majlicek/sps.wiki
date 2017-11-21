<img src="https://newrelic.com/assets/pages/apm/php/php-elephant-logo-bd4f9d83be8c8563248fe4793f90bae7.png" width="150">

# O php:
* (Personal Home Page)
* server-side skriptovací jazyk

![](https://www.webpagefx.com/blog/images/assets/images.sixrevisions.com/2010/08/31-02_php_scheme.png)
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
  *  Spaceship operator
  ```php
  <?php
  // Integers
  echo 1 <=> 1; // 0
  echo 1 <=> 2; // -1
  echo 2 <=> 1; // 1

  // Floats
  echo 1.5 <=> 1.5; // 0
  echo 1.5 <=> 2.5; // -1
  echo 2.5 <=> 1.5; // 1
 
  // Strings
  echo "a" <=> "a"; // 0
  echo "a" <=> "b"; // -1
  echo "b" <=> "a"; // 1
  ?>
  ```
  * Anonymné triedy a iné

# Syntax 
PHP spracuje len kód vo vnútri tagoch ```<?php``` a ```?>``` poprípade ```<script language="php">``` a ```</script>```, takisto skrátená forma ```<?```, alebo ```<?=``` (na výpis reťazca, alebo premennej) a ```?>``` avšak skrátené tagy sa neporúčajú hlavne kvôli prenositeľnosti kedže môžu byť zakázané v ```php.ini```
Premenné začínajú symbolom ```$``` a nemusia mať dopredu definovaný typ.
## Premenné
```php
echo "Hello world";
$a = 1;            // $a je celé číslo
$b = 1.0;          // $b je desatinné číslo
$c = $a + $b;      #  $c je desatinné číslo (2.0)
$d = $c + "6th";   #  $d je desatinné číslo (8.0)
```

## Vetvenie
```php
$b = 5;
if ($b < 0) {
    echo "záporne";
} elseif ($b > 0) {
    echo "kladné";
} else{
    echo "nula";
}
```

## Switch a cykly
podobne ako v Jave

## Trieda
```php
<?php
class Items{
	//data members
	private $filearray = array();
//////////////////////////////////////////////////////////////////
//constructor
/////////////////////////////////////////////////////////////////
  public function __construct(){
	}
//////////////////////////////////////////////////////////////////
//destructor
//////////////////////////////////////////////////////////////////
	public function __destruct(){
		unset($this->filearray);
	}
//////////////////////////////////////////////////////////////////
//public fuctions
//////////////////////////////////////////////////////////////////
	public function indexOrder(){
		sort($this->filearray);
	}
//////////////////////////////////////////////////////////////////
//private functions
/////////////////////////////////////////////////////////////////
	private function createItem($item){
	}
}//end class	
?>
```

# AJAX
![AJAX](https://www.w3schools.com/php/ajax.gif)

# Úlohy
1. Upravte [Zadanie 1](https://github.com/majlicek/sps/blob/master/zadanie1.php) tak aby po označení čísla 1 sa zobrazilo phpinfo()
1. Ošetrite vstupy na [Zadanie 2](https://github.com/majlicek/sps/blob/master/zadanie2.php) tak aby sa odosielalo len meno s minimálne 5 znakmi, heslá sa zhodovali a zadaný mail bol v správnom tvare (filter_var). A informuje o zlom vyplnení.
1. Vytvorte navrh.php triedu ktorá bude ponúkať možnosti [mien](https://gist.github.com/subodhghulaxe/8148971) na doplnenie mena volané cez AJAX (stristr) v [prihlasovacom formuláry](https://github.com/majlicek/sps/blob/master/zadanie3.php).
1. Máte vytvoreného [klienta](https://github.com/majlicek/sps/blob/master/client.php) ktorý spracúva JSON z api.php. Vytvorte api.php ktoré bude spravovať klienta.
1. ~~Spojiť úlohu 2 a 4 s databázou.~~

