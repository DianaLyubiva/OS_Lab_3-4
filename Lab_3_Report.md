Lab_3_Report
# Report on lab2

## Завдання на лабораторну роботу.

### 1) Проаналізувати структуру файлу /etc/passwd та /etc/group, які поля в ній присутні, які користувачі в системі існують? Вкажіть кілька псевдокористувачів, як їх визначити?

Для аналізу облікових записів я переглянула вміст файлу `/etc/passwd` командою `cat`.

```
student@CsnKhai:~$ cat /etc/passwd
root:x:0:0:root:/root:/bin/bash
daemon:x:1:1:daemon:/usr/sbin:/usr/sbin/nologin
bin:x:2:2:bin:/bin:/usr/sbin/nologin
sys:x:3:3:sys:/dev:/usr/sbin/nologin
sync:x:4:65534:sync:/bin:/bin/sync
games:x:5:60:games:/usr/games:/usr/sbin/nologin
man:x:6:12:man:/var/cache/man:/usr/sbin/nologin
lp:x:7:7:lp:/var/spool/lpd:/usr/sbin/nologin
mail:x:8:8:mail:/var/mail:/usr/sbin/nologin
news:x:9:9:news:/var/spool/news:/usr/sbin/nologin
uucp:x:10:10:uucp:/var/spool/uucp:/usr/sbin/nologin
proxy:x:13:13:proxy:/bin:/usr/sbin/nologin
www-data:x:33:33:www-data:/var/www:/usr/sbin/nologin
backup:x:34:34:backup:/var/backups:/usr/sbin/nologin
list:x:38:38:Mailing List Manager:/var/list:/usr/sbin/nologin
irc:x:39:39:ircd:/var/run/ircd:/usr/sbin/nologin
gnats:x:41:41:Gnats Bug-Reporting System (admin):/var/lib/gnats:/usr/sbin/nologin
nobody:x:65534:65534:nobody:/nonexistent:/usr/sbin/nologin
libuuid:x:100:101::/var/lib/libuuid:
syslog:x:101:104::/home/syslog:/bin/false
messagebus:x:102:105::/var/run/dbus:/bin/false
sshd:x:103:65534::/var/run/sshd:/usr/sbin/nologin
student:x:1000:1000:Student KhAI,15,145367878,363547889:/home/student:/bin/bash
```

Кожен рядок описує одного користувача і складається із семи полів, розділених двокрапкою:

```
ім'я:пароль:UID:GID:коментар:домашній_каталог:оболонка
```

- ім'я — логін користувача;
- пароль — `x` означає, що хеш пароля зберігається у файлі `/etc/shadow`;
- UID — ідентифікатор користувача;
- GID — ідентифікатор основної групи;
- коментар (GECOS) — повне ім'я та контактні дані;
- домашній каталог;
- командна оболонка, яка запускається при вході.

У системі існує один звичайний користувач `student` (UID 1000), суперкористувач `root` (UID 0) та системні псевдокористувачі.

Псевдокористувачі — це облікові записи для роботи системних служб, а не людей. Їх можна визначити за низьким UID (менше 1000) та оболонкою `/usr/sbin/nologin` або `/bin/false`, яка забороняє інтерактивний вхід. Вивести їх можна командою `grep`:

```
student@CsnKhai:~$ grep nologin /etc/passwd
daemon:x:1:1:daemon:/usr/sbin:/usr/sbin/nologin
bin:x:2:2:bin:/bin:/usr/sbin/nologin
sys:x:3:3:sys:/dev:/usr/sbin/nologin
games:x:5:60:games:/usr/games:/usr/sbin/nologin
man:x:6:12:man:/var/cache/man:/usr/sbin/nologin
lp:x:7:7:lp:/var/spool/lpd:/usr/sbin/nologin
mail:x:8:8:mail:/var/mail:/usr/sbin/nologin
news:x:9:9:news:/var/spool/news:/usr/sbin/nologin
uucp:x:10:10:uucp:/var/spool/uucp:/usr/sbin/nologin
proxy:x:13:13:proxy:/bin:/usr/sbin/nologin
www-data:x:33:33:www-data:/var/www:/usr/sbin/nologin
backup:x:34:34:backup:/var/backups:/usr/sbin/nologin
list:x:38:38:Mailing List Manager:/var/list:/usr/sbin/nologin
irc:x:39:39:ircd:/var/run/ircd:/usr/sbin/nologin
gnats:x:41:41:Gnats Bug-Reporting System (admin):/var/lib/gnats:/usr/sbin/nologin
nobody:x:65534:65534:nobody:/nonexistent:/usr/sbin/nologin
sshd:x:103:65534::/var/run/sshd:/usr/sbin/nologin
```

