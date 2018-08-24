Код можно подключить в init.php:
```
if(\Bitrix\Main\Loader::includeModule("iblock"))
{
	$db = Bitrix\Iblock\IblockTable::getList(array('select' => array('ID', 'CODE', 'IBLOCK_TYPE_ID')));
	while ($el = $db->Fetch()) 
        {
		$code = preg_replace('/[^A-Z\d]+/', '_', strtoupper($el['CODE']));
		define('IBLOCK_ID_' . $code, $el['ID']);
		define('IBLOCK_TYPE_ID_' . $code, $el['IBLOCK_TYPE_ID']);
	}
}
```

**Плюс данного подхода:** у вас всегда есть константы с id инфоблоков. Не нужно прописывать их вручную и корректировать при переносе сайта.  
**Минус данного подхода:** PHPStorm не видит такие константы, также их не найдешь поиском по проекту -> усложняется поддержка. Необходимо каким-либо образом оповестить будущих разработчиков о таком подходе.

За идею спасибо, @AshimVeeskela