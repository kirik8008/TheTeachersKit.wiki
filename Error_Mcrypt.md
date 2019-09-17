При появлении ошибки **"The Encrypt library requires the Mcrypt extension in codeigniter"** остаточно подключить mcrypt!

Ищем пакет

1. `brew search mcrypt`

Проверяем установленную версию php

2. `php --version`


В нашем случае если вывел php7.1.* тогда

3. `brew install homebrew/php/php71-mcrypt`


Ищем "mcrypt.so" 

4. `find /usr/ -type f -name "mcrypt.so"`

результат примерно такой "find: /usr//local/Cellar/php71-mcrypt/7.1.1/mcrypt.so"


Добавляем в php.ini 

5. `extension=/usr//local/Cellar/php71-mcrypt/7.1.1/mcrypt.so`
