# Домашнее задание к занятию «Уязвимости и атаки на информационные системы»

---

### Задание 1

Скачайте и установите виртуальную машину Metasploitable: https://sourceforge.net/projects/metasploitable/.

Это типовая ОС для экспериментов в области информационной безопасности, с которой следует начать при анализе уязвимостей.

Просканируйте эту виртуальную машину, используя **nmap**.

Попробуйте найти уязвимости, которым подвержена эта виртуальная машина.

Сами уязвимости можно поискать на сайте https://www.exploit-db.com/.

Для этого нужно в поиске ввести название сетевой службы, обнаруженной на атакуемой машине, и выбрать подходящие по версии уязвимости.

Ответьте на следующие вопросы:

- Какие сетевые службы в ней разрешены?
- Какие уязвимости были вами обнаружены? (список со ссылками: достаточно трёх уязвимостей)
  
*Приведите ответ в свободной форме.*  

---

### Решение 1

Для эксперимента используем две виртуальные машины 
Атакуемую: Linux metasploitable 2.6.24-16-server #1 SMP Thu Apr 10 13:58:00 UTC 2008 i686
192.168.100.172/24 (metasploitable)
Атакующую: Linux kalilinux 6.8.11-amd64 #1 SMP PREEMPT_DYNAMIC Kali 6.8.11-1kali2 (2024-05-30) x86_64
192.168.100.13/24

Используем команду nmap -sV для детального иследжования портов чтобы определить какие службы скрыты за портом

```
nmap -sV 192.168.100.172
```

# При сканирование обнаружены следующие открытые сетевые службы 

![13-01-01](https://github.com/ilaryhlik17854-stack/Security_Netology/blob/main/1%20-%20%20Vulnerabilities%20and%20attacks/img/13-01-01.png?raw=true)

Сссылки на уязвимости

21/tcp - open - ftp - vsftpd 2.3.4 - vsftpd 2.3.4 - (Backdoor Command Execution (Metasploit)) - https://www.exploit-db.com/exploits/17491

22/tcp - open - ssh - OpenSSH 4.7p1 Debian 8ubuntu1 (protocol 2.0) - (OpenSSH 2.3 < 7.7 - Username Enumeration) - https://www.exploit-db.com/exploits/45233

23/tcp - open - telnet - Linux telnetd - (Solaris 2.x/7.0/8 / IRIX 6.5.x / OpenBSD 2.x / NetBSD 1.x / Debian 3 / HP-UX 10 - 'TelnetD' Remote Buffer Overflow) - https://www.exploit-db.com/exploits/21018

25/tcp - open - smtp - Postfix smtpd - (Postfix SMTP 4.2.x < 4.2.48 - 'Shellshock' Remote Command Injection) - https://www.exploit-db.com/exploits/34896

139/tcp - open - netbios-ssn - Samba smbd 3.X - 4.X (workgroup: WORKGROUP) - (Samba 3.5.0 < 4.4.14/4.5.10/4.6.4 - 'is_known_pipename()' Arbitrary Module Load (Metasploit)) - https://www.exploit-db.com/exploits/42084

513/tcp - open - login - OpenBSD or Solaris rlogindOpenBSD - (Dynamic Loader chpass Privilege Escalation (Metasploit)) - https://www.exploit-db.com/exploits/47803

1099/tcp - open - java-rmi - GNU Classpath grmiregistry - (GNU Classpath 0.97.2 - 'gnu.java.security.util.PRNG' Class Entropy (2)) - https://www.exploit-db.com/exploits/32674

3306/tcp - open - mysql - MySQL 5.0.51a-3ubuntu5 - (Oracle MySQL < 5.1.50 - Privilege Escalation) - https://www.exploit-db.com/exploits/34796

и т.д.
---

### Задание 2

Проведите сканирование Metasploitable в режимах SYN, FIN, Xmas, UDP.

Запишите сеансы сканирования в Wireshark.

Ответьте на следующие вопросы:

- Чем отличаются эти режимы сканирования с точки зрения сетевого трафика?
- Как отвечает сервер?

*Приведите ответ в свободной форме.*

---

### Решение 2

для записи сканирования переведем машины в виртуальную сеть VMBox 
ip metasploitable: 192.168.56.102
ip kalilinux: 192.168.56.101

Зазват пекетов производим на kalilinux

1)  SYN: nmap -sS 192.168.56.102

