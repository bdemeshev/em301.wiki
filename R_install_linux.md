#### Установка связки R+latex на Linux (на примере Ubuntu)

1. Установите R. Можно установить на выбор: классический R `sudo apt-get install r-base` или [RRO, Revolution R Open](http://mran.revolutionanalytics.com/download/). Для новичков мы рекомендуем классический R. Для тех, кто хочет выжать максимум скорости и готов помучиться в случае чего --- RRO.
2. Установите [RStudio](http://www.rstudio.com/products/rstudio/download/)
3. Установите Latex (по желанию): `sudo apt-get install texlive-full texmaker`
4. Запустите `RStudio`. В разделе `Tools` --- `Global Options` --- `Sweave` --- "Weave .Rnw files using" выбрать `knitr`.

###### Примечания под Linux:

* Если происходит ошибка при установке пакета `RCurl`, то необходимо установить библиотеку `sudo apt-get install libcurl4-openssl-dev` и заново попробовать установить пакеты.