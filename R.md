.
СтRаница пRо R
==============

### [Почему R?](http://r4stats.com/articles/popularity/)

### Установка R
* [R project](http://www.r-project.org/), язык программирования ориентированный на статистику, эконометрику и т.д.
* [R-studio](http://rstudio.org/), удобная графическая оболочка для R.
* Важно! Устанавливайте R и R-studio в папку без русских букв! Особенно велик риск этой ошибки под windows с русским логином! Сделайте английский логин пока не поздно, но если уже поздно, то хотя бы ставьте программы в английские папки! Описание проблемы ["The R session had a fatal error"](http://support.rstudio.org/help/discussions/problems/3813-fatal-error)

### Книжки по R, free
* Rob Kabacoff, [Quick R](http://www.statmethods.net/)
* Farnsworth, [Econometrics in R](http://cran.r-project.org/doc/contrib/Farnsworth-EconometricsInR.pdf)
* [Cookbook for R](http://wiki.stdout.org/rcookbook/)
* Patrick Burns, [The R inferno](http://www.burns-stat.com/pages/Tutor/R_inferno.pdf), Книжка с картинками Ботичелли!
* [Introduction to R](http://cran.r-project.org/doc/manuals/R-intro.pdf), Введение с официального сайта

### Отдельные аспекты R
* Анализируем Twitter при помощи R, [хабр](http://habrahabr.ru/post/140093/)
* [Beanplot](http://www.jstatsoft.org/v28/c01/paper): A Boxplot Alternative for Visual Comparison of Distributions.
* [MLE in R](http://www.stat.umn.edu/geyer/5931/mle/mle.pdf): метод максимального правдоподобия
* [Google R style guide](http://google-styleguide.googlecode.com/svn/trunk/google-r-style.html) - руководство по оформлению кода на R от Гугла
* [Warning about warnings](http://www.r-bloggers.com/a-warning-about-warning/)
* Рисование [карт](https://github.com/bdemeshev/em301/wiki/maps)
* [Reproducible research](https://github.com/bdemeshev/em301/wiki/RR)
* Примеры анализа данных в R, stata, spss, mplus: [Digital Research](http://www.ats.ucla.edu/stat/dae/)


### Мои 5 копеек
* R как калькулятор: [pdf](https://github.com/bdemeshev/pr201/raw/master/sem1_intro_R.pdf), [Rnw](https://github.com/bdemeshev/pr201/raw/master/sem1_intro_R.Rnw)
* R^2 и прочее, что можно вытащить из регрессии: [Rpubs](http://rpubs.com/boris_demeshev/2624), [Rmd](https://github.com/bdemeshev/em301/raw/master/regression_in_R.Rmd)
* [Мелочи жизни](https://github.com/bdemeshev/em301/wiki/little_tricks): русская кодировка, научная записи и другие проблемки

### Для тех, кто хочет сбежать из буржуйский пакетов на Свободу R:
* [Matlab/R Reference](http://www.math.umaine.edu/~hiebeler/comp/matlabR.pdf), David Hiebeler: соответствие команд R и matlab. 
* [Exploring data, R-Stata](http://dss.princeton.edu/training/RStata.pdf): загрузка и первичный анализ данных, соответствие команд в R и Stata   

### R online
* OpenCPU: [knitr](https://public.opencpu.org/userapps/jun9/knitr/)
* [http://pbil.univ-lyon1.fr/Rweb/](http://pbil.univ-lyon1.fr/Rweb/)
* [http://www.rseek.org](http://www.rseek.org) Специализированный поиск от гугла по R тематике

### Видео
* Видео-лекции курса Computing for Data Analysis: [неделя 1](http://www.youtube.com/playlist?list=PLjTlxb-wKvXNSDfcKPFH2gzHGyjpeCZmJ), [неделя 2](http://www.youtube.com/playlist?list=PLjTlxb-wKvXNnjUTX4C8IeIhPBjPkng6B), [неделя 3](http://www.youtube.com/playlist?list=PLjTlxb-wKvXOzI2h0F2_rYZHIXz8GWBop), [неделя 4](http://www.youtube.com/playlist?list=PLjTlxb-wKvXOdzysAE6qrEBN_aSBC0LZS). Сам курс доступен на [coursera.org](http://www.coursera.org)

### Рекомендуемые дополнительные пакеты:
* Графики:
    * vcd - мозаичный графики для таблиц сопряженности
    * ggplot2 - улучшенные графики
    * lattice - graphics
* Интеграция с latex
    * knitr - грамотное программирование (комбинирование R и Latex, R и markdown, ...)
    * xtable - перевод таблиц и матриц в латех
    * apsrtable - создание табличек для сравнения нескольких моделей
* lmtest - дополнительные тесты для линейных моделей (Breusch-Pagan etc)
* sandwich - HAC-оценки для ковариационной матрицы коэффициентов
* plyr - data manipulation
* RODBC, RMySQL - working with databases 
* sqldf - working with databases
* zoo - time series
* Hmisc/rms - всякая мелочь
* Rcurl - working with web pages
* XML - working with xml
* rjags - интеграция R с JAGS

### Установка дополнительных пакетов для R
* Убеждаемся, что есть Интернет
* Запускаем R
* Изнутри R ставим нужный пакет, `install.packages('name_of_package')` 

В линуксе/на маке для установки пакетов лучше запускать R с правами администратора, `sudo R`

