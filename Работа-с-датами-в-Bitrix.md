Здесь приведен один из сценариев работы с датами в Битрикс для случая, когда необходимо перевести дату из одного формата в другой.

```
// Приведение даты в формат, пригодный для strtotime()
// Описание форматов: http://php.net/manual/ru/datetime.formats.php

// Перевод даты из строки в Unix Timestamp
$dateTimeTimestamp = strtotime($dateTimeString);

// Получение объекта даты
$dateTimeObject = \Bitrix\Main\Type\DateTime::createFromTimestamp($dateTimeTimestamp);
    
// Приведение в требуемый формат
$dateTimeString = $dateTimeObject->format('Y-m-d');
```