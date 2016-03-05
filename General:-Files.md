#### Папка скриптов + видимость скриптов в корневой директории
видны только в корневой директории?  
(ответ - нет, см. https://github.com/stanhebben/MineTweaker3/issues/311)  
`minecraft/scripts`  
`minecraft/scripts/*/scripts`  
`world/scripts`  
`world/scripts/*/scripts`  


#### порядок загрузки скриптов
алфавитный порядок загрузки  
потестить одновременный порядок загрузки между minecraft/scripts и world/scripts

#### имя и кодировка файла. флаги jvm для кодировки  
разрешено блабла. формат файлов - .zs  
флаги в теме: http://minetweaker3.powerofbytes.com/forum/viewtopic.php?f=8&t=532

#### лог
/mc/minetweaker.log (висит pull-request, изменяющий на mc/logs/minetweaker.log)  
дебаг?