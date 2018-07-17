```
<?

use Bitrix\Main\Loader;
use Bitrix\Highloadblock\HighloadBlockTable as HLBT;

/**
 * Class HLBWrap - класс-обертка для работы с Highload блоками по имени таблицы в БД.
 * Скрывает необходимость подготовки ORM-сущности методами compileEntity(), getDataClass().
 */
class HLBWrap
{
    private $tableName = "";

    /**
     * @param string $tableName - имя таблицы БД, связанной с Highload блоком.
     */
    public function __construct($tableName)
    {
        $this->tableName = $tableName;
    }

    /**
     * Получение имени таблицы БД, связанной с Highload блоком.
     *
     * @return string - имя таблицы БД.
     */
    public function getTableName()
    {
        return $this->tableName;
    }

    /**
     * Получение id highload блока по текущему имени таблицы.
     *
     * @return int - id highload блока или 0 в случае ошибки.
     */
    public function getHlbId()
    {
        if(Loader::includeModule('highloadblock'))
        {
            $arHlBlock = $this->getHlbInfo();
            return intval($arHlBlock['ID']);
        }
        return 0;
    }

    /**
     * Получения списка элементов Highload блока.
     *
     * @param array $parameters - массив параметров.
     * @return mixed - результат запроса.
     */
    public function getList(array $parameters)
    {
        $class = static::getClass();
        return $class::getList($parameters);
    }

    /**
     * Добавление элемента Highload блока.
     *
     * @param array $data - данные элемента.
     * @return \Bitrix\Main\Entity\AddResult - результат операции.
     */
    public function add(array $data)
    {
        $class = static::getClass();
        return $class::add($data);
    }

    /**
     * Обновление элемента Highload блока.
     *
     * @param $id - идентификатор элемента Highload блока.
     * @param array $data - новые данные элемента Highload блока.
     * @return \Bitrix\Main\Entity\UpdateResult - результат операции.
     */
    public function update($id, array $data)
    {
        $class = static::getClass();
        return $class::update($id, $data);
    }

    /**
     * Удаление элемента Highload блока.
     *
     * @param $id - идентификатор элемента Highload блока.
     * @return \Bitrix\Main\Entity\DeleteResult - результат операции.
     */
    public function delete($id)
    {
        $class = static::getClass();
        return $class::delete($id);
    }

    /**
     * Получение ORM-сущности для работы с Highload блоком.
     *
     * @return \Bitrix\Main\Entity\DataManager ORM-сущность для соответствующего Highload блока.
     */
    public function getClass()
    {
        if(Loader::includeModule('highloadblock'))
        {
            $arHLBlock = $this->getHlbInfo();
            $entity = HLBT::compileEntity($arHLBlock);
            return $entity->getDataClass();
        }
        return null;
    }

    /**
     * Получение информации о highload блоке по текущему имени таблицы.
     *
     * @return array|false|mixed|null - информация о highload блоке.
     */
    protected function getHlbInfo()
    {
        if(Loader::includeModule('highloadblock'))
        {
            return HLBT::getList([
                'filter' => [
                    '=TABLE_NAME' => $this->tableName
                ]
            ])->fetch();
        }
        return null;
    }
}
```
**Использование:**
```
<?
class HLBWrapUsage
{
    /**
     * @var string - название таблицы БД Highload блока.
     */
    const HLB_TABLE_NAME = 'db_table_name';
    
    public function useGetList()
    {
        $hlb = new HLBWrap(static::HLB_TABLE_NAME);
        $dbResult = $hlb->getList([
            'filter' => [
                '=UF_USER_ID' => $USER->GetID(),
                '=UF_FIELD_1' => $field1,
            ],
            'select' => [
                'ID'
            ]
        ])->fetch();
    }
    
    public function useAdd()
    {
        // The same for update
        $hlb = new HLBWrap(static::HLB_TABLE_NAME);    
        $hlb->add(array(
                'UF_CONTRACT_NUM' => $contractNumber,
                'UF_START_DATE' => $startDate,
                'UF_END_DATE' => $endDate,
                'UF_CLIENT_ID' => $result['UF_IDKLIENTA'],
                'UF_ACT_NAME' => $actName,
                'UF_USER_ID' => $userId,
                'UF_CLOSE_PERIOD' => $result['OFF'],
                'UF_DATE_CREATE' => $currentDateTime
        ));
    }
    
    public function useDelete()
    {
        $hlb = new HLBWrap(static::HLB_TABLE_NAME);
        $hlb->delete($element['ID']);
    }
}
```