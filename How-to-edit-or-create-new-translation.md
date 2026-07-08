If you want to add new language to this software or edit existing one, this guide describes you how to do this.

# Language file format desription

All localization files located in [/data/](https://github.com/artem78/s60-maps/tree/master/data) directory. Each language in separate file with name like `S60Maps.lxx` (where `xx` — 2 or 3 digit [language code](https://gist.github.com/artem78/d1a892ba0b2f4aee3787937f669f3d3e)). These are simple text files with C language syntax. Each string definition starts with `#define` keyword and looks like this:

```c++
#define qtn_stats_total "Total: %d files, %S"
```

Comments starts with two slashes (`//`), for example:

```c++
// Added in version 1.4.0:
```

Lines not yet translated contains text in english. For update traslation just edit strings in corresponding file.

# Adding new translation
## Easy way

If you are not a developer or advanced user, just make copy of [data/S60Maps.l01](https://github.com/artem78/s60-maps/raw/master/data/S60Maps.l01) file and translate all strings in double quotes. Save file in UTF-8 encoding and [send it to me](mailto:megabyte1024@ya.ru?subject=s60maps%20translation).

## Complete instruction

Unfortunately adding a new language requires many additions in many files.

1) First you need to know numeric code for your language. You can get it from [this table](https://gist.github.com/artem78/d1a892ba0b2f4aee3787937f669f3d3e) (last column). In this description I will use abstract language code **00**. You need to replace all appearances of it with your value.
2) Make copy of [data/S60Maps.l01](https://github.com/artem78/s60-maps/raw/master/data/S60Maps.l01). Change number in extension to your 2/3-digit language code (for example: `S60Maps.l00`).
3) Open file in text editor (Notepad++ or what you like) in UTF-8 encoding. Uncomment string `CHARACTER_SET UTF8` at the top of the file (just remove `//` at the beginning of string).<br>
![](https://i.ibb.co/5FYKgN5/20210109-221823-2.png)
4) Translate all strings in double quotes in lines started with `#define` keyword.
5) Save file in **UTF-8 encoding**<br>
![](https://i.ibb.co/F47zKmpK/20251214-131342.png)
6) Open `data/S60Maps.loc` file and add these lines to the end of file:
   <pre>
   #ifdef LANGUAGE_<b>00</b>
   #include "S60Maps.l<b>00</b>"
   #endif
   </pre>
7) Open `group/S60Maps.mmp` and add your language code in <u>two places</u> to the end of lines:
   * [Line 47](https://github.com/artem78/s60-maps/blob/f5553bc44cb2b4a614811b45b5dc16ddbd644096/group/S60Maps.mmp#L47):
     <pre>
     START RESOURCE S60Maps.rss
     	HEADER
     	TARGET S60Maps_0xED689B88
     	TARGETPATH resource\apps
     	LANG 01 <b>00</b>
     END
     </pre>
   * And [line 102](https://github.com/artem78/s60-maps/blob/f5553bc44cb2b4a614811b45b5dc16ddbd644096/group/S60Maps.mmp#L102):
     <pre>
     LANG 01 <b>00</b>
     </pre>
8) Open `sis/S60Maps_symbian9.1.pkg` and `sis/S60Maps_symbian9.2-9.4.pkg`. Add this line to both files (~line 40 - [here](https://github.com/artem78/s60-maps/blob/c87fb3297430af016c7f8c887a4e270698bc74b7/sis/S60Maps_symbian9.1.pkg#L41) and [here](
   https://github.com/artem78/s60-maps/blob/c87fb3297430af016c7f8c887a4e270698bc74b7/sis/S60Maps_symbian9.2-9.4.pkg#L44)):
   <pre>
   "$(EPOCROOT)Epoc32\data\z\resource\apps\S60Maps_0xED689B88.r<b>00</b>"		-"!:\resource\apps\S60Maps_0xED689B88.r<b>00</b>"
   </pre>
9) In `data/S60Maps.rls` ([line ~33](https://github.com/artem78/s60-maps/blob/c87fb3297430af016c7f8c887a4e270698bc74b7/data/S60Maps.rls#L34)) add this string with your language name (replace selected):
   <pre>
   #define qtn_lang_<b>yourlang</b>_name "<b>Your language name</b>"
   </pre>
   For example:
    ```
    #define qtn_lang_russian_name "Русский"
    ```
10) In `data/S60Maps.rss` ([line ~624](https://github.com/artem78/s60-maps/blob/c87fb3297430af016c7f8c887a4e270698bc74b7/data/S60Maps.rss#L625)) add string:
    <pre>
    RESOURCE TBUF r_lang_<b>yourlang</b>_name	{ buf=qtn_lang_<b>yourlang</b>_name; }
    </pre>
11) In `src/SettingsListBox.cpp` find `CLanguageListSettingItem::LoadLanguageListL()` (line 194) and add to switch-case statement [here](https://github.com/artem78/s60-maps/blob/c87fb3297430af016c7f8c887a4e270698bc74b7/src/SettingsListBox.cpp#L289) lines:
    <pre>
    case <b>ELangXXX</b>:
    		{
    		resourceId = R_LANG_<b>YOURLANG</b>_NAME; // in UPPERCASE
    		break;
    		}
    </pre>
    Replace **ELangXXX** with your value from "Constant" column in [this table](https://gist.github.com/artem78/d1a892ba0b2f4aee3787937f669f3d3e#file-symbian-s60v5-language-codes-list-tsv) for your language.
12) In `src/Utils.cpp` find `MiscUtils::LanguageToIso639Code` (line 713). To switch-case statement [here](https://github.com/artem78/s60-maps/blob/c87fb3297430af016c7f8c887a4e270698bc74b7/src/Utils.cpp#L819) add lines for return proper [2-digit Iso639 code ("Set 1" column)](https://en.wikipedia.org/wiki/List_of_ISO_639_language_codes#Table) for your language:
   <pre>
	case ELangXXX:
   		{
		aCode.Append('<b>x</b>'); // first letter (in lowercase)
		aCode.Append('<b>x</b>'); // second letter (also in lowercase)
		break;
	}		
   </pre>
13) In Carbide IDE open your `S60Maps.lXX` file properties and set encoding to UTF-8

    ![](https://i.ibb.co/VpTJmJ6z/2026-04-06-114055-2.png) ![](https://i.ibb.co/BHhj4DNz/2026-04-06-114100-2.png)

    Or just add line to the end of `.settings/org.eclipse.core.resources.prefs` file
    <pre>
    encoding//data/S60Maps.l<b>00</b>=UTF-8
    </pre>

14) [Rebuild](https://github.com/artem78/s60-maps/blob/master/docs/COMPILING.md) project in Carbide IDE.
15) Run and test that it works correctly.
16) Open `docs/README.md` and add new language to the list of available languages ([here](https://github.com/artem78/s60-maps/blob/c87fb3297430af016c7f8c887a4e270698bc74b7/docs/README.md?plain=1#L44))

    ![](https://i.ibb.co/q3XYRCYb/Screenshot-2026-07-04-at-21-28-27-artem78-s60-maps-Yet-another-maps-for-Symbian-OS.png)

17) Make pull request with all changes to [develop](https://github.com/artem78/s60-maps/tree/develop) branch.

### Example
See [this commit](https://github.com/artem78/s60-maps/commit/e1077ce2d7fff5c04ad68c63942c6608ee7a6a11) as example.