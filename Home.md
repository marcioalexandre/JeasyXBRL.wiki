![](https://marcioalexandre.files.wordpress.com/2015/09/jeasyxbrl_short.jpg)

$Documentation{ [ [jeasyXBRL-0.1 ](https://marcioalexandre.files.wordpress.com/2015/10/marciosilva_documentation_betaversion0-1.pdf) ] , [ jeasyXBRL-0.2 (soon) ] , [ jeasyXBRL-0.3 (soon) }

$Website{ [ [jeasyXBRL0.1 ](https://github.com/marcioalexandre/JeasyXBRL/wiki/jeasyXBRL0.1%28beta%29) ] , [ [jeasyXBRL0.2 ](https://github.com/marcioalexandre/JeasyXBRL/wiki/jeasyXBRL0.2%28beta%29) ] }

$JavaFile{ [ [jeasyxbrl-0.3.jar](http://sourceforge.net/projects/xbrlframework/files/JeasyXBRL/) ] - It's recommended the last version - }

jeasyXBRL is a java-based XBRL library which allows in-memory processing of financial data presented in native XML documents.

This approach is very interesting for ETL (extract, tranform, load) processing, OLAP and Data Mining techniques, in which a high performance is a very important point. There are no limits for how you can use it, this library provides every financial data in memory (from XBRL taxonomy), and you can manipulate these data as you want, as easy as an object-oriented java class.

For using (through python project), you just have to inform the XBRL files you'd like to handle so, and use some easyXBRL methods, as folling link: https://github.com/marcioalexandre/JeasyXBRL/blob/master/src/sample/index.java/index.py.

Below it's easy to understand how you can work with easyXBRL:

![](https://marcioalexandre.files.wordpress.com/2015/10/jeasyxbrl-0-3.jpg?w=320&h=446)

**XBRL Multidimensional data (in memory):**

These libraries return to computer memory a multidimensional data (following figure) based on XBRL data from native files. It is fundamental to know about the structure of these data for consuming them in your system. Then, jeasyXBRL returns a (or a list of) XBRL Instance, in which has all its elements. Each element has no one or many label linkbases.

*
![](https://marcioalexandre.files.wordpress.com/2015/10/easyxbrl015_jeasyxbrl02_data.jpg)

**
![](https://marcioalexandre.files.wordpress.com/2015/10/o4x-data-0-3.jpg?w=599&h=442)
