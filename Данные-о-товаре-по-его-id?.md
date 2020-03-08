## Как получить все данные о товаре по его id?

`$resProducts =  Bitrix\Iblock\ElementTable::getList([`
    `'select' => ["*"],`
    `'filter' => [`
        `"IBLOCK_ID" => $arParams['IBLOCK_ID'],`
        `'ID' => $arParams['PRODUCT_ID'],`
        `"ACTIVE" => "Y",`
    `],`
`]);`

`$products = [];`

`while ($item = $resProducts->fetch()){`
    `$item['PREVIEW_PICTURE'] = CFile::GetPath($item['PREVIEW_PICTURE']);`
    `$item['DETAIL_PICTURE'] = CFile::GetPath($item['DETAIL_PICTURE']);`
    `$products = $item;`
`}`