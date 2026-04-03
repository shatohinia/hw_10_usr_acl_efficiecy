    - Пользователи и права доступа
1. Создание структуры директорий и файлов
 - sudo mkdir -p /var/www/server-app/uploads
 - sudo touch /var/www/server-app/readme.md /var/www/server-app/app.log
2. Создание групп и пользователя logger c домашней директорий /opt/logger и без возможности входа в систему
 - sudo groupadd ftpusers
 - sudo groupadd admins
 - sudo groupadd auditors
 - sudo useradd -m -d /opt/logger -s /usr/sbin/nologin logger
 3. Настройка прав с помощью ACL
 - Пользователю www-data чтение всех файлов (`sudo setfacl -R -m u:www-data:rX /var/www/server-app`)
 - Группе ftpusers запись в uploads (sudo setfacl -m g:ftpusers:rwx /var/www/server-app/uploads)
 - Группе admins полный доступ (sudo setfacl -R -m g:admins:rwx /var/www/server-app)
 - Пользователю logger полный доступ только к файлу app.log (sudo setfacl -m u:logger:rwx /var/www/server-app/app.log)
 - Проверка `getfacl` 
4. Настройка umask (дефолтных прав для новых файлов)
 - umask 027
 - touch test1
 - mkdir test2
 - возвращаем umask 022
5. Работа с переключением пользователей и окружением
 - даем пользователю logger нормальную оболочку bash (sudo usermod -s /bin/bash logger)
 - Переключение с сохранением текущего окружения (sudo su logger)
 - Сохраняем переменные в файл (env > /tmp/logger-envs)
 - exit
 - Переключение c полной заменой окружения окружения (sudo su - logger)
 - Сравниваю вывод (env) (cat /tmp/logger-envs)
 - exit
6. Создание директории от имени другого пользователя без переключения
 - sudo -u logger mkdir /tmp/logger-dir
    - Анализ производительности
1. Установил все необходимые программы
 - sudo apt install -y sysstat stress-ng dstat atop time
2. Определил текущую load average двумя способами
 - uptime
 - htop
3. Запуск стресс-тестов и наблюдение(для этого работаю в двух окнах)
 - Запускаю в одном окне dstat -cglmns --top-cpu --top-mem --top-io
 - Во втором `stress-ng --cpu 4 --timeout` 600 (Нагружает 4 ядра cpu на 10 мин)
 - Далее `stress-ng --vm 2 --vm-bytes 2G --timeout 300 &` (ЗАгружает память)
4. Нагрузка на диск (dd и iostat)
 - `iostat -xz 1`
 - Во втором окне `dd if=/dev/zero of=/tmp/testfile bs=1M count=500` 
 - Далее `stress-ng --cpu 2 --timeout 120`
 - Читаю логи `atop -r` (t-вперед по времени Т-назад по времени)
5. Поиск конкретного процесса (pidstat)
 - openssl speed -seconds 30 2>&1 > /dev/null &
 - Сразу запускаю мониторинг этого процесса (pidstat -C openssl 1)
6. Замер времени и памяти скрипта
 - /usr/bin/time -v sh -c "sleep 5; ls -R /usr > /dev/null"
7. Топ-5 процессов с помощью ps
 - stress-ng --cpu 2 --vm 2 --vm-bytes 1G --timeout 120 &
 - ps -eo pid,comm,%cpu --sort=-%cpu | head -n 6
 - ps -eo pid,comm,%mem --sort=-%mem | head -n 6
 - pidstat -d 1 | head -n 10 



 
