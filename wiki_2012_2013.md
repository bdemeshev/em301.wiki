# Семинары по эконометрике

Эконометрика, факультет экономики, 3 курс, бакалавриат, 2012-2013, ВШЭ

Жаль, что в вышке пока нет системы коротких названий курсов. Вот я заранее застолбил EM301. Раз на третьем курсе, значит 300, а раз самый важный курс --- значит 1. :)

## Компьютерное
* [Наборы данных](wiki/Datasets)
* [Используемый софт](wiki/Software)
* [Черновой R блокнот](http://rpubs.com/boris_demeshev/1180): это мой черновик. Здесь я записываю тот код, который может оказаться полезным в этом курсе. Он может работать или не работать. Может из этого получится книжка, а может и не книжка... Rpubs - это новый проект, поэтому там много косяков...
* [Про R](https://github.com/bdemeshev/em301/wiki/R), [LaTeX](https://github.com/bdemeshev/pr201/wiki/latex_examples) и [python](https://github.com/bdemeshev/em301/wiki/python)

## Логи семинаров и заметки к ним 

### Материалы ко всем семинарам:
* [Заметки](raw/master/em301_theory.pdf)
* [Зародыш задачника](raw/master/em1_pset/em1_pset.pdf). Если непонятно условие какой-нибудь задачи, то смело пишите вопрос на boris.demeshev@gmail.com.
* [Текущие оценки гр. 3101](https://docs.google.com/spreadsheet/pub?key=0Aj303DNq-IgedDcwakFPakVfOU5BS3NheFVwczlOU2c&single=true&gid=7&output=html)

### Семинар 34, 10.06.2013
* Индекс Джини, энтропия и смысл жизни
* Алгоритм роста ветки дерева
* Ответы на вопросы к экзамену

### Большой Устный ЗАчёт, 04.06.2013
* Тут будет описание

### Семинар 33, 03.06.2013, Подготовка к БУЗе
* Выписывание функции правдоподобия для гетероскедастичности, логит модели, AR процесса
* Проверка гипотезы об одном линейном соотношении
* Два способа получения оценки дисперсии в ML
* Тест Чоу на стабильность коэффициентов, на прогнозную силу
* Смысл ACF, PACF
* Метод главных компонент

### Семинар 2^5, 27.05.2013, Кирилл Фурманов
* Оценка систем уравнений 
* VAR
* [Пакет `systemfit` для оценки систем одновременных уравнений](http://cran.r-project.org/web/packages/systemfit/vignettes/systemfit.pdf)

### Семинар 31, 20.05.2013. 
* [О журналах "Звезда" и "Ленинград"](https://github.com/bdemeshev/em301/blob/master/ht_titanic/ht_titanic_report.md)
* [Пакет `plm` для анализа панельных данных](http://cran.r-project.org/web/packages/plm/vignettes/plm.pdf)

### Семинар 30, 13.05.2013. 
* Повторение. Гетероскедастичность, автокорреляция и методы борьбы с ними
* Графики, на которых можно увидеть автокорреляцию

### Семинар 29, 29.04.2013. Сегодня оказывается номер семинара равнялся числу!
* Прогнозирование в ARMA модели на несколько шагов вперед
* Оценка ARMA модели в R
* Чудо-функция для оптимизации
* [Код R с комментариями](http://rpubs.com/boris_demeshev/sem_arma_quantmod)

### Семинар 28, 22.04.2013
* Теорема Вольда
* Примеры MA, AR
* Метод Yule-Walker
* Задача на нахождение corr(x,y), pcorr(x,y|z)

### Семинар 27, 15.04.2013, Алая и Белая Розы
* Про сданное дз:
  * Больше графиков! Фантазируйте! Если написать пакет в R c новым графиком, то на него будет куча ссылок!
  * [Мелкие хитрости](https://github.com/bdemeshev/em301/wiki/little_tricks)
* Введение в пакет [`quantmod`](http://statmath.wu.ac.at/~hornik/QFS1/quantmod-vignette.pdf)
* Стационарный процесс
* Автокорреляционная функция

### Семинар 26, 08.04.2013, Алая и Белая Розы
* Деревья
* Random Forest
* Разбор контрольной рaботы

### Семинар 25, 01.04.2013, Алая и Белая Розы
* С 1-м апреля, [контрольная на гетероскедастичность](https://github.com/bdemeshev/em301/raw/master/kr_05_2roses/kr_05_2roses.pdf)

### Семинар 24, 18.03.2013, Алая Роза
* Метод "Разделяй и властвуй! Затем соединяй!"
* Длинные и широкие таблицы. Как растопить таблицу?
* Кросс-валидация на примере SVM
* [Конспект](http://rpubs.com/boris_demeshev/sem_099), [Rmd](https://github.com/bdemeshev/em301/raw/master/sem_099_ddply_cv/sem_099_ddply_cv.Rmd)-файл

### Семинар 23, 11.03.2013, Алая Роза
* [Метод опорных векторов, SVM](http://rpubs.com/boris_demeshev/r_cycle_11), [Rmd](https://github.com/bdemeshev/em301/raw/master/R_cycle/11_svm.Rmd)-файл

### Семинар 23, 12.03.2013, Белая Роза
* [Гетероскедастичность](http://rpubs.com/boris_demeshev/r_cycle_12), [Rmd](https://github.com/bdemeshev/em301/raw/master/R_cycle/12_hetero.Rmd)-файл

### Семинар 22, 04.03.2013, Алая Роза
* [Метод главных компонент](http://rpubs.com/boris_demeshev/r_cycle_06), [Rmd](https://github.com/bdemeshev/em301/raw/master/R_cycle/06_pca.Rmd)-файл
* Квантильная регрессия

### Семинар 22, 04.03.2013, Белая Роза
* Признаки мультиколлинеарности, VIF, CI
* Переход к центрированным переменным - иллюзия борьбы
* Ridge Regression
* [Мультиколлинеарность в R](http://rpubs.com/boris_demeshev/r_cycle_05) расширенная версия, [Rmd](https://github.com/bdemeshev/em301/raw/master/R_cycle/05_multicollinearity.Rmd)-файл


### Семинар 21, 25.02.2013, Алая, Белая Розы и Кирилл Фурманов
* Мультиколлинеарность

### Семинар 20, 18.02.2013, Алая Роза
* [gist](https://gist.github.com/bdemeshev/4976150) - разные графики для logit модели

### Семинар 20, 19.02.2013, Белая Роза - не было



### Семинар 19, 11.02.2013

Контрольная по методу максимального правдоподобия. 
* [Данные по погоде](https://github.com/bdemeshev/em301/raw/master/datasets/weather_nov_2012_moskow.csv) в Москве в ноябре 2012.
* [Вариант Белой Розы](https://github.com/bdemeshev/em301/raw/master/kr_04_ml_2_roses/kr_04_ml_white_rose.pdf). 
* [Вариант Алой Розы](https://github.com/bdemeshev/em301/raw/master/kr_04_ml_2_roses/kr_04_ml_red_rose.pdf).



### Семинар 17, 28.01.2013
![Айсберг](http://www.titanic.infoall.info/img/aisb1.jpg)
* Три теста: LM, LR, Wald (продолжение)
* Стохастический регрессор
* Дз [Титаник](https://github.com/bdemeshev/em301/raw/master/ht_titanic/ht_titanic.pdf)

### Семинар 16, 21.01.2013
* Три теста: LM, LR, Wald

### Семинар 15, 14.01.2013
* Логистическое распределение (12.5)
* Две формы представления логит-модели (12.6)
* Оценка простой логит-модели (12.3)

![WP](http://img.labirint.ru/images/comments_pic/1039/02labc6be1285908108.jpg)
* Дз: 4.9, 4.10, 4.11, 2.19, 2.20, 2.21

## Новый Год!

### Семинар 14, 20.12.12
* Ограниченная и неограниченная модели
* Предпосылка о нормальности эпсилонов
* Проверка гипотезы об одном линейном ограничении

### Семинар 13, 13.12.12.
* Создаём [мини-отчёт](https://github.com/bdemeshev/em301/raw/master/backslash_xtable/simple_latex_table.pdf) из R. [Rnw](https://github.com/bdemeshev/em301/raw/master/backslash_xtable/simple_latex_table.Rnw)-источник.
* Домашнее задание [про модель CAPM и бабушку божий одуванчик](https://github.com/bdemeshev/em301/raw/master/ht_05/em301_ht_05.pdf).
* Задача 14.4 и 14.5 на MLE из задачника по [теории вероятностей](https://github.com/bdemeshev/pr201/raw/master/probab_pset/new_el.pdf).
* Настройки для windows
    * Добавьте путь к файлу `Rscript.exe` в переменную path
    * Добавьте путь к файлу `AcroRd32.exe` в переменную path
    * Создайте пользовательскую команду в `texmaker` (User - User commands - Edit user commands) с текстом : 
    * `Rscript -e "knitr::knit('%.Rnw')" | pdflatex -synctex=1 -interaction=nonstopmode %.tex | AcroRd32 %.pdf`
    * Перейдите на кодировку cp1251: 
        * "Save with encoding" в R-studio 
        * Cтрочка `\usepackage[cp1251]{inputenc}` в `Rnw` файле
* Отличия для mac и linux: пропускаем про "добавьте путь" и смену кодировки, заменяем `AcroRd32` на `evince` в linux, и на `...` на mac. 

### Семинар 12, 06.12.12.
* Оцениваем параметры [методом максимального правдоподобия](http://rpubs.com/boris_demeshev/3098)
* Если не очень ясно, то можно погуглить на "MLE in R". Вылезет [куча примеров](https://www.google.ru/search?q=mle+in+R).


### [Ё](http://ru.wikipedia.org/wiki/%D0%81)-Семинар 11, 29.11.12: [Миф номер 7](http://www.gramota.ru/class/istiny/istiny_7_jo/), [Счастливая буква](http://www.gramota.ru/biblio/magazines/gramota/orthografia/28_127)
* Контрольная [работа 3](https://github.com/bdemeshev/em301/raw/master/kr_03/em301_kr_03.pdf), [Rnw](https://github.com/bdemeshev/em301/raw/master/kr_03/em301_kr_03.Rnw)-источник
* Проверка гипотез, построение доверительных интервалов для коэффициента, для ожидания будущего y
* Отчет по домашкам:
    * R^2 есть только в `summary(lm(...))`, его нет в `summary(glm(...))`
    * Давайте краткие говорящие названия переменным, `income` а не `p.1.2.34`
    * Описывайте, откуда взяты данные (волна RLMS, индивиды или домохозяйства)
    * При описании переменных указывайте единицы измерения
    * Указывайте полные названия переменных и единицы измерения на графиках
    * Будьте максимально корректны при проверке гипотез. Допустима только фраза: "Гипотеза H0: (такая-то) отвергается/не отвергается". Все другие глаголы, например, "подтверждается", "оправдалась" и пр. некорректны. Дело в том, что не отвергнутыми могут быть несколько гипотез одновременно.
    * Не работайте никогда в папке /Desktop. Или в ней будет хаос.
    * Посмотрите, как в Latex следует писать русские кавычки, `<<Название>>`




### Семинар 10, 22.11.12
* Тестирование линейных гипотез
* Гипотеза b_2=b_3=...=b_k=0, как частный случай сравнения ограниченной и неограниченной моделей
* RSS из модели: `model$deviance`

### Семинар 9, 15.11.12
* Заделывание [пробоин](https://github.com/bdemeshev/em301/wiki/little_tricks). Если кто на своей windows/mac/linux шкуре знает еще какую мелочь, то напишите.
 

### Семинар 8, 08.11.12
* Семинара не было. Зато есть текст [домашки номер 3](https://github.com/bdemeshev/em301/raw/master/ht_03/ht_03.pdf). Исходник в [Rnw](https://github.com/bdemeshev/em301/raw/master/ht_03/ht_03.Rnw)
* Срок сдачи домашки: 15.11.12, до 15:11 по Москве. Принимается только в распечатанном виде. При оформлении можно использовать только R/Latex/Markdown.
* На вопросы по домашке буду стараться оперативно отвечать.
* Как вытащить из регрессии коэффициенты, доверительные интервалы и прочее: [Rpubs](http://rpubs.com/boris_demeshev/2624), исходник в [Rmd](https://github.com/bdemeshev/em301/raw/master/regression_in_R.Rmd).


### Семинар 7, 01.11.12
* Контрольная [работа 2](https://github.com/bdemeshev/em301/raw/master/kr_02/em301_kr_02.pdf)

Плывут облака

Отдыхать после знойного дня,


Стремительных птиц

Улетела последняя стая.


Гляжу я на горы,

И горы глядят на меня,


И долго глядим мы,

Друг другу не надоедая.

Ли Бо, «Одиноко сижу в горах Цзинтиншань»

![Li Bo](http://upload.wikimedia.org/wikipedia/commons/4/4c/LiBai.jpg)

### Семинар 6, 18.10.12 
* Ковариационная матрица, Cov(a,b)=E(ab')-E(a)E(b')
* Свойства следа, tr(AB)=tr(BA), E(tr(A))=tr(E(A))
* Вывод E(RSS)=\sigma^2 (n-k)
* Вывод Cov(\hat{\beta},\hat{\beta})=\sigma^2(X'X)^{-1}
* t-статистика --- это оценка коэффициента, измеренная в стандартных ошибках 

### Семинар 5, 11.10.12, [Грызите гранит науки молодыми зубами!](http://shkolazhizni.ru/archive/0/n-9527/)
* Если 1f+1m=1, то можно строить регрессию на 1 и 1m, 1 и 1f, 1f и 1m, результат получится одинаковым.
* Регрессия с качественной переменной
* Файл [R с текстом семинара](https://github.com/bdemeshev/em301/raw/master/em301_cs02.R)

Домашнее задание
* Установите дополнительный пакет knitr к R. Пакет knitr позволяет комбинировать latex и R:

1.1. Запускаем R-studio

1.2. Выбираем Tools-Install packages

1.3. Пишем название пакета "knitr"

1.4. При инсталляции выбираем любое зеркало

* Настройте R-studio на использование пакета knitr:

2.1. Выбираем Tools-Options, вкладка Sweave

2.2. В графе "Weave Rnw files using:" выбираем knitr (а не Sweave)

* Проверьте, что всё сделано правильно:

3.1. Скачайте в отдельную папку файлы [em301_hrusha_ht_02.Rnw](https://github.com/bdemeshev/em301/raw/master/ht_02/em301_hrusha_ht_02.Rnw), [khrusha.jpg](/bdemeshev/pr201/raw/master/latex_examples/5_facts/khrusha.jpg), [tvims2012_data.csv](https://github.com/bdemeshev/em301/raw/master/datasets/tvims2012_data.csv), [name_sex.csv](https://github.com/bdemeshev/em301/raw/master/datasets/names_sex.csv).

3.2. Откройте в R-studio файл em301_hrusha_ht_02.Rnw

3.2.5. Исправьте `setwd()` на нужную папку

3.3. Скомпилируйте .Rnw в .pdf. Либо кликаем по маленькой pdf иконке, либо через File - Compile a pdf.

3.4. Посмотрите готовый pdf с Хрюшиной домашкой и исходный .Rnw код

* Самостоятельно: 

4.1. Установите дополнительные пакеты `quantreg`, `ggplot2` к R. 

4.2. Решите задачи из задачника: 1.1. (пункты a-j), 1.7, 2.9, 4.5

### Семинар 4, 04.10.12.
* разница NA, Inf, NaN
* создание векторов, матриц, таблиц с данными (data.frame) в R
* генерация нормальных случайных величин
* простая гистограмма и простой график
* построение регрессии

Приложения:
* Файл [R с текстом семинара](https://github.com/bdemeshev/em301/raw/master/em301_cs01.R)
* Отдельная страничка по [языку R](https://github.com/bdemeshev/em301/wiki/R)


Домашнее задание:
* Скачайте файл [с оценками по теории вероятностей](https://github.com/bdemeshev/em301/raw/master/datasets/tvims2012_data.csv) и [описанием переменных](https://github.com/bdemeshev/em301/raw/master/datasets/tvims2012_data_description.txt).
* Откройте его в R с помощью команды `d=read.table('file_name.csv',header=TRUE,sep=",")`
* Оценив несколько моделей по своему выбору определите, что сильнее всего влияет на оценку за вторую контрольную по теории вероятностей. Какая задача из первой контрольной важнее всего? Влияет ли пол? Что есть интересного в данных? 
* Может пригодится список [мужских и женских имён](https://github.com/bdemeshev/em301/raw/master/datasets/names_sex.csv).
 

### Семинар 3, 27.09.12.
* Спроецируйте вектор $(y_1, y_2, \ldots, y_n)$ на вектор $\vec{1}=(1, 1, 1, \ldots, 1)$.
* Картинка
* Вывод формулы $\hat{\beta}=(X'X)X'y$
* На картинке найдите все прямоугольные треугольники и сформулируйте теоремы Пифагора
* Геометрический смысл $sCorr(y,\hat{y})$.

Домашнее задание:
* Научиться воспроизводить картинку 
* Почему спроецировать $y$ сразу на $\vec{1}$, это то же самое, что спроецировать $\hat{y}$ на $\vec{1}$?

### Семинар 2, 20.09.12. [Пролетарий, на коня!](http://calendarik.com/event/v-1919-godu-byl-vydvinut-lozung-%E2%80%9Cproletarii-na-konya%E2%80%9D)
* [Контрольная работа](raw/master/kr_01/em301_kr01.pdf)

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

## Литература и ссылки

* [Официальная программа](http://www.hse.ru/edu/courses/34461507.html) курса
* Программа [моей мечты](wiki/dream_econometrics)
* Секретная [формула](blob/master/em301_grade_system.txt) расчёта оценки

### Правильное отношение к научным исследованиям:
* Аркадий и Борис Стругацкие, [Понедельник начинается в субботу](http://royallib.ru/book/strugatskiy_arkadiy/ponedelnik_nachinaetsya_v_subbotu.html)
* Douglas Adams, Hitchhiker's guide to the galaxy, [rus](http://www.modernlib.ru/books/adams_duglas_noel/putevoditel_volnogo_strannika/adams_duglas_noel-putevoditel_volnogo_strannika.fb2.zip), [eng](http://www.e-reading.org.ua/download.php?book=1009124)

### Конспекты вышкинского курса:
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