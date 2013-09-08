# Семинары по эконометрике

Эконометрика, факультет экономики, 3 курс, бакалавриат, 2013-2014, ВШЭ

Жаль, что в вышке пока нет системы коротких названий курсов. Вот я заранее застолбил EM301. Раз на третьем курсе, значит 300, а раз самый важный курс --- значит 1. :)

## Компьютерное
* [Наборы данных](wiki/Datasets)
* [Про R](https://github.com/bdemeshev/em301/wiki/R)
* [LaTeX](https://github.com/bdemeshev/pr201/wiki/latex_examples) 
* [Весь используемый софт](wiki/Software)

## Материалы ко всем семинарам:
* [Отдельные сюжеты](raw/master/em301_theory.pdf). Разные сюжеты, на которые хотелось бы обратить внимание.
* [Зародыш задачника](raw/master/em1_pset/em1_pset.pdf). Если непонятно условие какой-нибудь задачи, то смело пишите вопрос на boris.demeshev@gmail.com.
* Текущие оценки [гр. 3107 и 311i](https://docs.google.com/spreadsheet/pub?key=0Aj303DNq-IgedGpxU0xJSXlnNFpEYWlrZVYtMk9ZSHc&output=html)
* [Видео-записи](https://vimeo.com/album/2517754) семинаров

## Логи семинаров

### Семинар 1. 5 сентября, 36 лет назад запущен Voyager-1, [Pale Blue Dot](http://ru.wikipedia.org/wiki/Pale_Blue_Dot)
* Метод наименьших квадратов
* Задачи: Взвешиваем два слитка, Оцениваем температуру за окном, Несколько человек сидящих в ряд оценивают расстояние от своего носа до окна
* Строим график акций Гугла: [.Rnw, windows](https://github.com/bdemeshev/em301/raw/master/2013/sem_01_rnw_demo/rnw_simple_demo_win.Rnw)-версия, [.Rnw, mac/linux](https://github.com/bdemeshev/em301/raw/master/2013/sem_01_rnw_demo/rnw_simple_demo.Rnw)-версия, готовый [.pdf](https://github.com/bdemeshev/em301/raw/master/2013/sem_01_rnw_demo/rnw_simple_demo.pdf)
  * Файл .Rnw нужно сохранить целиком, кликнув на нём правой кнопкой мышки
  * Открыть сохраненный .Rnw файл в R-studio
  * Если всё сделано установлено правильно, то при нажатии "Compile pdf" должен выйти .pdf файл.
* Набор для творчества! [.Rnw, windows](https://github.com/bdemeshev/em301/raw/master/rnw_template/rnw_template_win.Rnw)-версия или [.Rnw, mac/linux](https://github.com/bdemeshev/em301/raw/master/rnw_template/rnw_template.Rnw)-версия.
* Поставить: 
  * Windows: R, R-studio, Miktex, Texmaker
  * Mac: R, R-studio, Mactex, Texmaker
  * Linux: R, R-studio, Texlive, Texmaker
  * При установке Miktex/Mactex/Texlive выбирать опцию FULL install.
  * При установке Miktex в опции "Load packages on the fly" поставить Yes.
  * Все программы ставить в папки, НЕ содержащие русских букв. Если имя пользователя написано кириллицей, то его лучше сменить.
  * На всякий случай, [все ссылки](wiki/Software)
* Настройка:
  * Запускаем R-studio
  * Ставим дополнительные пакеты knitr, quantmod, ggplot2 (Tools-Install packages)
    * Иногда R-studio под Windows не может установить пакеты по причине кривой политики безопасности. Появляется сообщение в духе "default library is not writable". В этом случае могут сработать два способа. Способ 1: согласиться на "create personal library". Способ 2: запустить R-studio с правами администратора, кликнув правой кнопкой мыши на его иконке, и повторить установку пакетов.
  * Tools-Options-Sweave-Weave .Rnw files using... выбираем knitr
  * Перезапускаем R-studio
* Источники мудрости: 
  * [винетка quantmod](statmath.wu.ac.at/~hornik/QFS1/quantmod-vignette.pdf)
  * [Краткая шпаргалка](http://cran.r-project.org/doc/contrib/Short-refcard.pdf) по функциям


## Литература и ссылки

* [Официальная программа](http://www.hse.ru/edu/courses/34461507.html) курса
* Программа [моей мечты](wiki/dream_econometrics)
* Секретная [формула](blob/master/em301_grade_system.txt) расчёта оценки
* Логи семинаров [2012-2013](wiki/wiki_2012_2013)

### Правильное отношение к научным исследованиям:
* Аркадий и Борис Стругацкие, [Понедельник начинается в субботу](http://royallib.ru/book/strugatskiy_arkadiy/ponedelnik_nachinaetsya_v_subbotu.html)
* Douglas Adams, Hitchhiker's guide to the galaxy, [rus](http://www.modernlib.ru/books/adams_duglas_noel/putevoditel_volnogo_strannika/adams_duglas_noel-putevoditel_volnogo_strannika.fb2.zip), [eng](http://www.e-reading.org.ua/download.php?book=1009124)

### Конспекты вышкинского курса
* [Заметки Ивана Назарова](https://github.com/bdemeshev/em301/blob/master/hse_notes/nazarov,%20emetrix-summary.pdf?raw=true)
* [Конспект Андрея Костырки лекций Г.Г. Канторовича](https://github.com/bdemeshev/em301/blob/master/hse_notes/kantorovich,%20lectures%20by%20kostyrka.pdf?raw=true)
* [Конспект Андрея Костырки семинаров А.А. Мамонтова](https://github.com/bdemeshev/em301/blob/master/hse_notes/mamontov,%20seminars%20by%20kostyrka.pdf?raw=true)


### Эконометрика, free books
* Michael Creel, [Econometric lecture notes](http://econpapers.repec.org/paper/aubautbar/575.03.htm): graduate level
* Bruce Hansen, [Econometrics](http://www.ssc.wisc.edu/~bhansen/econometrics/): graduate level
* John Stachurski, [First course on econometric theory](http://johnstachurski.net/personal/emet_book.html): graduate level (?)
* Breheny, [Applied Statistical Modeling for Medicine and Public Health](http://web.as.uky.edu/statistics/users/pbreheny/764-F11/index.html) Замечательно изложены методы "за пределами" простой регрессии с примерами на R.
* Wolter Sosa-Escudero, [Econometric analysis](http://www.econ.uiuc.edu/~wsosa/econ507/index.htm). Продвинутый магистерский курс с кучей интересных материалов внизу страницы.
* Dolf Schluter, [Quantitative methods in ecology and evolution](https://www.zoology.ubc.ca/~bio501/R/) Курс по статистике для магистров биологов. Хорошая подборка статей по статистике, хорошее введение в R. 
* Farawae, [Practical regression and ANOVA using R](http://cran.r-project.org/doc/contrib/Faraway-PRA.pdf) Гетероскедастичность, мультиколлинеарность, метод главных компонент, Ridge regression, ANOVA.

### Мелочи:
* Теорема Фриша-Вау: [wikipedia](en.wikipedia.org/wiki/Frisch–Waugh–Lovell_theorem), [simple proof](mlovell.web.wesleyan.edu/Publications/SPFWLTheorem.pdf), [geometry](http://www.depeco.econo.unlp.edu.ar/doctrab/doc29.pdf)


### Форумы, где спросить совет...
* [stats.stackexchange.com](http://stats.stackexchange.com) - по статистике
* [maths.stackexchange.com](http://maths.stackexchange.com) - по студенческой математике
* [stackoverflow.com](http://stackoverflow.com) - по программированию
* [tex.stackexchange.com](http://tex.stackexchange.com) - по Теху
 


### Прочие книжки

(можно купить или найти в чёрном-чёрном Интернете, gen.lib.rus.ec):
* Freedman, Statistical models

### Разное
* [Гимн-памятка](raw/master/hymn_reminder_econometrix.txt) эконометристу (коллектив авторов)


## Лицензия
Созданные мной для данного курса материалы распространяются по лицензии [Creative Commons Attribution-NonCommercial-ShareAlike](http://creativecommons.org/licenses/by-nc-sa/3.0/deed.ru)