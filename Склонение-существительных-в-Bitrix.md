```
<?php

$yearDeclension = new Bitrix\Main\Grid\Declension('год', 'года', 'лет');
$test = array(0, 1, 2, 5, 11, 12, 15, 21, 22, 25);
foreach($test as $count)
{
   echo $count . ' ' . $yearDeclension->get($count) . PHP_EOL; 
}
```
Вывод:  
> 0 лет  
> 1 год  
> 2 года  
> 5 лет  
> 11 лет  
> 12 лет  
> 15 лет  
> 21 год  
> 22 года  
> 25 лет  
