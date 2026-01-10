# Домашнее задание к занятию  «Защита хоста» - ```Рыхлик Илья Александрович```

---

# Задание 1

1. Установите **eCryptfs**.
2. Добавьте пользователя cryptouser.
3. Зашифруйте домашний каталог пользователя с помощью eCryptfs.


*В качестве ответа  пришлите снимки экрана домашнего каталога пользователя с исходными и зашифрованными данными.*  

```
sudo apt-get install ecryptfs-utils
```

![13-02-01](https://github.com/ilaryhlik17854-stack/Security_Netology/blob/main/2%20-%20Security%20hosts/img/13-02-01.png?raw=true)

Скрит создаст зашифрованный домашний каталог для пользователя 
```
ecryptfs-migrate-home -u cryptouser
```
![13-02-02](https://github.com/ilaryhlik17854-stack/Security_Netology/blob/main/2%20-%20Security%20hosts/img/13-02-02.png?raw=true)

![13-02-03](https://github.com/ilaryhlik17854-stack/Security_Netology/blob/main/2%20-%20Security%20hosts/img/13-02-03.png?raw=true)

---

### Задание 2

1. Установите поддержку **LUKS**.
2. Создайте небольшой раздел, например, 100 Мб.
3. Зашифруйте созданный раздел с помощью LUKS.

*В качестве ответа пришлите снимки экрана с поэтапным выполнением задания.*

Подключаем к VirtualBox дополнительеный диск 100 МБ
![13-02-04](https://github.com/ilaryhlik17854-stack/Security_Netology/blob/main/2%20-%20Security%20hosts/img/13-02-04.png?raw=true)

Перед шифрованием диска, найти подключенный диск. Запустим в терминале следующую утилиту:
```
fdisk –l
```
![13-02-05](https://github.com/ilaryhlik17854-stack/Security_Netology/blob/main/2%20-%20Security%20hosts/img/13-02-05.png?raw=true)

Для создания раздела воспользуемся утилитой ```parted```

```
sudo parted /dev/sdb
mklabel gpt
mkpart primary ext4 1MB 100MB
print
```

![13-02-06](https://github.com/ilaryhlik17854-stack/Security_Netology/blob/main/2%20-%20Security%20hosts/img/13-02-06.png?raw=true)

Создадим ключ шифрования, используя команду DD:
```
sudo dd if=/dev/urandom of=/root/secret.key bs=1024 count=2
```
Теперь отредактируем права доступа к файлу:
```
sudo chmod 0400 /root/secret.key
```
### шифрование раздела
если LUKS не стоит установим его
```
sudo apt-get install cryptsetup
```
После установки создадим шифрованный том с использованием сгенерированного ключа:
```
cryptsetup luksFormat /dev/sdb1 /root/secret.key
```
![13-02-07](https://github.com/ilaryhlik17854-stack/Security_Netology/blob/main/2%20-%20Security%20hosts/img/13-02-07.png?raw=true)

Теперь свяжем сгенерированный ключ с томом /dev/sdb1. Это позволит в дальнейшем пропускать процедуру авторизации при каждом обращении к разделу, а также скроет подсказки к паролю от других пользователей:
```
cryptsetup luksAddKey /dev/sdb1 /root/secret.key --key-file=/root/secret.key
```

После выполнения операции перейдем к конфигурированию. Сначала создадим промежуточный вариант подключения к шифрованному объекту. Для этого воспользуемся функцией LuksOpen:
```
cryptsetup luksOpen /dev/sdb1 secret --key-file=/root/secret.key
```
Создадим файловую систему для диска
```
mkfs.ext4 /dev/mapper/secret
cryptsetup -v status secret
```
![13-02-08](https://github.com/ilaryhlik17854-stack/Security_Netology/blob/main/2%20-%20Security%20hosts/img/13-02-08.png?raw=true)
![13-02-09](https://github.com/ilaryhlik17854-stack/Security_Netology/blob/main/2%20-%20Security%20hosts/img/13-02-09.png?raw=true)

### Монтирование тома
```
sudo mkdir -p /secret
sudo chmod 755 /secret
mount /dev/mapper/secret /secret
df –h
```
![13-02-10](https://github.com/ilaryhlik17854-stack/Security_Netology/blob/main/2%20-%20Security%20hosts/img/13-02-10.png?raw=true)

```
ls -l /dev/disk/by-uuid
export UUID="f790060c-735c-454d-9d22-35ce3ed484c0"
sudo echo "secret UUID=${UUID} /root/secret.key luks" >> /etc/crypttab
sudo echo "/dev/mapper/secret /secret auto" >> /etc/fstab
```
![13-02-11](https://github.com/ilaryhlik17854-stack/Security_Netology/blob/main/2%20-%20Security%20hosts/img/13-02-11.png?raw=true)