Наприклад, `www-data` використовується веб-сервером, `sshd` — SSH-сервером, `mail` — поштовою системою, а `nobody` — для процесів з мінімальними правами.

Інформація про групи зберігається у файлі `/etc/group`:

```
student@CsnKhai:~$ cat /etc/group
root:x:0:
daemon:x:1:
bin:x:2:
sys:x:3:
adm:x:4:syslog,student
tty:x:5:
disk:x:6:
...
cdrom:x:24:student
...
sudo:x:27:student
...
dip:x:30:student
...
plugdev:x:46:student
...
student:x:1000:
lpadmin:x:109:student
sambashare:x:110:student
```

Кожен рядок має чотири поля:

```
назва_групи:пароль:GID:список_користувачів
```

Останнє поле містить користувачів, для яких ця група є додатковою. Наприклад, `student` входить до групи `sudo`, тому може виконувати команди з правами суперкористувача.

---

### 2) Які існують негласні діапазони UID? Що таке UID? Як його визначити?

UID (User Identifier) — це унікальне число, за яким система ідентифікує користувача. Ядро працює саме з UID, а не з іменем: власник файлу та права процесів визначаються за цим числом.

Визначити UID можна командою `id`:

```
student@CsnKhai:~$ id
uid=1000(student) gid=1000(student) groups=1000(student),4(adm),24(cdrom),27(sudo),30(dip),46(plugdev),109(lpadmin),110(sambashare)
student@CsnKhai:~$ id -u
1000
```

Діапазони UID задаються у файлі `/etc/login.defs`:

```
student@CsnKhai:~$ grep UID /etc/login.defs
UID_MIN                  1000
UID_MAX                 60000
#SYS_UID_MIN              100
#SYS_UID_MAX              999
```

Негласні діапазони UID:
- `0` — суперкористувач root;
- `1–99` — статичні системні облікові записи (daemon, bin, sys тощо);
- `100–999` — системні облікові записи, які створюються при встановленні програм (syslog, sshd, messagebus);
- `1000–60000` — звичайні користувачі;
- `65534` — користувач nobody.

---

### 3) Що таке GID? Як його визначити?

GID (Group Identifier) — це унікальне число, за яким система ідентифікує групу користувачів. Кожен користувач має одну основну групу (її GID записаний у `/etc/passwd`) і може входити до кількох додаткових груп.

Визначити GID основної групи можна командою `id -g`, а GID конкретної групи — у файлі `/etc/group`:

```
student@CsnKhai:~$ id -g
1000
student@CsnKhai:~$ grep student /etc/group
adm:x:4:syslog,student
cdrom:x:24:student
sudo:x:27:student
dip:x:30:student
plugdev:x:46:student
student:x:1000:
lpadmin:x:109:student
sambashare:x:110:student
```

Основна група `student` має GID 1000, а в інших рядках видно додаткові групи, до яких входить користувач.

---

### 4) Як визначити належність користувача до певної групи?

Список груп користувача виводить команда `groups`:

```
student@CsnKhai:~$ groups student
student : student adm cdrom sudo dip plugdev lpadmin sambashare
```

Щоб дізнатися, хто входить до конкретної групи, можна знайти її рядок у файлі `/etc/group`:

```
student@CsnKhai:~$ grep sudo /etc/group
sudo:x:27:student
```

Також групи користувача показує команда `id` (див. п. 2).

---

### 5) Які існують команди для додавання користувача до системи? Які основні параметри необхідні для створення користувача?

Для додавання користувача використовуються команди `useradd` (базова утиліта) та `adduser` (інтерактивний скрипт, що запитує всі дані). Я створила користувача `user1` командою `useradd`:

```
student@CsnKhai:~$ sudo useradd -m -s /bin/bash user1
```

