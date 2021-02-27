If you want to add new language to this software, this guide describes you how to do this.

# Easy method

If you are not a Symbian developer, just make copy of [data/S60Maps.l01](https://github.com/artem78/s60-maps/raw/master/data/S60Maps.l01) file and translate all strings in double quotes. Make sure you saved file in UTF-8 encoding and send it to me.

# A bit harder method

1) First you need to know your language two-digit code. You can get it from [this table](https://gist.github.com/artem78/8604e273009538edbde51243cd8677b5). (For example: for Russian code is 16.)
1) Make copy of [data/S60Maps.l01](https://github.com/artem78/s60-maps/raw/master/data/S60Maps.l01) file with new extension with your language code (for example: for Russian `S60Maps.l16`).
1) Open file in UTF-8 encoding. Add string `CHARACTER_SET UTF8` as you can see on screenshot below.
![](https://i.ibb.co/5FYKgN5/20210109-221823-2.png)
1) Translate all strings in double quotes started with `#define` keyword.
1) Open `data/S60Maps.loc` file and add these lines (replace 16 with your language code):
```
#ifdef LANGUAGE_16
#include "S60Maps.l16"
#endif
```
1) Open `group/S60Maps.mmp` and add you language code here (line 33):
```
START RESOURCE S60Maps.rss
	HEADER
	TARGET S60Maps_0xED689B88
	TARGETPATH resource\apps
	LANG 01 16      <----------
END
```
and here (line 86):
```
LANG 01 16
```
1) Open `sis/S60Maps.pkg` and add this line:
```
"$(EPOCROOT)Epoc32\data\z\resource\apps\S60Maps_0xED689B88.r16"		-"!:\resource\apps\S60Maps_0xED689B88.r16"
```
1) Rebuild project in Carbide IDE.
1) Run and test that that it works fine.
1) Make pull request.

See [this commit](https://github.com/artem78/s60-maps/commit/48adc77a4e2ce44ce7ef9dba390cd4eb57fa4a68) as example.