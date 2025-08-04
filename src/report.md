# Report


## Part 1. Установка ОС
![Версия Ubuntu](materials/ubuntu_version.jpg)

*Версия Ubuntu*

## Part 2. Создание пользователя

![Создание пользователя](materials/adding_user.jpg)

*Создание пользователя и добавление в группу adm*

![Пользователь в выводе команды `cat /etc/passwd`](materials/user_in_cat.jpg)

*Пользователь в выводе команды `cat /etc/passwd`*

## Part 3. Настройка сети ОС

 - Установка названия машины вида user-1:
```
sudo hostnamectl set-hostname "user-1"
```
 - Установка временной зоны:
```
timedatectl
timedatectl list-timezones | grep -i asia
timedatectl set-timezone Asia/Yekaterinburg
```
 
![Настройка сети](materials/network_configurating.jpg)

*Настройка сети*

- Вывод сетевых интерфейсов при помощи `ip link`


Интерфейс lo (loopback) используется для внутренней сетевой коммуникации внутри одного устройства. Это виртуальный сетевой интерфейс, который позволяет программам на одном компьютере обмениваться данными, как если бы они общались через сеть, без необходимости физического сетевого оборудования.

 - DHCP расшифровывается как Dynamic Host Configuration Protocol (Протокол динамической конфигурации хоста). Это сетевой протокол, который автоматически назначает IP-адреса и другие сетевые параметры (например, маску подсети, шлюз, DNS-серверы) устройствам в сети.
 - Получение ip адреса устройства от DHCP при помощи команды `sudo dhcpclient -v enp0s3`. Расшифровка DHCP:
 - - Запуск dhclient:
 - - - dhclient -v lo: Утилита dhclient запускается с опцией -v (verbose — подробный вывод) для интерфейса lo (loopback).
 - - Listening on LPF/enp0s3/00:27:a5:3d:58:
 - - - LPF/enp0s3 — это низкоуровневый фильтр пакетов для интерфейса enp0s3 (сетевой интерфейс устройства, например, Ethernet).
 - - - 00:27:a5:3d:58 — MAC-адрес сетевого интерфейса.DHCP-пакеты на этом интерфейсе.
 - - Sending on LPF/enp0s3/00:27:a5:3d:58:
 - - - dhclient отправляет DHCP-запросы (например, DHCPDISCOVER) через интерфейс enp0s3 с указанным MAC-адресом.
 - - DHCPDISCOVER on enp0s3 to 255.255.255.255 port 67:
 - - - DHCPDISCOVER — это первый шаг в процессе DHCP, когда клиент отправляет широковещательный запрос (на адрес 255.255.255.255) на порт 67 (DHCP-сервер) для поиска доступного сервера.
 - - DHCPOFFER from 10.0.2.2:
 - - - DHCP-сервер (с IP 10.0.2.2) ответил предложением (DHCPOFFER) выделить клиенту IP-адрес и другие параметры.
 - - DHCPREQUEST for 10.0.2.15:
 - - - Клиент отправляет DHCPREQUEST, запрашивая конкретный IP-адрес (10.0.2.15), предложенный сервером.
 - - DHCPACK from 10.0.2.2:
 - - - Сервер подтверждает (DHCPACK) назначение IP-адреса 10.0.2.15 клиенту, завершая процесс.
 - - bound to 10.0.2.15 -- renewal in 43099 seconds:
 - - - Клиент успешно получил IP-адрес 10.0.2.15 и будет поддерживать его в течение 43099 секунд (примерно 12 часов), после чего начнёт процесс продления (renewal).

 - Определение внешнего ip-адреса `curl ifconfig.me`
 - Определение внутреннего ip-адреса `ip route show default | awk '{print $3}'`

![Редактирование /etc/network/interfaces](materials/static_network_settings.jpg)

*Редактирование /etc/network/interfaces*
 
 - `reboot` - перезагрузка машины

 - настройки сохранились.

![Проверка пингом](materials/ping_for_a_test.jpg)

*Проверка работоспособности после перезагрузки*

## Part 4. Обновление ОС

 - Для обновления необходимо ввести `sudo apt update -y && sudo apt upgrade -y`

![Нечего обновлять](materials/0_upgraded.jpg)

*Нечего обновлять*

## Part 5. Использование команды **sudo**

- Команда sudo позволяет выполнять команды от имени другого пользователя, чаще всего — от имени суперпользователя (root).

