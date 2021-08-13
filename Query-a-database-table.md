First you need to [connect to the database.](https://github.com/KuberKode/Tsama/wiki/Connecting-to-a-database)

For this example we created a table in our db first.

```
CREATE TABLE my_new_table (
	`ID` INT AUTO_INCREMENT PRIMARY KEY,
	`DATE_CREATED` DATETIME DEFAULT CURRENT_TIMESTAMP,
	`SOMETHING` VARCHAR(255)
) ENGINE=MyISAM DEFAULT CHARSET=utf8mb4;
```

Via TsamaDatabase you can now query the table as follows:

```
$myData = $db->Query('SELECT `ID`, `DATE_CREATED`,`SOMETHING` FROM `my_new_table`');
if($myData->rowCount() > 0){
        Debug::Log("RowCount:" . $myData->rowCount());
        while($tableRow = $myData->fetch(\PDO::FETCH_OBJ)){
          echo '<p>'.$tableRow->ID.':'.$tableRow->DATE_CREATED.' - '. $tableRow->SOMETHING .'</p>';
        }
}
```

**NEXT** &raquo; [Adding a form](https://github.com/KuberKode/Tsama/wiki/adding-a-form) &laquo;