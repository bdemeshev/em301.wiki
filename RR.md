RR stands for Reproducible Research. Presentations of results!
------------------------------------------------------------

Фишечки:
* Русские буквы в подписях графиков. По крайней мере на линуксе в utf-8 всё ок:
```r
<<dev='cairo_pdf',warning=FALSE>>=
hist(rnorm(100), main = "Гистограмма")
@
```
* Сравнение нескольких моделей в таблице, `library(apsrtable)` с `\usepackage{dcolumn}`


Ссылки
------
* Html5 слайды в R с пакетом [slidify](http://www.youtube.com/watch?v=I95GOmLc7TA)

