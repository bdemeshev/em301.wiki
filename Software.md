Для курса EM301 вероятно нужны: Gretl, R, R-studio, Texlive, Texmaker

Для курса PR201 вероятно нужны: R, R-studio, Texlive, Texmaker

### Отдельные странички:
* [пRо R](https://github.com/bdemeshev/em301/wiki/R)
* [LaTeX](https://github.com/bdemeshev/pr201/wiki/latex_examples)
* [python](https://github.com/bdemeshev/em301/wiki/python)
 
### Soft

* [Gretl](http://gretl.sourceforge.net/), программа для эконометрических расчётов с графическим интерфейсом, есть встроенный язык программирования hansl
* [R project](http://www.r-project.org/), язык программирования ориентированный на статистику, эконометрику и т.д. Маньяки ставят [R на андроид](http://rwiki.sciviews.org/doku.php?id=getting-started:installation:android). 
* [R-studio](http://rstudio.org/), удобная графическая оболочка для R.
После установки R имеет смысл поставить дополнительные пакеты:
    * vcd - мозаичный графики для таблиц сопряженности
    * ggplot2 - улучшенные графики
    * knitr - грамотное программирование (комбинирование R и Latex, R и markdown, ...)
    * quantmod - скачивание данных с yahoo.finance, google.finance и т.д.
    * plyr - data manipulation
    * RODBC, RMySQL - working with databases 
    * sqldf - working with databases
    * lattice - graphics
    * zoo - time series
    * Hmisc/rms - всякая мелочь
    * Rcurl - working with web pages
    * XML - working with xml
    * rjags - интеграция R с JAGS
* [JAGS](http://mcmc-jags.sourceforge.net/) - реализация алгоритма Гиббса c R-подобных синтаксисом
* [STAN](http://mc-stan.org/) - аналог JAGS для моделей с большой размерностью, реализация алгоритма Гиббса с C-подобным синтаксисом
* [Texlive](http://www.tug.org/texlive/), обязательно выбирать full-scheme при инсталляции! Latex - это самое лучшее для вёрстки математических документов! Владельцы mac'ов могут вместо Texlive ставить [mactex](http://www.tug.org/mactex/). Под windows можно заменить Texlive на [miktex](http://miktex.org/).
* [Texmaker](http://www.xm1math.net/texmaker/), удобная графическая оболочка для Latex 
* [Python](http://www.python.org/), самый перспективный для научных целей язык программирования общего назначения.
После установки Python имеет смысл поставить дополнительные пакеты:
    * ipython - удобная интерактивная среда для работы
    * numpy - работа с матрицами
    * scipy - научные функции
    * matplotlib.pyplot - графика
    * statsmodels.api - оценка статистических моделей
    * pandas - работа с массивами данных
    * pymc - алгоритмы MCMC на питоне
    * [pweave](http://mpastell.com/pweave/) - комбинирование Latex и Python
* [Sage](http://www.sagemath.org/) - комбинация всех открытых математических пакетов под python
* [git](http://git-scm.com/) и [mercurial](http://mercurial.selenic.com/) - лучшие динамические системы контроля версий. Можно выбрать любую.
* [smartgit](http://www.syntevo.com/smartgit/index.html), - одна из графических оболочек к системе контроля версий
* [Geogebra](http://www.geogebra.org/cms/), динамические графики, геометрия
* [Gnumeric](http://projects.gnome.org/gnumeric/) - электронная таблица: быстро, простой интерфейс, бесплатно, больше статистических функций
* [Lyx](http://www.lyx.org/) - редактор текстов с латехом за кадром
* [Pandoc](http://johnmacfarlane.net/pandoc/) - преобразование документов между разными форматами (latex, html, md, ReST, ...)
* [Octave](http://www.gnu.org/software/octave/) - бесплатная замена matlab. Не рекомендую matlab вообще, но может кому пригодится
* [Jmulti](http://www.jmulti.de/) - ещё одна open-source программа для анализа временных рядов, но она давно не обновлялась


### Web сервисы:
* [dropbox.com](http://dropbox.com) - синхронизирует одну папку с интернет-хранилищем
* [drive.google.com](http://drive.google.com) - хранилище файлов и совместный доступ к документам
* [gist.github.com/](https://gist.github.com/) - быстро копируем текст в интернет
* [bit.ly](https://bitly.com/) - один из сервисов сокращения ссылок

### Точка зрения

Принципиально использую только открытый бесплатный софт, по возможности кросс-платформенный. Считаю, что использование проприетарного софта в научных исследованиях разобщает людей и делает исследования трудно воспроизводимыми. Пока не поздно, сотрите Windows и поставьте Linux :) Если не знаете какой Linux выбрать, то берите [ubuntu](http://www.ubuntu.com/). Если уже есть мак, то так и быть можно оставить :)


