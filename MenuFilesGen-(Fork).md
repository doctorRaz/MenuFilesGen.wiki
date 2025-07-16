Welcome to the MenuFilesGen wiki!

# MenuFilesGen (Fork)

***
1. Добавлена возможность генерации классического меню не только в корень `[\menu\AddonName]`, но и как подменю для приложения `[\menu\AppName\AddonName]`

1. Добавлена возможность генерации меню из:
	- файлы в кодировке юникод, разделители табуляция (*.txt, *.tsb ...)
	- файлы в кодировке ANSI, разделители точка с запятой (*.csv ...) 
	- файлы Excel (*.xls, *.xlsm)
1. Для панелей добавлены:
	- команды показать скрыть панель: \
 `InterName` транслитерируется в латиницу вида  `Intername=sShowToolbar_BlockFix_Normalizaciya_blokov` \
 `LocalName` остается "как есть" `LocalName=sПанель_BlockFix_Нормализация_блоков`\
	- команды показа панелей прописаны в меню `вид→панели` `[\menu\View\toolbars\...]`
	- команды показа панелей прописаны в меню `[\ToolbarPopupMenu\...]`
	
1. Добавлены ключи для commands (если в Excel поле пустое, то ключ прописан не будет или будет заданное значение по умолчанию)
	- ToolTipText
	- LocalName
	- RealCommandName
  	- Keyword
  	- weight (по умолчанию 10)
  	- cmdtype (по умолчанию 1)

1. Появилась возможность гибко настраивать иконки команд
  	- если в поле `IconName` написано имя иконки, то в поле `ResourceDllName` должно стоять имя ресурсной библиотеки 
  	- если поле `IconName` пустое, то в `ResourceDllName` может быть заполнено именем иконки в формате *.ico или *.bmp с относительным путем
	 - если оба поля пустые, то в`BitmapDll=sicoms\CommandName.ico` (CommandName то что пропишется в intername), для комад показа панелей иконки не прописываются.
1. Шаблон Excel переработан, см. [example](https://github.com/doctorRaz/MenuFilesGen/tree/main/example)
2. Добавлена секция `[\\Accelerators]`, прописываются горячие клавиши


---
# Текст не закончен, будет дополняться