Основні параметри:
- `-m` — створити домашній каталог `/home/user1`;
- `-s /bin/bash` — задати командну оболонку;
- також можна вказати `-d` (інший домашній каталог), `-u` (UID), `-g` (основну групу), `-G` (додаткові групи), `-c` (коментар).

`useradd` не встановлює пароль, тому я задала його командою `passwd`:

```
student@CsnKhai:~$ sudo passwd user1
Enter new UNIX password:
Retype new UNIX password:
passwd: password updated successfully
student@CsnKhai:~$ tail -2 /etc/passwd
student:x:1000:1000:Student KhAI,15,145367878,363547889:/home/student:/bin/bash
user1:x:1001:1001::/home/user1:/bin/bash
```

Новий користувач отримав наступний вільний UID 1001 і власну групу з GID 1001. Після цього я успішно увійшла під обліковим записом `user1` через нову SSH-сесію:

![Вхід під user1](user1_login.png)

---

### 6) Як змінити ім'я (ім'я облікового запису) існуючого користувача?

Ім'я облікового запису змінюється командою `usermod` з ключем `-l`. Перед цим потрібно завершити всі сесії користувача, інакше команда не виконається.

```
student@CsnKhai:~$ sudo usermod -l user1_mod user1
student@CsnKhai:~$ tail -2 /etc/passwd
student:x:1000:1000:Student KhAI,15,145367878,363547889:/home/student:/bin/bash
user1_mod:x:1001:1001::/home/user1:/bin/bash
```

Логін змінився на `user1_mod`, але UID і домашній каталог залишилися тими самими. Я увійшла під новим іменем і перевірила поточний каталог командою `pwd`:

![Вхід під user1_mod](user1_mod_pwd.png)

Домашній каталог залишився `/home/user1`, бо ключ `-l` змінює лише логін. Щоб перейменувати і каталог, потрібно додатково використати ключі `-d` (новий шлях) та `-m` (перенести вміст).

---

### 7) Що таке skell_dir? Яка його структура?

Skel directory (`/etc/skel`) — це шаблон домашнього каталогу. Під час створення користувача з ключем `-m` вміст цього каталогу автоматично копіюється в його новий домашній каталог.

```
student@CsnKhai:~$ ls -la /etc/skel
total 20
drwxr-xr-x  2 root root 4096 Sep 15  2015 .
drwxr-xr-x 83 root root 4096 Dec 17 16:14 ..
-rw-r--r--  1 root root  220 Apr  9  2014 .bash_logout
-rw-r--r--  1 root root 3637 Apr  9  2014 .bashrc
-rw-r--r--  1 root root  675 Apr  9  2014 .profile
```

Каталог містить стандартні файли налаштування оболонки:
- `.bash_logout` — виконується при виході з системи;
- `.bashrc` — налаштування інтерактивної оболонки bash;
- `.profile` — виконується при вході в систему.

Порівняння з домашнім каталогом нового користувача:

```
student@CsnKhai:~$ sudo ls -la /home/user1
total 32
drwxr-xr-x 3 user1_mod user1 4096 Dec 17 16:15 .
drwxr-xr-x 4 root      root  4096 Dec 17 16:10 ..
-rw------- 1 user1_mod user1   37 Dec 17 16:14 .bash_history
-rw-r--r-- 1 user1_mod user1  220 Apr  9  2014 .bash_logout
-rw-r--r-- 1 user1_mod user1 3637 Apr  9  2014 .bashrc
drwx------ 2 user1_mod user1 4096 Dec 17 16:11 .cache
-rw-r--r-- 1 user1_mod user1  675 Apr  9  2014 .profile
-rw------- 1 user1_mod user1   53 Dec 17 16:15 .Xauthority
```

Файли `.bash_logout`, `.bashrc` і `.profile` скопійовані з `/etc/skel` (однаковий розмір і дата), але їхнім власником став новий користувач. Файли `.bash_history`, `.cache` і `.Xauthority` з'явилися пізніше, після входу користувача в систему.

---

### 8) Як видалити користувача із системи (включаючи його поштову скриньку)?

Для демонстрації я створила тестового користувача `user2`:

```
student@CsnKhai:~$ sudo useradd -m -s /bin/bash user2
student@CsnKhai:~$ sudo passwd user2
Enter new UNIX password:
Retype new UNIX password:
passwd: password updated successfully
student@CsnKhai:~$ tail -3 /etc/passwd
student:x:1000:1000:Student KhAI,15,145367878,363547889:/home/student:/bin/bash
user1_mod:x:1001:1001::/home/user1:/bin/bash
user2:x:1002:1002::/home/user2:/bin/bash
```

