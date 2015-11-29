# СтRаница пRо R


## [Почему R?](http://r4stats.com/articles/popularity/) Да [кто его использует?](http://blog.revolutionanalytics.com/2014/05/companies-using-r-in-2014.html)
Сегодня R - это лучший пакет для математической статистики и эконометрики в обозримой части Вселенной.

## Цикл маленьких заметок по R

* [01. Работа с качественными переменными](http://rpubs.com/boris_demeshev/r_cycle_01)
* [02. Апельсины и простая регрессия](http://rpubs.com/boris_demeshev/r_cycle_02)
* [03. Логит и пробит модели](http://rpubs.com/boris_demeshev/r_cycle_03)
* [04. Визуализация результатов logit регрессии](http://rpubs.com/boris_demeshev/r_cycle_04)
* [05. Мультиколлинеарность](http://rpubs.com/boris_demeshev/r_cycle_05)
* [06. Метод главных компонент](http://rpubs.com/boris_demeshev/r_cycle_06)
* [07. Квантильная регрессия](http://rpubs.com/boris_demeshev/r_cycle_07)
* [08. R --- веселый калькулятор](http://rpubs.com/boris_demeshev/r_cycle_08) 
* [09. Панельные данные](http://rpubs.com/boris_demeshev/r_cycle_09)
* [10. Дифференциальные уравнения](http://rpubs.com/boris_demeshev/r_cycle_10)
* [11. Метод опорных векторов](http://rpubs.com/boris_demeshev/r_cycle_11)
* [12. Гетероскедастичность](http://rpubs.com/boris_demeshev/r_cycle_12)
* [13. Парсинг](http://rpubs.com/boris_demeshev/r_cycle_13)
* [14. Карты](http://rpubs.com/boris_demeshev/r_cycle_14)
* [15. MCMC для простых моделей](http://rpubs.com/boris_demeshev/r_cycle_15)
* [16. Смешные xkcd-графики](http://rpubs.com/boris_demeshev/r_cycle_16) Хм! Тут в самую тему непараметрическая регрессия!
* [17. Метод максимального правдоподобия](http://rpubs.com/boris_demeshev/r_cycle_17)
* [18. Преобразования данных](http://rpubs.com/boris_demeshev/r_cycle_18)
* [19. Облачные вычисления с R](http://rpubs.com/boris_demeshev/r_cycle_19)
* [20. Создание своего пакета R](http://rpubs.com/boris_demeshev/r_cycle_20)
* [21. Байесовские VAR модели](http://rpubs.com/boris_demeshev/r_cycle_21)
* [22. Случайный лес](http://rpubs.com/boris_demeshev/r_cycle_22)
* [xx. Мелочи жизни](https://github.com/bdemeshev/em301/wiki/little_tricks): русская кодировка, научная запись и другие проблемки

## Установка связки R-R-studio-Latex

#### [Windows](R_install_win)

#### [Macos](R_install_mac)

#### [Linux](R_install_linux)

#### Настройка
  * Запустите `RStudio`. В разделе `Tools` --- `Global Options` --- `Sweave` --- "Weave .Rnw files using" выберите `knitr`.
  * Установите джентельменский набор пакетов выполнив команду:
```r
install.packages(c("vcd","ggplot2","knitr","xtable","texreg","lmtest",
"sandwich","erer","dplyr", "readxl", "reshape2","RCurl","RSelenium",
"XML","jsonlite","quantmod","lubridate","stringr", "tidyr"))
```
Бегущие красные надписи не означают ошибок, признаком ошибки является только явное сообщение `Error`. Если пакеты почему-то не желают ставится, то можно попробовать запустить просто R и там набрать `install.packages(...)`. Под Windows для установки пакетов может потребоваться запуск Rstudio от имени администратора (кликнуть правой кнопкой мыши, выбрать "Запуск от имени администратора").
  * Перезапустите R-studio

#### Проверка
  * Скачать данный [rnw_simple_demo.Rnw](https://github.com/bdemeshev/em301/raw/master/2013/sem_01_rnw_demo/rnw_simple_demo.Rnw). Для этого кликнуть по нему правой кнопкой мышки, "сохранить как".
  * Из R-studio открыть этот .Rnw файл.
  * Если под Windows кириллические буквы не видны, то: File-Reopen with encoding. Поставить обе галки (Show all endodings, Set as default). Выбрать кодировку utf8. Нажать ОК. 
  * Кликнуть compile pdf. Если всё было сделано верно, то через некоторое время получится pdf файл.

## Книжки по R, free
* Алексей Шипунов [Наглядная статистика. Используем R](http://ashipunov.info/shipunov/school/books/rbook.pdf)
* Rob Kabacoff, [Quick R](http://www.statmethods.net/)
* Farnsworth, [Econometrics in R](http://cran.r-project.org/doc/contrib/Farnsworth-EconometricsInR.pdf)
* [Cookbook for R](http://wiki.stdout.org/rcookbook/)
* Patrick Burns, [The R inferno](http://www.burns-stat.com/pages/Tutor/R_inferno.pdf), Книжка с картинками Ботичелли!
* [Introduction to R](http://cran.r-project.org/doc/manuals/R-intro.pdf), Введение с официального сайта

## Отдельные аспекты R
* Примеры анализа данных в R, stata, spss, mplus: [Digital Research](http://www.ats.ucla.edu/stat/dae/)
* [Matlab/R Reference](http://www.math.umaine.edu/~hiebeler/comp/matlabR.pdf), David Hiebeler: соответствие команд R и matlab. 
* [Exploring data, R-Stata](http://dss.princeton.edu/training/RStata.pdf): загрузка и первичный анализ данных, соответствие команд в R и Stata   
* Анализируем Twitter при помощи R, [хабр](http://habrahabr.ru/post/140093/)
* [Beanplot](http://www.jstatsoft.org/v28/c01/paper): A Boxplot Alternative for Visual Comparison of Distributions.
* [MLE in R](http://www.stat.umn.edu/geyer/5931/mle/mle.pdf): метод максимального правдоподобия
* [Google R style guide](http://google-styleguide.googlecode.com/svn/trunk/google-r-style.html) - руководство по оформлению кода на R от Гугла
* [Warning about warnings](http://www.r-bloggers.com/a-warning-about-warning/)
* Рисование [карт](https://github.com/bdemeshev/em301/wiki/maps) (переделать в заметки цикла)
* [Reproducible research](https://github.com/bdemeshev/em301/wiki/RR) (переделать в заметки цикла)
* Gaston Sanchez, [Handling and Processing Strings in R](http://gastonsanchez.com/Handling_and_Processing_Strings_in_R.pdf)

## Великолепные виньетки:
* [vars](http://cran.r-project.org/web/packages/vars/vignettes/vars.pdf), векторные авторегрессии, есть вольный пересказ [по-русски](http://rpubs.com/rakhab/9941)
* [dplyr](http://cran.rstudio.com/web/packages/dplyr/vignettes/introduction.html) манипуляции с данными
* [sandwich](http://cran.r-project.org/web/packages/sandwich/vignettes/sandwich.pdf) борьба с гетероскедастичностью и заклинания HC0, HC1, HC2, ...
* [plm](http://cran.r-project.org/web/packages/plm/vignettes/plm.pdf) панельные модели в R 
* [ggmap](http://journal.r-project.org/archive/2013-1/kahle-wickham.pdf) рисуем карты
* [vcd](http://cran.r-project.org/web/packages/vcd/vignettes/strucplot.pdf) полезные графики для качественных переменных






## R online
* [datajoy](https://www.getdatajoy.com/) Он-лайн R и python
* [OpenCPU: knitr](https://public.opencpu.org/ocpu/library/markdownapp/www/)
* [http://pbil.univ-lyon1.fr/Rweb/](http://pbil.univ-lyon1.fr/Rweb/)
* [Sage cloud](https://cloud.sagemath.com/)
* [http://www.rseek.org](http://www.rseek.org) Специализированный поиск от гугла по R тематике

## Видео
* Видео-лекции курса Computing for Data Analysis: [неделя 1](http://www.youtube.com/playlist?list=PLjTlxb-wKvXNSDfcKPFH2gzHGyjpeCZmJ), [неделя 2](http://www.youtube.com/playlist?list=PLjTlxb-wKvXNnjUTX4C8IeIhPBjPkng6B), [неделя 3](http://www.youtube.com/playlist?list=PLjTlxb-wKvXOzI2h0F2_rYZHIXz8GWBop), [неделя 4](http://www.youtube.com/playlist?list=PLjTlxb-wKvXOdzysAE6qrEBN_aSBC0LZS). Сам курс доступен на [coursera.org](http://www.coursera.org)

### Джентельменский набор пакетов:
* Графики:
    * vcd - мозаичный графики для таблиц сопряженности
    * ggplot2 - грамматика графиков, еще интересный пакет --- lattice
* Интеграция с latex
    * knitr - грамотное программирование (комбинирование R и Latex, R и markdown, ...)
    * xtable - перевод таблиц и матриц в латех
    * texreg - создание табличек для сравнения нескольких моделей
* эконометрика
    * lmtest - дополнительные тесты для линейных моделей (Breusch-Pagan etc)
    * sandwich - HAC-оценки для ковариационной матрицы коэффициентов
    * plm - панельные данные
    * erer - подборка пакетов для эконометриста
    * rugarch - множество варианто GARCH моделей
    * mfx - предельные эффекты в логит и прочих моделях
* Манипуляции с данными:
    * dplyr - data manipulation
    * tidyr - первичная обработка сырых данных
    * reshape2 - крокодилы бывают длинные и широкие
    * readxl - чтение/запись экселевских файлов 
* Парсить веб:
    * RСurl - загружать странички
    * RSelenium - управлять браузером
    * XML - working with xml
    * jsonlite - преобразовывать формат JSON
    * quantmod - загрузка цен акций с гугла/yahoo и пр
* приятные мелочи
    * lubridate - удобная работа с датами
    * stringr - удобная работа со строками
    * readr - стандартизация чтения стандартных файлов

