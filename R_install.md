## Установка R-R-studio и Latex (опционально)

#### Windows
  * [Установить R](http://www.r-project.org/). 
  * Установить [R-studio](http://www.rstudio.com/). 
  * Установить [Miktex](http://miktex.org/) (по желанию). 
  * Установить [Texmaker](http://www.xm1math.net/texmaker/) (по желанию). 
  * Запустить `R-studio`. В разделе `Tools`-`Options`-`Sweave`-`Weave .Rnw files using` выбрать `knitr`. 

###### Примечания под Windows:
* На время установки R, R-studio, латеха под Windows рекомендуется отключить антивирус.
* При установке `Miktex` включить опцию "load packages on the fly".  
* При установке **тщательно** следить, чтобы программы ставились в папки без русских букв и пробелов. 

#### Mac
  * [Установить R](http://www.r-project.org/). 
  * Установить [R-studio](http://www.rstudio.com/). 
  * Установить [Mactex](http://tug.org/mactex/) (по желанию)
  * Установить [Texmaker](http://www.xm1math.net/texmaker/) (по желанию). 
  * Запустить `R-studio`. В разделе `Tools`-`Options`-`Sweave`-`Weave .Rnw files using` выбрать `knitr`. 

###### Примечания под Mac:
  * Пока возможны некоторые [затруднения под osx-yosemite](http://www.r-bloggers.com/r-and-rstudio-incompatibility-with-yosemite-mac-os-x-10-10/)
  * Если на mac при компиляции .Rnw файла русские буквы в комментариях преврающаются в длинные коды, то может помочь выполнение в R команды `system("defaults write org.R-project.R force.LANG en_US.UTF-8")`


#### Linux (на примере Ubuntu)
  * Установить R из командной строки:
`sudo apt-get install r-base`
  * Установить [R-studio](http://www.rstudio.com/)
  * Установить Latex (по желанию):
`sudo apt-get install texlive-full texmaker`
  * Запустить `R-studio`. В разделе `Tools`-`Options`-`Sweave`-`Weave .Rnw files using` выбрать `knitr`. 