Поштові скриньки користувачів зберігаються в каталозі `/var/mail`. Для `user2` скринька не створювалася, тому каталог порожній:

```
student@CsnKhai:~$ ls -l /var/mail
total 0
```

Користувач видаляється командою `userdel`. Ключ `-r` видаляє разом з обліковим записом його домашній каталог і поштову скриньку:

```
student@CsnKhai:~$ sudo userdel -r user2
userdel: user2 mail spool (/var/mail/user2) not found
student@CsnKhai:~$ tail -3 /etc/passwd
sshd:x:103:65534::/var/run/sshd:/usr/sbin/nologin
student:x:1000:1000:Student KhAI,15,145367878,363547889:/home/student:/bin/bash
user1_mod:x:1001:1001::/home/user1:/bin/bash
```

Повідомлення `mail spool not found` означає, що поштової скриньки не існувало, тому видаляти її не було потрібно. Запис `user2` зник з `/etc/passwd`.

---

### 9) Які потрібно використовувати команди та ключі для блокування та розблокування облікового запису користувача?

Обліковий запис блокується командою `usermod` з ключем `-L` (lock). Вона додає символ `!` на початок хешу пароля у файлі `/etc/shadow`, через що жоден введений пароль не збігається з хешем.

```
student@CsnKhai:~$ sudo usermod -L user1_mod
```

Після блокування спроба входу під `user1_mod` відхиляється:

```
login as: user1_mod
user1_mod@192.168.0.6's password:
Access denied
```

Розблокування виконується ключем `-U` (unlock), який прибирає символ `!`:

```
student@CsnKhai:~$ sudo usermod -U user1_mod
student@CsnKhai:~$ sudo tail -2 /etc/shadow
student:$6$P4asWwnP$aSjO1E/eDpsb7Pf7.ZXrehlFZJcrMvzOee.SgSicsMxwLa/t2QqFbUt0wPXdofNNk7uEy48zuQzgKZqO2kRCo/:20732:0:99999:7:::
user1_mod:$6$fncdeAnx$4ms0yHbg0J76SLxU52IhJnRb/Qa3/kPZGl41MYwDZND9Am.UP9Dzr.6oeOpkcvavSRWY89G.zlEWbRAXdl0jV1:20804:0:99999:7:::
```

Хеш пароля `user1_mod` знову починається з `$6$` без символу `!`, і вхід у систему став можливим:

![Вхід після розблокування](user1_mod_unlocked.png)

Аналогічно працюють команди `passwd -l` та `passwd -u`.

---

### 10) Як зняти пароль користувача та надати йому безпарольний вхід для подальшої зміни пароля?

Спочатку я зробила пароль користувача простроченим командою `passwd` з ключем `-e` (expire):

```
student@CsnKhai:~$ sudo passwd -e user1_mod
passwd: password expiry information changed.
```

При наступному вході система повідомила, що пароль прострочений, і вимагала його негайно змінити:

![Вимога змінити пароль](user1_mod_expired.png)

Потім я видалила пароль користувача ключем `-d` (delete). Хеш пароля у `/etc/shadow` стає порожнім, а позначка прострочення залишається, тому при вході без пароля система одразу вимагатиме задати новий.

```
student@CsnKhai:~$ sudo passwd -d user1_mod
passwd: password expiry information changed.
```

Через SSH увійти без пароля не вдалося:

```
login as: user1_mod
user1_mod@192.168.0.6's password:
Access denied
```

Це пов'язано з налаштуванням SSH-сервера `PermitEmptyPasswords no` у файлі `/etc/ssh/sshd_config`, яке з міркувань безпеки забороняє віддалений вхід із порожнім паролем. Безпарольний вхід можливий лише локально, через консоль системи.

---

### 11) Вивести розширений формат інформації про каталог, розповісти про інформаційні стовпці, що виводяться на термінал.

Розширений формат виводить команда `ls -l`:

