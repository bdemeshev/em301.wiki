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
* Текущие оценки [гр. 3107 и 311i](https://docs.google.com/spreadsheet/pub?key=0Aj303DNq-IgedGpxU0xJSXlnNFpEYWlrZVYtMk9ZSHc&output=html)
* [Видео-записи](https://vimeo.com/album/2517754) семинаров

## Логи семинаров

### Семинар b_14, 24 апреля 2014
* [Случайный лес в R](http://rpubs.com/boris_demeshev/r_cycle_22)

### Семинар b_13, 17 апреля 2014
* Комментарии к будущей домашке про Титаник
* Прогнозирование в рамках логит-модели

### Семинар b_12, 10 апреля 2014
* Выписывание функции правдоподобия для логит-модели
* Оценивание логит модели в R
* Задача про Винни-Пуха, [скрипт R](https://github.com/bdemeshev/em301/raw/master/2013/sem_logit_1.R)

### Семинар b_11, 3 апреля 2014, Кирилл Фурманов
* Логит-модель
* Интерпретация оцененной логит-модели

### Семинар b_10, 20 марта 2014
* Контрольная по гетероскедастичности

### Семинар b_9, 13 марта 2014

### Семинар b_8, 6 марта 2014

### Семинар b_7, 27 февраля 2014
* ответы на вопросы по дз
* тест Уайта в R: руками и готовая функция

### Семинар b_6, 20 февраля 2014
* Разбор кр по ML

### Семинар b_5, 13 февраля 2014
* Гетероскедастичность. Последствия и новая формула для оценки $Var(\hat{\beta})$
* Домашнее задание про [RLMS и гетероскедастичность](https://github.com/bdemeshev/em301/raw/master/2013/ht_rlms/ht_rlms.pdf)
* [Гетероскедастичность в R](http://rpubs.com/boris_demeshev/r_cycle_12).

### Семинар b_4, 6 февраля 2014
* Контрольная [по максимальному правдоподобию](https://github.com/bdemeshev/em301/raw/master/2013/kr_ml_2014_02/kr_ml.pdf)

### Семинар b_3, 30 января 2014

### Семинар b_2, 23 января 2014


### Семинар b_1, 16 января 2014 
* метод максимального правдоподобия. Пример об ЭмЭндЭмсинах! Два параметра, p_1, p_2
* случайность функций lnL, grad(lnL), H
* интуиция противоположной связи между l'' и дисперсией оценки правдоподобия
* две оценки H, E(H)
* максимизация в R
* строим оценку с доверительным интервалом
* У исследователей этот семинар был перенесен

## Новый год!

### Семинар 15, 19 декабря
* Контрольная [работа 4](https://github.com/bdemeshev/em301/raw/master/2013/kr_04/rk_04.pdf)

### Семинар 14, 12 декабря
* Последствия ошибок в измерении x и y

### Семинар 13, 5 декабря
* Задача с парной регрессией по разным подвыборкам. Возможны ли противоположные коэффициенты?
* Метод максимального правдоподобия в векторном случае. Упоминание способов посчитать дисперсию (посчитать не успели).

### Семинар 12, 28 ноября
* Два способа проведения теста Чоу. Построение ограниченной и неограниченной моделей по всей выборке. Построение двух моделей на разных частях выборки вместо одной неограниченной модели по всей выборке.

### Семинар 11, 21 ноября
* Задача про распределение разных показателей в парной регрессии, если выборка мала и эпсилон равновероятно равны +1 или -1

### Семинар 10, 14 ноября
* Регрессия y на x и регрессия x на y. Почему получаются разные прямые? Когда получится одна и та же? Упоминание метода главных компонент.
* Гипотеза о нескольких ограничениях.
* Частный случай: гипотеза о значимости регрессии в целом.

### Семинар 9, 7 ноября
* [контрольная 3](https://github.com/bdemeshev/em301/raw/master/2013/kr_03/kr_03.pdf): тестирование гипотез об отдельном коэффициенте
* Иногда выборочная дисперсия не имеет никакого отношения к истинной
* Обозначения sVar, sCov, 

### Семинар 8, 24 октября
* Вывод SSR, SSE, TSS в матричном виде
* Задача 2.1. из Магнуса, матричный путь решения

### Семинар 7, 17 октября
* Мини кр. Нахождение трех ковариаций из мега-матрицы.
* Проверка гипотез о значимости коэффициента

### Семинар 6, 10 октября
* Коммент по домашке: 
  * Комментируйте сделанное! Комментируйте особенности данных!
  * Текст ручкой не учитывается за исключением произведений искусства!
  * Технические мелочи: кавычки <<текст>>, пробел после знака препинания, длинное тире ---, широкая тильда, оформление гиперссылок
  * Оформление таблички с результатом регрессии
  * Подписи осей графиков. Каждый график должен читаться независимо от текста!
  * Рассказать про ref/label
* Доказательство Cov(Ay,Bz)=ACov(y,z)B'
* Решение нескольких пунктов из мегаматрицы
* Три варианта оформления результатов регрессии (просто summary, xtable, texreg)

### Семинар 5, 2 октября
* определение E, Var, Cov для случайных векторов
* Обозначения и предпосылки об ошибках в классической линейной регрессионной модели
* Вычисление E, Var и Cov для всех случайных векторов в линейной модели

### Семинар 4, 26 сентября
* Коммент по домашке: русский язык, не забывайте номер группы, для слияния табличек --- команда `merge`
* Картинка. Четыре теоремы Пифагора.
* RSS, ESS, TSS, R^2
* Модель парной регрессии для результатов бега на 200 метров, [R-скрипт](https://github.com/bdemeshev/em301/raw/master/2013/sem_04_reg_demo.R)
* Домашнее задание: 
  * 3.15 a-g (сдавать НЕ нужно)
  * выбрать вид спорта на databasesports.com, построить график (оси Год-Результат), оценить модель парной регрессии (сдавать в виде распечатанного файла)

### Семинар 3, 19 сентября
* Четыре варианта использования R:
  * Консоль
  * Программа (скрипт) на R. File - New - R-script
  * Комбинация R + Markdown для быстрого создания простых документов. File - New - R Markdown
  * Комбинация R + Latex для создания сложных документов (с литературой, оглавлениями, сносками и пр.). File - New R Sweave. 
* [Контрольная работа 1](https://github.com/bdemeshev/em301/raw/master/2013/kr_01/em301_kr01_13.pdf).
* Домашнее задание: сделать задачи 1 и 3 из контрольной в R. Сдавать НЕ нужно. 
* [Бонусы за онлайн курсы!!!](/bdemeshev/em301/wiki/online_courses)
* Линейная алгебра в R, [R-скрипт](https://github.com/bdemeshev/em301/raw/master/2013/sem_03_linear_algebra.R)

### Семинар 2. 12 сентября, "[Радуйтесь, афиняне! Мы победили!](http://ru.wikipedia.org/wiki/%D0%9C%D0%B0%D1%80%D0%B0%D1%84%D0%BE%D0%BD)" --- почти все установили R+R-studio!!!
* МНК для случая $y_i=\hat{\beta}x_i$
* МНК для случая $y_i=\hat{\beta}_1+\hat{\beta}_2x_i$. Матричная форма записи.
* Конвенция об обозначениях: $X$ --- матрица, $y$ --- вектор, $y_i$ --- число, скаляр
* Геометрический смысл МНК
* Домашнее задание:
  * Подготовка к контрольной (линейная алгебра, теория вероятностей)
  * Научиться рисовать картинку и выводить $\hat{\beta}$

### Семинар 1. 5 сентября, 36 лет назад запущен Voyager-1, [Pale Blue Dot](http://ru.wikipedia.org/wiki/Pale_Blue_Dot)
* Метод наименьших квадратов
* Задачи: 
  * Взвешиваем два слитка
  * Оцениваем температуру за окном
  * Несколько человек сидящих в ряд оценивают расстояние от своего носа до окна
* ПОДРОБНАЯ [**инструкция по установке**](https://github.com/bdemeshev/em301/wiki/install_bundle) софта.
* Демо .Rnw с quandmod [версия для windows](https://github.com/bdemeshev/em301/raw/master/2013/sem_01_rnw_demo/rnw_simple_demo_win.Rnw), версия [под Mac/Linux](https://github.com/bdemeshev/em301/raw/master/2013/sem_01_rnw_demo/rnw_simple_demo.Rnw).
* Набор для творчества! [.Rnw, windows](https://github.com/bdemeshev/em301/raw/master/rnw_template/rnw_template_win.Rnw)-версия или [.Rnw, mac/linux](https://github.com/bdemeshev/em301/raw/master/rnw_template/rnw_template.Rnw)-версия.
* Источники мудрости: 
  * [винетка quantmod](statmath.wu.ac.at/~hornik/QFS1/quantmod-vignette.pdf)
  * [Краткая шпаргалка](http://cran.r-project.org/doc/contrib/Short-refcard.pdf) по функциям


## Литература и ссылки

* [Официальная программа](http://www.hse.ru/edu/courses/34461507.html) курса
* Программа [моей мечты](wiki/dream_econometrics)
* Секретная [формула](https://github.com/bdemeshev/em301/raw/master/em301_grade_system.txt) расчёта оценки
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
* Никита Артамонов, [Введение в эконометрику](http://img1.liveinternet.ru/images/attach/c/2//3833/3833271_econometrics.pdf)
* Кирилл Фурманов, [Сборник задач на личной страничке](http://www.hse.ru/org/persons/503346)

### Мелочи:
* Теорема Фриша-Вау: [wikipedia](http://en.wikipedia.org/wiki/Frisch–Waugh–Lovell_theorem), [simple proof](http://mlovell.web.wesleyan.edu/Publications/SPFWLTheorem.pdf), [geometry](http://www.depeco.econo.unlp.edu.ar/doctrab/doc29.pdf)
* Вывод [критерия BIС](http://nscs00.ucmerced.edu/~nkumar4/BhatKumarBIC.pdf)
* Неплохое объяснения [эффекта возвращения к среднему](http://avva.livejournal.com/2426970.html)
* История regression fallacy --- Maddala, Intro to econometrics, p. ??
* Breheney, [Ridge regression](http://web.as.uky.edu/statistics/users/pbreheny/764-F11/notes/9-1.pdf)


### Форумы, где спросить совет...
* [stats.stackexchange.com](http://stats.stackexchange.com) - по статистике
* [maths.stackexchange.com](http://maths.stackexchange.com) - по студенческой математике
* [stackoverflow.com](http://stackoverflow.com) - по программированию
* [tex.stackexchange.com](http://tex.stackexchange.com) - по Теху
 


### Прочие книжки

(можно купить или найти в чёрном-чёрном Интернете, gen.lib.rus.ec):
* Freedman, Statistical models
* Seber, Linear Regression Analysis, хорошо изложена матричная сторона дела. Есть перевод первого издания на русский. 

### Разное
* [Гимн-памятка](raw/master/hymn_reminder_econometrix.txt) эконометристу (коллектив авторов)


## Лицензия
Созданные мной для данного курса материалы распространяются по лицензии [Creative Commons Attribution-NonCommercial-ShareAlike](http://creativecommons.org/licenses/by-nc-sa/3.0/deed.ru)