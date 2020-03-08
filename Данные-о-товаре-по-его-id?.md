## Как получить все данные о товаре по его id?

$resProducts =  Bitrix\Iblock\ElementTable::getList([
    'select' => ["*"],
    'filter' => [
        "IBLOCK_ID" => $arParams['IBLOCK_ID'],
        'ID' => $arParams['PRODUCT_ID'],
        "ACTIVE" => "Y",
    ],
]);

$products = [];

while ($item = $resProducts->fetch()){
    $item['PREVIEW_PICTURE'] = CFile::GetPath($item['PREVIEW_PICTURE']);
    $item['DETAIL_PICTURE'] = CFile::GetPath($item['DETAIL_PICTURE']);
    $products = $item;
}


---------
[Как узнать полный путь к картинке в Битриксе](https://forwww.com/how-to-get-path-to-image-in-1c-bitrix/)

<?require($_SERVER["DOCUMENT_ROOT"]."/bitrix/header.php");?>

<?
if (CModule::IncludeModule("iblock")):

	$iblock_id = 1;

	$my_elements = CIBlockElement::GetList (

		Array("ID" => "ASC"),

		Array("IBLOCK_ID" => $iblock_id),

		false,

		false,

		Array('ID', 'NAME', 'DETAIL_PAGE_URL', 'PREVIEW_PICTURE', 'DETAIL_PICTURE')

	);

	while($ar_fields = $my_elements->GetNext())

	{

		echo $ar_fields['PREVIEW_PICTURE']." <br>";

	}

endif;

?>

<?require($_SERVER["DOCUMENT_ROOT"]."/bitrix/footer.php");?>