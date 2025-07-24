## Что нового?

***
### 16.07.2025
1. Добавлена возможность генерации классического меню не только в корень `[\menu\AddonName]`, но и как подменю для приложения `[\menu\AppName\AddonName]`

1. Добавлена возможность генерации меню из:
	- файлы в кодировке юникод, разделители табуляция (*.txt, *.tsv (было)...)
	- файлы в кодировке ANSI, разделители точка с запятой (*.csv ...)
	- файлы Excel (*.xls, *.xlsm)
1. Для панелей добавлены:
	- команды показать скрыть панель: \
 `InterName` транслитерируется в латиницу вида  `Intername=sShowToolbar_BlockFix_Normalizaciya_blokov` \
 `LocalName` остается "как есть" `LocalName=sПанель_BlockFix_Нормализация_блоков`\
	- команды показа панелей прописаны в меню `вид→панели` `[\menu\View\toolbars\...]`
	- команды показа панелей прописаны в меню `[\ToolbarPopupMenu\...]`
	
1. Добавлены ключи для commands (если в Excel поле пустое, то ключ прописан не будет или будет заданное значение по умолчанию)
	- ToolTipText (по умолчанию пусто)
	- LocalName (по умолчанию пусто)
	- RealCommandName (по умолчанию пусто)
  	- Keyword (по умолчанию пусто)
  	- weight (по умолчанию 10)
  	- cmdtype (по умолчанию 1)

1. Появилась возможность гибко настраивать иконки команд
  	- если в поле `IconName` написано имя иконки, то в поле `ResourceDllName` должно стоять имя ресурсной библиотеки 
  	- если поле `IconName` пустое, то в `ResourceDllName` может быть заполнено именем иконки в формате *.ico или *.bmp с относительным путем
	 - если оба поля пустые, то в`BitmapDll=sicoms\CommandName.ico` (CommandName то что пропишется в intername), для комад показа панелей иконки не прописываются.
1. Шаблон Excel переработан, см. [example](https://github.com/doctorRaz/MenuFilesGen/tree/main/example)
1. Добавлена секция `[\\Accelerators]`, прописываются горячие клавиши

### 17.07.2025

1. Добавлены аргументы ком строки

``` csharp
            Console.WriteLine($"Аргументы ком строки:" +
                           $"\n\t-hrr:[сколько строк пропускать, число] - {cs.HeaderRowRange}" +
                           $"\n\t-xpn:[для XLS* номер листа шаблона, число] - {cs.XlsPageNumber}" +
                           $"\n\t-exo:[подтверждать выход - 1, не подтверждать - 0] - {cs.EchoOnOff}" +
                           $"\n\t[\"полный путь к файлу шаблона с расширением\"] - {cs.FilesName}\n");
```


<details><summary> 2. К командам показа панелей прицеплены иконки (по иконке первой команды панели)</summary>
<p>

<img width="890" height="511" alt="image" src="https://github.com/user-attachments/assets/7ca838c0-9d18-4359-a5d8-8b99d32975ab" />

</p>
</details> 



### 21.07.2025
<details><summary>1. Для меню добавлен промежуточный уровень группировки</summary>
<p>

<img width="362" height="476" alt="image" src="https://github.com/user-attachments/assets/ed027a43-54f1-4802-9451-7a50c24fc23e" />

</p>
</details> 

### 22.07.2025

1. Добавлен аргумент ком строки `Путь к выходному каталогу`
> `"c:\temp\_tc0\Resources"` без закрывающей черты

<details><summary>2. Добавлен признак отделения  Separator  элементов аддонов, панелей и команд друг от друга</summary>
<p>

<img width="549" height="359" alt="image" src="https://github.com/user-attachments/assets/b65e5358-eca7-4f7e-9ba8-51310c0ed3b2" />

</p>
</details> 


---

Текст не закончен, будет дополняться
