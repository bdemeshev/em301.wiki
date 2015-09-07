#### Установка связки R+Latex на Mac

1. Установите R. Можно установить на выбор: [классический R](http://cran.rstudio.com/bin/macosx/) или [RRO, Revolution R Open](http://mran.revolutionanalytics.com/download/). Для новичков мы рекомендуем классический R. Для тех, кто хочет выжать максимум скорости и готов помучиться в случае чего --- RRO.
2. Установите [RStudio](http://www.rstudio.com/products/rstudio/download/).
3. Установите [Mactex](http://tug.org/mactex/) (по желанию)
4. Установите [Texmaker](http://www.xm1math.net/texmaker/) (по желанию).
5. Запустите `RStudio`. В разделе `Tools` --- `Global Options` --- `Sweave` --- "Weave .Rnw files using" выбрать `knitr`.
6. Установите все необходимые для курса пакеты R, а именно: Скачать файл [install\_all.R](https://d396qusza40orc.cloudfront.net/econometrics/r_files/install_all.R). Открыть его в RStudio (`File` --- `Open file`). Запустить, выбрав `Code` --- `Source with Echo`. При этом требуется соединение с Интернетом. Бегущие красные надписи не означают ошибок, признаком ошибки является только явное сообщение `Error`.

###### Примечания под Mac:

* Пока возможны некоторые [затруднения под osx-yosemite](http://www.r-bloggers.com/r-and-rstudio-incompatibility-with-yosemite-mac-os-x-10-10/)
* Проблема с [fortran 4.8 под osx-yosemite](http://stackoverflow.com/questions/23916219/os-x-package-installation-depends-on-gfortran-4-8)
* Если на mac при компиляции .Rnw файла русские буквы в комментариях преврающаются в длинные коды, то может помочь выполнение в R команды `system("defaults write org.R-project.R force.LANG en_US.UTF-8")`