```
student@CsnKhai:~$ ls -l
total 12
drwxrwxr-x 4 student student 4096 Dec 17 15:37 data
-rw-rw-r-- 1 student student    6 Dec 17 13:35 lab2
drwxrwxr-x 2 student student 4096 Dec 17 15:28 test
```

Стовпці виводу:
1. `drwxrwxr-x` — тип об'єкта (перший символ: `-` файл, `d` каталог, `l` посилання) та права доступу для власника, групи та інших;
2. `4` — кількість жорстких посилань (для каталогу — кількість підкаталогів плюс 2);
3. `student` — власник;
4. `student` — група;
5. `4096` — розмір у байтах;
6. `Dec 17 15:37` — дата й час останньої зміни;
7. `data` — ім'я файлу або каталогу.

Рядок `total 12` показує загальний обсяг, який займають файли каталогу на диску (у блоках по 1 КБ).

---

### 12) Які права доступу існують і для кого (тобто описати основні ролі)? Опишіть коротко абревіатуру прав доступу.

Права доступу в Linux задаються для трьох категорій (ролей):
- `u` (user) — власник файлу;
- `g` (group) — група, до якої належить файл;
- `o` (others) — усі інші користувачі.

Для кожної ролі існує три види прав:
- `r` (read) — читання файлу або перегляд списку файлів каталогу;
- `w` (write) — зміна файлу або створення й видалення файлів у каталозі;
- `x` (execute) — запуск файлу як програми або вхід у каталог.

Наприклад, права `-rw-rw-r--` у файлу `lab2` з п. 11 розшифровуються так:

```
-    rw-    rw-    r--
тип  user   group  others
```

Власник і група можуть читати й змінювати файл, інші користувачі можуть лише читати. Дефіс означає відсутність права.

---

### 13) Яка послідовність визначення відносин між файлом та користувачем?

Коли користувач звертається до файлу, система перевіряє права в такому порядку:

1. **root.** Якщо UID користувача дорівнює 0, доступ надається без перевірки прав (крім права на виконання, для якого потрібен хоча б один біт `x`).
2. **Власник.** Якщо UID користувача збігається з UID власника файлу, застосовуються права власника (`u`), і перевірка на цьому зупиняється.
3. **Група.** Якщо користувач не є власником, але входить до групи файлу (основної чи додаткової), застосовуються права групи (`g`).
4. **Інші.** Якщо жодна з умов не виконалась, застосовуються права для інших (`o`).

Застосовується лише одна категорія прав, перша, яка підійшла. Тому, наприклад, власник з правами `---` не зможе прочитати файл, навіть якщо інші мають право `r`.

---

### 14) Які команди використовуються для зміни власника файлу (каталогу) та режиму доступу до файлу? Наведіть приклади, продемонструйте на терміналі.

Права доступу змінюються командою `chmod`, а власник — командою `chown`.

Початкові права файлу `lab2`:

```
student@CsnKhai:~$ ls -l lab2
-rw-rw-r-- 1 student student 6 Dec 17 13:35 lab2
```

Я додала право на виконання власнику та групі за допомогою символьного запису `ug+x`, де `u` і `g` — ролі, `+` — додавання права, `x` — право на виконання:

```
student@CsnKhai:~$ chmod ug+x lab2
student@CsnKhai:~$ ls -l lab2
-rwxrwxr-- 1 student student 6 Dec 17 13:35 lab2
```

Потім змінила власника файлу на `user1_mod` командою `chown` (потребує прав суперкористувача):

```
student@CsnKhai:~$ sudo chown user1_mod lab2
student@CsnKhai:~$ ls -l lab2
-rwxrwxr-- 1 user1_mod student 6 Dec 17 13:35 lab2
```

Власником став `user1_mod`, а група залишилася `student`. Змінити одночасно власника і групу можна командою `chown user:group файл`, а лише групу — командою `chgrp`.

---

### 15) Наведіть приклад восьмеричного надання прав доступу. Опишіть umask.

У вісімковому записі кожна роль позначається однією цифрою, яка є сумою прав: `r` = 4, `w` = 2, `x` = 1. Я встановила файлу `lab2` права `755`:

```
student@CsnKhai:~$ sudo chmod 755 lab2
student@CsnKhai:~$ ls -l lab2
-rwxr-xr-x 1 user1_mod student 6 Dec 17 13:35 lab2
```

