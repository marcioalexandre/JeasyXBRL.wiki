![](https://marcioalexandre.files.wordpress.com/2015/09/jeasyxbrl_short.jpg)

[jeasyXBRL Documentation 0.1](https://marcioalexandre.files.wordpress.com/2015/10/marciosilva_documentation_betaversion0-1.pdf)

JeasyXBRL-0.1(beta) (or J-easyXBRL) is a java-based library which allows in-memory processing of financial data presented in native XML documents. 

This approach is very interesting for ETL (extract, tranform, load) processing, OLAP and Data Mining techniques, in which a high performance is a very important point. There are no limits for how you can use it, this library provides every financial data in memory (from XBRL taxonomy), and you can manipulate these data as you want, as easy as a object-oriented java class.

For using (through any java project), you just have to inform the XBRL files you'd like to handle so, and use some j-easyXBRL methods. You can see how to use in the sample directory.

Following figure, it's possible to see how much time (milliseconds) the j-easyLibrary load every accounting/financial elements which are contained in a XBRL instance and its Label linkbase.

[![](https://xbrlframework.files.wordpress.com/2015/09/jeasyxbrl_screenshot.jpg)](https://marcioalexandre.files.wordpress.com/2015/09/jeasyxbrl_screenshot.jpg)

Following imagem, it is possible to see how you can laod the native financial (XBRL) files through JeasyXBRL. The JeasyXBRL has a method for printing every XBRL data, however this method is just for java developer tests the integration of his application with JeasyXBRL library.

[![](https://marcioalexandre.files.wordpress.com/2015/09/jeasyxbrl_code1.jpg)](https://marcioalexandre.files.wordpress.com/2015/09/jeasyxbrl_code1.jpg)