![13-01-02](https://github.com/ilaryhlik17854-stack/Security_Netology/blob/main/1%20-%20%20Vulnerabilities%20and%20attacks/img/13-01-02.png?raw=true)

Это наиболее популярный и быстрый тип сканирования. Метод сканирования который отправляет TCP SYN пакеты для проверки состояния портов, при котором соединение не устанавливается до конца. 

Ответы хоста:
Если ответ (пакет с флагами SYN/ACK) получен, порт обозначается как открытый.
При получении пакета с флагом RST — как закрытый.
Если сканируемый компьютер не ответил, предполагается, что этот порт фильтруется брандмауэром.

![13-01-06](https://github.com/ilaryhlik17854-stack/Security_Netology/blob/main/1%20-%20%20Vulnerabilities%20and%20attacks/img/13-01-06.png?raw=true)

файл сканирования [TCP_SYN.pcapng](https://github.com/ilaryhlik17854-stack/Security_Netology/blob/main/1%20-%20%20Vulnerabilities%20and%20attacks/img/TCP_SYN.pcapng)

2) FIN: nmap -sF 192.168.56.102

![13-01-03](https://github.com/ilaryhlik17854-stack/Security_Netology/blob/main/1%20-%20%20Vulnerabilities%20and%20attacks/img/13-01-03.png?raw=true)

Это тип TCP-сканирования, при котором отправляется пакет FIN (завершение) на целевой хост. В отличие от SYN-сканирования, которое пытается установить соединение, FIN-сканирование просто отправляет пакет FIN и анализирует ответ. Это может быть полезно для обхода определенных брандмауеров или систем детектирования вторжений
Когда хост получает пакет TCP с флагом FIN
Закрытый порт — отправляет обратно пакет TCP RST (reset), указывающий на то, что порт закрыт.
Открытый порт — игнорирует нежелательный пакет FIN и не отвечает.

![13-01-07](https://github.com/ilaryhlik17854-stack/Security_Netology/blob/main/1%20-%20%20Vulnerabilities%20and%20attacks/img/13-01-07.png?raw=true)

файл сканирования [TCP_FIN.pcapng](https://github.com/ilaryhlik17854-stack/Security_Netology/blob/main/1%20-%20%20Vulnerabilities%20and%20attacks/img/TCP_FIN.pcapng)

3) Xmas: nmap -sX 192.168.56.102

![13-01-04](https://github.com/ilaryhlik17854-stack/Security_Netology/blob/main/1%20-%20%20Vulnerabilities%20and%20attacks/img/13-01-04.png?raw=true)

Это тип сканирования портов, при котором устанавливаются флаги FIN, PSH и URG в заголовке TCP. Этот тип сканирования назван "Xmas" (Рождественский), потому что установленные флаги напоминают ёлку. Он полезен для идентификации открытых или отфильтрованных портов на целевой системе.

Когда хост получает пакет Xmas-сканирования, он должен ответить RST (сброс) пакетом, если порт закрыт. Если порт открыт, хост должен отбросить пакет и не отвечать. Однако некоторые системы могут не отвечать правильно, что может помочь определить операционную систему или правила фаервола

![13-01-08](https://github.com/ilaryhlik17854-stack/Security_Netology/blob/main/1%20-%20%20Vulnerabilities%20and%20attacks/img/13-01-08.png?raw=true)

файл сканирования [TCP_Xmas.pcapng](https://github.com/ilaryhlik17854-stack/Security_Netology/blob/main/1%20-%20%20Vulnerabilities%20and%20attacks/img/TCP_Xmas.pcapng)

4) nmap -sU 192.168.56.102

![13-01-05](https://github.com/ilaryhlik17854-stack/Security_Netology/blob/main/1%20-%20%20Vulnerabilities%20and%20attacks/img/13-01-05.png?raw=true)

Метод сетевого сканирования, который позволяет выявлять открытые UDP-порты на целевой системе
Сканирующий хост посылает пустой UDP-пакет (только UDP-заголовок) и ждёт ответной реакции от сканируемого объекта

Ответы хоста:
Если послать UDP-пакет на закрытый порт, система ответит сообщением ICMP «порт недоступен». Отсутствие такого сообщения истолковывается как сигнал того, что порт открыт.

![13-01-09](https://github.com/ilaryhlik17854-stack/Security_Netology/blob/main/1%20-%20%20Vulnerabilities%20and%20attacks/img/13-01-09.png?raw=true)

файл сканирования [UDP.pcapng](https://github.com/ilaryhlik17854-stack/Security_Netology/blob/main/1%20-%20%20Vulnerabilities%20and%20attacks/img/UDP.pcapng)