- Для разрешения выполнять команду sudo необходимо ввести `sudo usermod -aG sudo new_user`

![Изменение hostname](materials/changing_hostname.jpg)

*Смена hostname*

## Part 6. Установка и настройка службы времени

![Установка времени](materials/set_time.jpg)

*Установка времени*

## Part 7. Установка и использование текстовых редакторов 

#### Nano
 - Ввести никнейм
 - `ctrl + o` - сохранить
 - `enter` - имя файла
 - `ctrl + x` - выйти

![Ввел свой никнейм и сохранил в nano](materials/create_and_save_nano.jpg)

*Ввел свой никнейм и сохранил в nano*

#### Vim
 - `i` - перейти в режим редактирования
 - Ввести никнейм
 - `esc` - выйти из режима редактирования
 - `:wq` - выйти с сохранением изменений

![Ввел свой никнейм и сохранил в vim](materials/create_and_save_vim.jpg)

*Ввел свой никнейм и сохранил в vim*

#### Micro	
 - Ввести никнейм
 - `ctrl + s` - сохранить
 - `ctrl + q` - выйти

![Ввел свой никнейм и сохранил в micro](materials/create_and_save_micro.jpg)

*Ввел свой никнейм и сохранил в micro*

#### Nano
 - Ввести "21 School 21"
 - `ctrl + x` - выйти
 - `N` - не сохранять

![Ввел "21 School 21" и не сохранил в nano](materials/after_edit_nano.jpg)

*Ввел "21 School 21" и не сохранил в nano*

#### Vim
 - `i` - перейти в режим редактирования
 - Ввести "21 School 21"
 - `esc` - выйти из режима редактирования
 - `:q!` - выйти без сохранения изменений

![Ввел "21 School 21" и не сохранил в vim](materials/after_edit_vim.jpg)

*Ввел "21 School 21" и не сохранил в vim*

#### Micro
 - Ввести "21 School 21"
 - `ctrl + q` - выйти
 - `n` - не сохранять

![Ввел "21 School 21" и не сохранил в micro](materials/after_edit_micro.jpg)

*Ввел "21 School 21" и не сохранил в micro*

#### Nano
 - `ctrl+w` - поиск
 - ввод слова

 ![Поиск в nano](materials/find_nano.jpg)

