## Установка связки R-R-studio-Latex

#### Примечания
* На время установки R, R-studio, пакетов R, латеха под Windows рекомендуется отключить антивирус.
* **Не используйте русские буквы и пробелы в именах файлов. Никогда, иначе можно навлечь гнев богов**. Особенно это касается пользователей Windows: под Windows бывает имя пользователя набрано кириллицей и тогда рабочий стол будет соответствовать папке `.../Маша/Desktop/`, что приведет к проблемам. Лично я рекомендую в такой ситуации перед установкой создать нового пользователя, `Masha` и перенести все ценные документы от пользователя `Маша` пользователю `Masha`. А про пользователя `Маша` забыть совсем. Если сменить пользователя на английского невозможно, то при установке **тщательно** следить, чтобы программы ставились в папки без русских букв.
* Если в .Rnw файле появляется строка \SweaveOpts{concordance=TRUE}, то это строчку нужно удалить и вспомнить про пункт "В разделе Tools-Options-Sweave-Weave .Rnw files using... выбрать knitr".
* Если на mac при компиляции .Rnw файла русские буквы в комментариях преврающаются в длинные коды, то может помочь выполнение в R команды `system("defaults write org.R-project.R force.LANG en_US.UTF-8")`

#### Windows
  * [Установить R](http://www.r-project.org/). 
  * Установить [R-studio](http://www.rstudio.com/). 
  * Установить [Miktex](http://miktex.org/) (по желанию). 
  * Установить [Texmaker](http://www.xm1math.net/texmaker/) (по желанию). 

##### Примечания под Windows:
* На время установки R, R-studio, латеха под Windows рекомендуется отключить антивирус.
* При установке `Miktex` включить опцию "load packages on the fly".  

#### Mac
  * [Установить R](http://www.r-project.org/). 
  * Установить [R-studio](http://www.rstudio.com/). 
  * Установить [Mactex](http://tug.org/mactex/) (по желанию)
  * Установить [Texmaker](http://www.xm1math.net/texmaker/) (по желанию). 

#### Linux на примере Ubuntu
* Установить R из командной строки:
    
    sudo apt-get install r-base

* Установить [R-studio](http://www.rstudio.com/)
* Установить Latex (по желанию):
    
    sudo apt-get install texlive-full texmaker

#### Настройка
  * В разделе Tools-Options-Sweave-Weave .Rnw files using... выбрать knitr. 
  * Перезапустить R-studio
