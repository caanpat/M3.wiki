**PHP**
http://albertvila.cat/php_mysql/00.php

El PHP no es compila, s'interpreta, es deixa al servidor web. El client ho llegeix tot en html ( fet amb java script o php). Si està fet amb Javascript, la pàgina usualment no recarrrega per donar nova info, fixe (? no sempre es així, pero el codi font es al navegador del client). Si està fet amb PHP, al introduir nova informació, torna al servidor, recarrega i mostra la nova info. (La codificació PHP es transforma en codi HTML, en text (i en CSS i en referències a elements inserits, si cal). El document així interpretat és enviat al client, i aquest l'interpreta com si fos un document HTML ordinari.). Els documents PHP tenen la terminació '.php'.

***
Variables
Sempre comencen per $

`<?php`
`// Your code here!`
`$text1="Hola!";`
`$text2= "Maria";`
`echo $text1.$text2;`
`?>`

espacio entre variables:

`<?php`
`// Your code here!`
`$text1="Hola!<br>";`
`$text2= "Maria";`
`echo $text1.$text2;`
`?>`

(en html, para el cliente, el <br> no aparece)
***


Expresions: format per una variable i un operador

`<?php`
`// Your code here!`
`$a=4;`
`$b=$a+12;`
`echo $b;`
`?>`

