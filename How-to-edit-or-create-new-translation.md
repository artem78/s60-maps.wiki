_**TODO: update instruction**_

If you want to add new language to this software or edit existing one, this guide describes you how to do this.

# Overview

Program language depends on language choosed in phone`s settings. If it not found, system try to find similar one or English will be used.

All localization files located in [data](https://github.com/artem78/s60-maps/tree/master/data) directory and have names like `S60Maps.lxx` where `xx` 2 or 3 digit language code.

Now we have these translations with various status of completion:

|  Filename  |        Language        |             Translated strings            |Translated up to the version|
|------------|------------------------|-------------------------------------------|----------------------------|
| S60Maps.l01|       UK English       |62/62  ![](https://geps.dev/progress/100.0)|    **v1.20.1 (Latest)**    |
| S60Maps.l04|   Castellano - España  |62/62  ![](https://geps.dev/progress/100.0)|    **v1.20.1 (Latest)**    |
| S60Maps.l05|         Italian        |62/62  ![](https://geps.dev/progress/100.0)|    **v1.20.1 (Latest)**    |
| S60Maps.l13|       Portuguese       | 36/62  ![](https://geps.dev/progress/58.1)|           v1.9.1           |
| S60Maps.l16|         Russian        |62/62  ![](https://geps.dev/progress/100.0)|    **v1.20.1 (Latest)**    |
| S60Maps.l27|        PL Polish       | 36/62  ![](https://geps.dev/progress/58.1)|           v1.9.1           |
| S60Maps.l44|         Catalan        | 60/62  ![](https://geps.dev/progress/96.8)|            v1.19           |
| S60Maps.l57|         Hebrew         | 14/62  ![](https://geps.dev/progress/22.6)|            v1.3            |
| S60Maps.l83|Español - Hispanoamérica|62/62  ![](https://geps.dev/progress/100.0)|    **v1.20.1 (Latest)**    |
| S60Maps.l93|        Ukrainian       | 36/62  ![](https://geps.dev/progress/58.1)|           v1.9.1           |
|S60Maps.l103|        Galician        | 36/62  ![](https://geps.dev/progress/58.1)|           v1.9.1           |

*(Data updated at 2026-04-07)*


You can update any of them or add new one.

# Adding new translation
## Easy method

If you are not a <!--Symbian--> developer, just make copy of [data/S60Maps.l01](https://github.com/artem78/s60-maps/raw/master/data/S60Maps.l01) file and translate all strings in double quotes. Save file in UTF-8 encoding and [send it to me](mailto:megabyte1024@ya.ru?subject=s60maps%20translation).

## More complex method

1) First you need to know numeric code for your language. You can get it from [s60v3](https://gist.github.com/artem78/8604e273009538edbde51243cd8677b5) or [s60v5](https://gist.github.com/artem78/d1a892ba0b2f4aee3787937f669f3d3e) lists. For example: for Russian language code is 16.
2) Make copy of [data/S60Maps.l01](https://github.com/artem78/s60-maps/raw/master/data/S60Maps.l01) file with your language code in extension (for example: for Russian filename will be `S60Maps.l16`).
3) Open file in text editor (Notepad++ or what you like) in UTF-8 encoding. Add string `CHARACTER_SET UTF8` before string definitions.<br>
![](https://i.ibb.co/5FYKgN5/20210109-221823-2.png)
4) Translate all strings in double quotes in lines started with `#define` keyword.
5) Make sure your file in **UTF-8** charset and save it<br>
![](https://i.ibb.co/F47zKmpK/20251214-131342.png)
6) Open `data/S60Maps.loc` file and add these lines (at this place and futher replace **16** with your language code):
<pre>
#ifdef LANGUAGE_<b>16</b>
#include "S60Maps.l<b>16</b>"
#endif
</pre>
7) Open `group/S60Maps.mmp` and add your language code in two places:
* In line 33:
<pre>
START RESOURCE S60Maps.rss
	HEADER
	TARGET S60Maps_0xED689B88
	TARGETPATH resource\apps
	LANG 01 <b>16</b>
END
</pre>
* And in line 88:
<pre>
LANG 01 <b>16</b>
</pre>
8) Open `sis/S60Maps.pkg` and add this line:
<pre>
"$(EPOCROOT)Epoc32\data\z\resource\apps\S60Maps_0xED689B88.r<b>16</b>"		-"!:\resource\apps\S60Maps_0xED689B88.r<b>16</b>"
</pre>
9) [Rebuild](https://github.com/artem78/s60-maps/blob/master/docs/COMPILING.md) project in Carbide IDE.
10) Run and test that it works correctly.
11) Make pull request to [develop](https://github.com/artem78/s60-maps/tree/develop) branch.

### Example
See [this commit](https://github.com/artem78/s60-maps/commit/e1077ce2d7fff5c04ad68c63942c6608ee7a6a11) as example.