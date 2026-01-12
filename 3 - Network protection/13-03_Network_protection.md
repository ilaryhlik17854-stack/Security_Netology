# Домашнее задание к занятию «Защита сети» - ```Рыхлик Илья Александрович```


### Подготовка к выполнению заданий

1. Подготовка защищаемой системы:

- установите **Suricata**,
![13-03-01](https://github.com/ilaryhlik17854-stack/Security_Netology/blob/main/3%20-%20Network%20protection/img/13-03-01.png?raw=true)
- установите **Fail2Ban**.
![13-03-02](https://github.com/ilaryhlik17854-stack/Security_Netology/blob/main/3%20-%20Network%20protection/img/13-03-02.png?raw=true)
2. Подготовка системы злоумышленника: установите **nmap** и **thc-hydra** либо скачайте и установите **Kali linux**.

Обе системы должны находится в одной подсети.

------

# Задание 1

Проведите разведку системы и определите, какие сетевые службы запущены на защищаемой системе:

**sudo nmap -sA < ip-адрес >**

**sudo nmap -sT < ip-адрес >**

**sudo nmap -sS < ip-адрес >**

**sudo nmap -sV < ip-адрес >**

По желанию можете поэкспериментировать с опциями: https://nmap.org/man/ru/man-briefoptions.html.


*В качестве ответа пришлите события, которые попали в логи Suricata и Fail2Ban, прокомментируйте результат.*

## Решение 1

Скрин сканировния nmap c машины kalilinux
![13-03-03](https://github.com/ilaryhlik17854-stack/Security_Netology/blob/main/3%20-%20Network%20protection/img/13-03-03.png?raw=true)

Логи на атакуемой машине 
![13-03-04](https://github.com/ilaryhlik17854-stack/Security_Netology/blob/main/3%20-%20Network%20protection/img/13-03-04.png?raw=true)
```
sudo nmap -sA 192.168.100.143
Логи отсутствуют

sudo nmap -sT 192.168.100.143
01/12/2026-20:58:16.204333  [**] [1:2010937:3] ET SCAN Suspicious inbound to mySQL port 3306 [**] [Classification: Potentially Bad Traffic] [Priority: 2] {TCP} 192.168.100.13:55720 -> 192.168.100.143:3306
01/12/2026-20:58:16.208994  [**] [1:2010939:3] ET SCAN Suspicious inbound to PostgreSQL port 5432 [**] [Classification: Potentially Bad Traffic] [Priority: 2] {TCP} 192.168.100.13:53922 -> 192.168.100.143:5432
01/12/2026-20:58:16.209746  [**] [1:2010936:3] ET SCAN Suspicious inbound to Oracle SQL port 1521 [**] [Classification: Potentially Bad Traffic] [Priority: 2] {TCP} 192.168.100.13:50918 -> 192.168.100.143:1521
01/12/2026-20:58:16.215712  [**] [1:2010935:3] ET SCAN Suspicious inbound to MSSQL port 1433 [**] [Classification: Potentially Bad Traffic] [Priority: 2] {TCP} 192.168.100.13:33036 -> 192.168.100.143:1433
01/12/2026-20:58:16.218480  [**] [1:2002910:6] ET SCAN Potential VNC Scan 5800-5820 [**] [Classification: Attempted Information Leak] [Priority: 2] {TCP} 192.168.100.13:38776 -> 192.168.100.143:5811

sudo nmap -sS 192.168.100.143
01/12/2026-20:58:33.000215  [**] [1:2010937:3] ET SCAN Suspicious inbound to mySQL port 3306 [**] [Classification: Potentially Bad Traffic] [Priority: 2] {TCP} 192.168.100.13:56623 -> 192.168.100.143:3306
01/12/2026-20:58:33.002892  [**] [1:2010939:3] ET SCAN Suspicious inbound to PostgreSQL port 5432 [**] [Classification: Potentially Bad Traffic] [Priority: 2] {TCP} 192.168.100.13:56623 -> 192.168.100.143:5432
01/12/2026-20:58:33.005089  [**] [1:2010935:3] ET SCAN Suspicious inbound to MSSQL port 1433 [**] [Classification: Potentially Bad Traffic] [Priority: 2] {TCP} 192.168.100.13:56623 -> 192.168.100.143:1433
01/12/2026-20:58:33.013988  [**] [1:2010936:3] ET SCAN Suspicious inbound to Oracle SQL port 1521 [**] [Classification: Potentially Bad Traffic] [Priority: 2] 

sudo nmap -sV 192.168.100.143
{TCP} 192.168.100.13:56623 -> 192.168.100.143:1521
01/12/2026-20:58:45.767007  [**] [1:2010937:3] ET SCAN Suspicious inbound to mySQL port 3306 [**] [Classification: Potentially Bad Traffic] [Priority: 2] {TCP} 192.168.100.13:45284 -> 192.168.100.143:3306
01/12/2026-20:58:45.770349  [**] [1:2010935:3] ET SCAN Suspicious inbound to MSSQL port 1433 [**] [Classification: Potentially Bad Traffic] [Priority: 2] {TCP} 192.168.100.13:45284 -> 192.168.100.143:1433
01/12/2026-20:58:45.772410  [**] [1:2010939:3] ET SCAN Suspicious inbound to PostgreSQL port 5432 [**] [Classification: Potentially Bad Traffic] [Priority: 2] {TCP} 192.168.100.13:45284 -> 192.168.100.143:5432
01/12/2026-20:58:45.771316  [**] [1:2010936:3] ET SCAN Suspicious inbound to Oracle SQL port 1521 [**] [Classification: Potentially Bad Traffic] [Priority: 2] {TCP} 192.168.100.13:45284 -> 192.168.100.143:1521
```
Логов в fail2ban нету - так как попыток авторизации не происходит

Вывод:
При сканирование nmap мы видем как реагирут атакуемая машино с ситемой предупреждения вторжения и попытки прослушить открытые порты
Едиственное при сканировании sudo nmap -sA 192.168.100.143 логов у нас нету (Nmap -sA (TCP ACK Scan) — опция утилиты Nmap, которая использует TCP-пакеты с установленным флагом ACK для сканирования портов. Этот тип сканирования не определяет открытые порты, но помогает выявить правила брандмауэров и фильтруемые ими порты)

------

### Задание 2

Проведите атаку на подбор пароля для службы SSH:

**hydra -L users.txt -P pass.txt < ip-адрес > ssh**

1. Настройка **hydra**: 
 
 - создайте два файла: **users.txt** и **pass.txt**;
 - в каждой строчке первого файла должны быть имена пользователей, второго — пароли. В нашем случае это могут быть случайные строки, но ради эксперимента можете добавить имя и пароль существующего пользователя.

Дополнительная информация по **hydra**: https://kali.tools/?p=1847.

2. Включение защиты SSH для Fail2Ban:

-  открыть файл /etc/fail2ban/jail.conf,
-  найти секцию **ssh**,
-  установить **enabled**  в **true**.

Дополнительная информация по **Fail2Ban**:https://putty.org.ru/articles/fail2ban-ssh.html.

## до влючения fail2ban

![13-03-05](https://github.com/ilaryhlik17854-stack/Security_Netology/blob/main/3%20-%20Network%20protection/img/13-03-05.png?raw=true)

```
логи suricata
01/12/2026-21:23:08.381219  [**] [1:2003068:7] ET SCAN Potential SSH Scan OUTBOUND [**] [Classification: Attempted Information Leak] [Priority: 2] {TCP} 192.168.100.13:39816 -> 192.168.100.143:22
01/12/2026-21:23:08.393601  [**] [1:2260002:1] SURICATA Applayer Detect protocol only one direction [**] [Classification: Generic Protocol Command Decode] [Priority: 3] {TCP} 192.168.100.143:22 -> 192.168.100.13:39832
01/12/2026-21:23:08.394896  [**] [1:2260002:1] SURICATA Applayer Detect protocol only one direction [**] [Classification: Generic Protocol Command Decode] [Priority: 3] {TCP} 192.168.100.143:22 -> 192.168.100.13:39846
01/12/2026-21:23:08.401909  [**] [1:2003068:7] ET SCAN Potential SSH Scan OUTBOUND [**] [Classification: Attempted Information Leak] [Priority: 2] {TCP} 192.168.100.13:39854 -> 192.168.100.143:22
01/12/2026-21:23:08.404855  [**] [1:2260002:1] SURICATA Applayer Detect protocol only one direction [**] [Classification: Generic Protocol Command Decode] [Priority: 3] {TCP} 192.168.100.143:22 -> 192.168.100.13:39870
01/12/2026-21:23:08.404943  [**] [1:2006546:9] ET SCAN LibSSH Based Frequent SSH Connections Likely BruteForce Attack [**] [Classification: Attempted Administrator Privilege Gain] [Priority: 1] {TCP} 192.168.100.13:39870 -> 192.168.100.143:22
01/12/2026-21:23:08.407934  [**] [1:2003068:7] ET SCAN Potential SSH Scan OUTBOUND [**] [Classification: Attempted Information Leak] [Priority: 2] {TCP} 192.168.100.13:39886 -> 192.168.100.143:22
01/12/2026-21:23:08.418868  [**] [1:2260002:1] SURICATA Applayer Detect protocol only one direction [**] [Classification: Generic Protocol Command Decode] [Priority: 3] {TCP} 192.168.100.143:22 -> 192.168.100.13:39896
01/12/2026-21:23:10.572780  [**] [1:2003068:7] ET SCAN Potential SSH Scan OUTBOUND [**] [Classification: Attempted Information Leak] [Priority: 2] {TCP} 192.168.100.13:39924 -> 192.168.100.143:22
01/12/2026-21:23:11.210273  [**] [1:2003068:7] ET SCAN Potential SSH Scan OUTBOUND [**] [Classification: Attempted Information Leak] [Priority: 2] {TCP} 192.168.100.13:39964 -> 192.168.100.143:22
01/12/2026-21:23:11.210764  [**] [1:2260002:1] SURICATA Applayer Detect protocol only one direction [**] [Classification: Generic Protocol Command Decode] [Priority: 3] {TCP} 192.168.100.143:22 -> 192.168.100.13:39964
01/12/2026-21:23:11.437540  [**] [1:2260002:1] SURICATA Applayer Detect protocol only one direction [**] [Classification: Generic Protocol Command Decode] [Priority: 3] {TCP} 192.168.100.143:22 -> 192.168.100.13:39976
01/12/2026-21:23:14.664157  [**] [1:2003068:7] ET SCAN Potential SSH Scan OUTBOUND [**] [Classification: Attempted Information Leak] [Priority: 2] {TCP} 192.168.100.13:40014 -> 192.168.100.143:22
01/12/2026-21:23:14.664807  [**] [1:2260002:1] SURICATA Applayer Detect protocol only one direction [**] [Classification: Generic Protocol Command Decode] [Priority: 3] {TCP} 192.168.100.143:22 -> 192.168.100.13:39996


логи fail2ban
Jan 12 21:23:08 ubuntuserver2204 sshd[1767]: Received disconnect from 192.168.100.13 port 35234:11: Bye Bye [preauth]
Jan 12 21:23:08 ubuntuserver2204 sshd[1767]: Disconnected from invalid user Admin 192.168.100.13 port 35234 [preauth]
Jan 12 21:23:08 ubuntuserver2204 sshd[1768]: Disconnected from invalid user Admin 192.168.100.13 port 35250 [preauth]
Jan 12 21:23:08 ubuntuserver2204 sshd[1765]: Disconnected from invalid user Admin 192.168.100.13 port 35216 [preauth]
Jan 12 21:23:08 ubuntuserver2204 sshd[1787]: Invalid user admin from 192.168.100.13 port 39798
Jan 12 21:23:08 ubuntuserver2204 sshd[1787]: pam_unix(sshd:auth): check pass; user unknown
Jan 12 21:23:08 ubuntuserver2204 sshd[1787]: pam_unix(sshd:auth): authentication failure; logname= uid=0 euid=0 tty=ssh ruser= rhost=192.168.100.13
Jan 12 21:23:08 ubuntuserver2204 sshd[1789]: Invalid user admin from 192.168.100.13 port 39802
Jan 12 21:23:08 ubuntuserver2204 sshd[1790]: Invalid user admin from 192.168.100.13 port 39816
Jan 12 21:23:08 ubuntuserver2204 sshd[1789]: pam_unix(sshd:auth): check pass; user unknown
Jan 12 21:23:08 ubuntuserver2204 sshd[1789]: pam_unix(sshd:auth): authentication failure; logname= uid=0 euid=0 tty=ssh ruser= rhost=192.168.100.13
Jan 12 21:23:08 ubuntuserver2204 sshd[1790]: pam_unix(sshd:auth): check pass; user unknown
Jan 12 21:23:08 ubuntuserver2204 sshd[1790]: pam_unix(sshd:auth): authentication failure; logname= uid=0 euid=0 tty=ssh ruser= rhost=192.168.100.13
Jan 12 21:23:08 ubuntuserver2204 sshd[1794]: Invalid user admin from 192.168.100.13 port 39840
Jan 12 21:23:08 ubuntuserver2204 sshd[1794]: pam_unix(sshd:auth): check pass; user unknown
Jan 12 21:23:08 ubuntuserver2204 sshd[1794]: pam_unix(sshd:auth): authentication failure; logname= uid=0 euid=0 tty=ssh ruser= rhost=192.168.100.13
Jan 12 21:23:08 ubuntuserver2204 sshd[1793]: Invalid user admin from 192.168.100.13 port 39828
Jan 12 21:23:08 ubuntuserver2204 sshd[1793]: pam_unix(sshd:auth): check pass; user unknown
Jan 12 21:23:08 ubuntuserver2204 sshd[1793]: pam_unix(sshd:auth): authentication failure; logname= uid=0 euid=0 tty=ssh ruser= rhost=192.168.100.13
Jan 12 21:23:08 ubuntuserver2204 sshd[1798]: Invalid user user from 192.168.100.13 port 39868
Jan 12 21:23:08 ubuntuserver2204 sshd[1796]: Invalid user user from 192.168.100.13 port 39854
Jan 12 21:23:08 ubuntuserver2204 sshd[1797]: Invalid user user from 192.168.100.13 port 39866
Jan 12 21:23:08 ubuntuserver2204 sshd[1799]: Invalid user user from 192.168.100.13 port 39880
Jan 12 21:23:08 ubuntuserver2204 sshd[1800]: Invalid user user from 192.168.100.13 port 39886
Jan 12 21:23:08 ubuntuserver2204 sshd[1798]: pam_unix(sshd:auth): check pass; user unknown
Jan 12 21:23:08 ubuntuserver2204 sshd[1798]: pam_unix(sshd:auth): authentication failure; logname= uid=0 euid=0 tty=ssh ruser= rhost=192.168.100.13
Jan 12 21:23:08 ubuntuserver2204 sshd[1796]: pam_unix(sshd:auth): check pass; user unknown
Jan 12 21:23:08 ubuntuserver2204 sshd[1796]: pam_unix(sshd:auth): authentication failure; logname= uid=0 euid=0 tty=ssh ruser= rhost=192.168.100.13
Jan 12 21:23:08 ubuntuserver2204 sshd[1797]: pam_unix(sshd:auth): check pass; user unknown
Jan 12 21:23:08 ubuntuserver2204 sshd[1797]: pam_unix(sshd:auth): authentication failure; logname= uid=0 euid=0 tty=ssh ruser= rhost=192.168.100.13
Jan 12 21:23:08 ubuntuserver2204 sshd[1799]: pam_unix(sshd:auth): check pass; user unknown
Jan 12 21:23:08 ubuntuserver2204 sshd[1799]: pam_unix(sshd:auth): authentication failure; logname= uid=0 euid=0 tty=ssh ruser= rhost=192.168.100.13
Jan 12 21:23:08 ubuntuserver2204 sshd[1800]: pam_unix(sshd:auth): check pass; user unknown
Jan 12 21:23:08 ubuntuserver2204 sshd[1800]: pam_unix(sshd:auth): authentication failure; logname= uid=0 euid=0 tty=ssh ruser= rhost=192.168.100.13
```

## сканирование при включенном fail2ban
видет в файле /var/log/auth.log переборку и блокирует соединение с хостом

![13-03-06](https://github.com/ilaryhlik17854-stack/Security_Netology/blob/main/3%20-%20Network%20protection/img/13-03-06.png?raw=true)

*В качестве ответа пришлите события, которые попали в логи Suricata и Fail2Ban, прокомментируйте результат.*