- `7` = 4+2+1 = `rwx` для власника;
- `5` = 4+1 = `r-x` для групи;
- `5` = 4+1 = `r-x` для інших.

Тут знадобився `sudo`, бо після п. 14 власником файлу є `user1_mod`, а змінювати права може лише власник або root.

`umask` — це маска, яка визначає, які права **забираються** в нових файлів і каталогів. Базові права для файлу — `666`, для каталогу — `777`, і з них віднімається значення маски.

```
student@CsnKhai:~$ umask
0002
student@CsnKhai:~$ touch newfile && mkdir newdir
student@CsnKhai:~$ ls -ld newfile newdir
drwxrwxr-x 2 student student 4096 Dec 17 16:33 newdir
-rw-rw-r-- 1 student student    0 Dec 17 16:33 newfile
```

При масці `0002` в інших забирається право на запис:
- файл: `666 − 002 = 664` → `rw-rw-r--`;
- каталог: `777 − 002 = 775` → `rwxrwxr-x`.

---

### 16) Дайте визначення sticky біт і механізму заміни ідентифікатора. Наведіть приклад файлів та каталогів із даними атрибутами.

**Sticky bit** — атрибут каталогу, при якому видаляти чи перейменовувати файли в ньому може лише власник файлу, власник каталогу або root, навіть якщо інші мають право на запис у каталог. Позначається літерою `t` на місці права `x` для інших. Приклад — каталог `/tmp`, куди всі користувачі можуть записувати файли, але не можуть видаляти чужі:

```
student@CsnKhai:~$ ls -ld /tmp
drwxrwxrwt 2 root root 4096 Dec 17 16:17 /tmp
```

**Механізм заміни ідентифікатора (SUID, SGID)** дозволяє програмі виконуватися з правами не того користувача, який її запустив, а власника або групи файлу.

**SUID** (Set User ID) — програма виконується з правами власника файлу. Позначається літерою `s` на місці права `x` власника. Наприклад, `passwd` належить root і має SUID, тому звичайний користувач може змінити свій пароль у файлі `/etc/shadow`, доступному лише root:

```
student@CsnKhai:~$ ls -l /bin/su /usr/bin/passwd
-rwsr-xr-x 1 root root 35300 Jul 15  2015 /bin/su
-rwsr-xr-x 1 root root 45420 Jul 15  2015 /usr/bin/passwd
```

**SGID** (Set Group ID) — програма виконується з правами групи файлу. Позначається літерою `s` на місці права `x` групи. Якщо SGID встановлено на каталог, нові файли в ньому успадковують групу каталогу. Наприклад, `wall` має групу `tty`, що дозволяє їй надсилати повідомлення на термінали всіх користувачів:

```
student@CsnKhai:~$ ls -l /usr/bin/wall
-rwxr-sr-x 1 root tty 18056 Aug  5  2015 /usr/bin/wall
```

Встановлюються ці атрибути командою `chmod`: `chmod +t` (sticky), `chmod u+s` (SUID), `chmod g+s` (SGID), або у вісімковому вигляді першою цифрою: `1` — sticky, `4` — SUID, `2` — SGID (наприклад, `chmod 4755 файл`).

---

### 17) Які атрибути файлу повинні бути присутніми у командному скрипті?

Щоб скрипт можна було запустити як програму (`./script.sh`), він повинен мати:

1. **Право на виконання** (`x`) для користувача, який його запускає. Без нього система видасть помилку `Permission denied`. Додається командою `chmod +x script.sh`.
2. **Право на читання** (`r`), бо інтерпретатор має прочитати вміст скрипта.
3. **Перший рядок shebang** — наприклад, `#!/bin/bash`, який вказує, яким інтерпретатором виконувати скрипт.

Без права на виконання скрипт усе одно можна запустити, передавши його інтерпретатору напряму: `bash script.sh`.

---

### Висновки

У ході виконання лабораторної роботи я вивчила структуру файлів `/etc/passwd` і `/etc/group`, поняття UID і GID та їхні діапазони. На практиці я створила, перейменувала, заблокувала, розблокувала та видалила облікові записи користувачів, а також керувала їхніми паролями. Також я розібралася з системою прав доступу в Linux: ролями та видами прав, командами `chmod`, `chown` і `umask`, вісімковим записом прав і спеціальними атрибутами sticky bit, SUID та SGID.