*Поиск в nano*
 - `ctrl + \` - ввод слова для замены
 - `enter`, ввести слово, на которое меняем, затем `Y`

![Замена в nano](materials/replace_nano.jpg)

*Замена в nano*

#### Vim
 - `esc` - выход из режима редактирования
 - `/` + слово - поиск слова

 ![Поиск в vim](materials/find_vim.jpg)

*Поиск в vim*
 - `:s/old_word/new_word/g` - команда для замены слова

![Замена в vim](materials/replace_vim.jpg)

*Замена в vim*

#### Micro
 - `ctrl+f` + ввод слова

 ![Поиск в micro](materials/find_micro.jpg)

*Поиск в micro*
 - `ctrl+e` - открыть командную панель
 - `replace "old_word" "new_word"` - команда для замены слова

![Замена в micro](materials/replace_micro.jpg)

*Замена в micro*


## Part 8. Установка и базовая настройка сервиса **SSHD**


 - `sudo apt install openssh-server` - установка sshd
 - `sudo systemctl enable ssh` - установка автостарта
 - `sudo vim /etc/ssh/sshd_config` и Port 22 -> Port 2022 - смена порта на 2022
 - `sudo systemctl restart ssh` - рестарт службы
 - `ps aux | grep sshd` - поиск процесса sshd
   - `-a` -	показать процессы всех пользователей.
   - `-u` -	вывести подробную информацию.
   - `-x` -	включить процессы без терминала.
 - `reboot` - перезагрузка системы.
 - `sudo apt install net-tools` - установка netstat.

![Вывод netstat -tan](materials/netstat_output.jpg)

*Вывод netstat -tan*

#### Флаги
 - `-t` - показать TCP-соединения (вместо UDP или других протоколов).
 - `-a` - вывести все соединения (включая слушающие порты и активные сессии).
 - `-n` - отображать адреса и порты в числовом формате (без DNS-резолвинга).

#### Столбцы
 - `Proto` - протокол.
 - `Recv-Q` - размер очереди принятых, но не обработанных данных (в байтах).
 - `Send-Q` - размер очереди отправленных, но не подтверждённых данных (в байтах).
 - `Local Address` - локальный IP:порт. Если 0.0.0.0 — сервер слушает все интерфейсы (см. ниже).
 - `Foreign Address` -	IP:порт удалённой стороны. Если 0.0.0.0:* — соединение ещё не установлено.
 - `State` - состояние соединения.

## Part 9. Установка и использование утилит **top**, **htop**

- `sudo apt install top htop` - установка top и htop.

#### Top
- uptime 17 min	
- количество авторизованных пользователей - 1	
- средняя загрузка системы (load average: 0,00, 0,00, 0,00)
- общее количество процессов - 104
- загрузка cpu (центрального процессора):
    - 0,0 us - пользовательские процессы
    - 0,0 sy - системные процессы
    - 0,0 ni - процессы с низким приоритетом
    - 100,0 id - процессор ничего не делает
    - 0,0 wa - ожидание ввода-вывода
- загрузка памяти:
    - 1971,3 всего памяти
    - 1329,8 свободной памяти
    - 155,1 используемая память
- 686 - pid процесса занимающего больше всего памяти (shift + m - сортировка по памяти)
- 1516 - pid процесса, занимающего больше всего процессорного времени (shift + p сортировка по времени)
#### Htop

![Сортировка по PID](materials/htop_sorted_by_pid.jpg)

*Сортировка по PID*


![Сортировка по PERCENT_CPU](materials/htop_sorted_by_cpu.jpg)

*Сортировка по PERCENT_CPU*


![Сортировка по PERCENT_MEM](materials/htop_sorted_by_mem.jpg)

*Сортировка по PERCENT_MEM*


![Сортировка по TIME](materials/htop_sorted_by_time.jpg)

*Сортировка по TIME*


![Отфильтрован для sshd](materials/htop_sshd.jpg)

*Отфильтрован для sshd*


![Поиск syslog](materials/htop_find_syslog.jpg)

*Поиск syslog*


![С добавленным выводом hostname, clock и uptime](materials/htop_with_hostname_uptime_time.jpg)

*С добавленным выводом hostname, clock и uptime*

## Part 10. Использование утилиты **fdisk**

 - Название жесткого диска: VBOX HARDDISK
 - Размер жесткого диска: 25 GiB (26443545600 байт)
 - Количество секторов: 52428800 секторов
 - Размер swap: 2 GiB (2048 MiB, что соответствует 2147483648 байт, выделено для раздела /dev/sda2)

## Part 11. Использование утилиты **df** 

 - df
 - - Размер раздела: 11758760 кБ
 - - Размер занятого пространства: 5008836 кБ
 - - Размер свободного пространства: 6130756 кБ
 - - Процент использования: 45%

 - df -Th.
 - - Размер раздела: 12G
 - - Размер занятого пространства: 4.8G
 - - Размер свободного пространства: 5.9G
 - - Процент использования: 45%
 - - Тип файловой системы: ext4

## Part 12. Использование утилиты **du**

![du](materials/du.jpg)

*Размер папок /home, /var, /var/log, размер всего содержимого в /var/log*

## Part 13. Установка и использование утилиты **ncdu**

 - `sudo apt install ncdu` - установка ncdu

![Команда для вывода](materials/ncdu_command.jpg)

*Команда для вывода*


![Размер /var/log/](materials/ncdu_var_log.jpg)

*Размер /var/log/*


![Размер /var/](materials/ncdu_var.jpg)

*Размер /var/*


![Размер /home/](materials/ncdu_var_log.jpg)

*Размер /home/*

## Part 14. Работа с системными журналами


 - Время последней успешной авторизации: Jun 14 03:35:59
 - Имя пользователя: new_user
 - Метод входа в систему: LOGIN (uid=0)

 - `sudo systemctl restart sshd` - рестарт службы ssh

![Запись в логах о рестарте ssh](materials/log_ssh_restart.jpg)

*Запись в логах о рестарте ssh*


## Part 15. Использование планировщика заданий **CRON**

 - `crontab -l 2>/dev/null; echo "*/2 * * * * uptime >> /tmp/uptime.log") | crontab -` - запуск uptime каждые 2 минуты

![Текущие задачи cron](materials/list_of_tasks.jpg)

*Текущие задачи cron*

![Выполнение uptime](materials/uptime_in_logs.jpg)

*Выполнение uptime*

![Пустой список задач cron](materials/empty_list_of_tasks.jpg)

*Пустой список задач cron*
