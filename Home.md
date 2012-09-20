# Семинары по эконометрике

Эконометрика, факультет экономики, 3 курс, бакалавриат, 2012-2013, ВШЭ

Жаль, что в вышке пока нет системы коротких названий курсов. Вот я заранее застолбил EM301. Раз на третьем курсе, значит 300, а раз самый важный курс --- значит 1. :)

## Компьютерное
* [Наборы данных](wiki/Datasets)
* [Используемый софт](wiki/Software)
* [Черновой R блокнот](http://rpubs.com/boris_demeshev/1180): это мой черновик. Здесь я записываю тот код, который может оказаться полезным в этом курсе. Он может работать или не работать. Может из этого получится книжка, а может и не книжка... Rpubs - это новый проект, поэтому там много косяков...

## Логи семинаров и заметки к ним 
### Семинар 2, 20.09.12. [Пролетарий, на коня!](http://calendarik.com/event/v-1919-godu-byl-vydvinut-lozung-%E2%80%9Cproletarii-na-konya%E2%80%9D)
[Контрольная работа](raw/master/kr_01/em301_kr01.pdf)

Домашнее задание:
* Установите texlive, texmaker из полного [списка добра](wiki/Software)
* В техе напишите 5 интересных фактов о себе с фотографией. Сдайте в печатном виде или отправьте по электронной почте.

Если не знаете, с чего начать, то смотрите [примеры на латехе](https://github.com/bdemeshev/pr201/wiki/latex_examples) 

### Семинар 1, 13.09.12. С днём рождения, [Клара Шуман](http://en.wikipedia.org/wiki/Clara_Schumann)!

Повторение линейной алгебры:
* Определение следа, свойства следа матрицы
* Определение собственных чисел, собственных векторов

Метод наименьших квадратов (МНК), ordinary least squares (OLS).

Есть $n$ наблюдений, $Y_1$, ..., $Y_n$. Есть модель, которая даёт прогнозы, $\hat{Y}_1$, ..., $\hat{Y}_n$. МНК советует выбирать параметры модели, чтобы минимизировать $\sum (Y_i-\hat{Y}_i)^2$.

Нахождение оценок методом наименьших квадратов (МНК):
* $\hat{Y}_i=\hat{\beta}X_i$
* $\hat{Y}_i=\hat{\beta}$
* Два слитка взвешивали на весах с большой погрешностью. Слиток А --- 500 грамм, слиток Б --- 400 грамм, слитки А и Б --- 800 грамм. Оцените вес каждого слитка.

Домашнее задание:
* Подготовка к контрольной, список [тем](raw/master/em301_ht1.txt)
* Установите R и R-studio из полного [списка добра](wiki/Software) 
* Дорешайте семинарскую задачу про взвешивание слитков

### Семинар 2


### Материалы ко всем семинарам:
* [Заметки](raw/master/em301_theory.pdf)
* [Зародыш задачника](raw/master/em1_pset/em1_pset.pdf)

## Литература и ссылки

* [Официальная программа](http://www.hse.ru/edu/courses/34461507.html) курса
* Программа [моей мечты](wiki/dream_econometrics)
* Секретная [формула](blob/master/em301_grade_system.txt) расчёта оценки

### Правильное отношение к научным исследованиям:
* Аркадий и Борис Стругацкие, Понедельник начинается в субботу
* Douglas Adams, Hitchhiker's guide to the galaxy

### Конспекты вышкинского курса:
* [Заметки Ивана Назарова](https://github.com/bdemeshev/em301/blob/master/hse_notes/nazarov,%20emetrix-summary.pdf?raw=true)
* [Конспект Андрея Костырки лекций Г.Г. Канторовича](https://github.com/bdemeshev/em301/blob/master/hse_notes/kantorovich,%20lectures%20by%20kostyrka.pdf?raw=true)
* [Конспект Андрея Костырки семинаров А.А. Мамонтова](https://github.com/bdemeshev/em301/blob/master/hse_notes/mamontov,%20seminars%20by%20kostyrka.pdf?raw=true)


### Эконометрика, free books
* Michael Creel, [Econometric lecture notes](http://econpapers.repec.org/paper/aubautbar/575.03.htm): graduate level
* Bruce Hansen, [Econometrics](http://www.ssc.wisc.edu/~bhansen/econometrics/): graduate level
* John Stachurski, [First course on econometric theory](http://johnstachurski.net/personal/emet_book.html): graduate level (?)

### Форумы, где спросить совет...
* [stats.stackexchange.com](http://stats.stackexchange.com) - по статистике
* [maths.stackexchange.com](http://maths.stackexchange.com) - по студенческой математике
* [stackoverflow.com](http://stackoverflow.com) - по программированию
* [tex.stackexchange.com](http://tex.stackexchange.com) - по Теху
 


### Книжки по R, free
* Rob Kabacoff, [Quick R](http://www.statmethods.net/)
* Farnsworth, [Econometrics in R](http://cran.r-project.org/doc/contrib/Farnsworth-EconometricsInR.pdf)
* [Cookbook for R](http://wiki.stdout.org/rcookbook/)
* Patrick Burns, [The R inferno](http://www.burns-stat.com/pages/Tutor/R_inferno.pdf), Книжка с картинками Ботичелли!
* [Introduction to R](http://cran.r-project.org/doc/manuals/R-intro.pdf), Введение с официального сайта

### Отдельные аспекты R
* Анализируем Twitter при помощи R, [хабр](http://habrahabr.ru/post/140093/)
* [Beanplot](http://www.jstatsoft.org/v28/c01/paper): A Boxplot Alternative for Visual Comparison of Distributions. Кстати, он и в питоновских statsmodels есть[.](http://statsmodels.sourceforge.net/devel/generated/statsmodels.graphics.boxplots.beanplot.html).
* [MLE in R](http://www.stat.umn.edu/geyer/5931/mle/mle.pdf): метод максимального правдоподобия
* [Google R style guide](http://google-styleguide.googlecode.com/svn/trunk/google-r-style.html) - руководство по оформлению кода на R от Гугла

### Для тех, кто хочет сбежать из буржуйский пакетов на Свободу R:
* [Matlab/R Reference](http://www.math.umaine.edu/~hiebeler/comp/matlabR.pdf), David Hiebeler: соответствие команд R и matlab. 
* [Exploring data, R-Stata](http://dss.princeton.edu/training/RStata.pdf): загрузка и первичный анализ данных, соответствие команд в R и Stata   

### Прочие книжки

(можно купить или найти в чёрном-чёрном Интернете, gen.lib.rus.ec):
* Freedman, Statistical models

### Разное
* [Гимн-памятка](raw/master/hymn_reminder_econometrix.txt) эконометристу (коллектив авторов)


## Лицензия
Созданные мной для данного курса материалы распространяются по лицензии [Creative Commons Attribution-NonCommercial-ShareAlike](http://creativecommons.org/licenses/by-nc-sa/3.0/deed.ru)