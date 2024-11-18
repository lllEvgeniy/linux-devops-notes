# Linux: Сеть, SSH, DNS, порты, iptables, утилиты

Материал для ответов на вопросы по сети, SSH, DNS, портам, iptables, ulimits, SELinux и утилитам.

---

## 1. SSH

### Какой файл отредактировать, чтобы отключить SSH-аутентификацию по паролю?

**Кратко:** Конфигурация сервера SSH — **/etc/ssh/sshd_config**. Параметр **PasswordAuthentication** установить в **no**.

```
PasswordAuthentication no
```

После изменения перезапустить sshd: `systemctl restart sshd` (или `sshd`).

**Дополнительно:** Рекомендуется оставить включённой аутентификацию по ключам (PubkeyAuthentication yes) и убедиться, что ключи уже настроены, иначе можно потерять доступ.

---

## 2. Файлы конфигурации ОС и сети

### В каком файле по умолчанию хранится информация об ОС и версии в Linux?

**Кратко:** Информация о дистрибутиве и версии обычно в:
- **/etc/os-release** (systemd, читается скриптами и командами вроде `hostnamectl`)
- **/etc/redhat-release** (RHEL/CentOS)
- **/etc/debian_version** (Debian/Ubuntu)

Ядро: **/proc/version**, **uname -a**.

---

### В каком файле можно поменять DNS-адреса на машине?

**Кратко:** Адреса DNS для резолва задаются в:
- **/etc/resolv.conf** (nameserver 8.8.8.8) — часто управляется системой (systemd-resolved, NetworkManager), поэтому правки могут перезаписываться.
- В дистрибутивах с NetworkManager — через конфиги в **/etc/NetworkManager/** или настройки соединения (nmcli, GUI).
- В systemd — **/etc/systemd/resolved.conf** при использовании systemd-resolved.

Для статической настройки вручную часто правят **/etc/resolv.conf** или отключают автоматическое управление (в зависимости от дистрибутива).

---

### Что в файле /etc/hosts?

**/etc/hosts** — статическая таблица «имя хоста → IP». Используется для локального разрешения имён до запроса к DNS. Формат:

```
127.0.0.1   localhost
192.168.1.10   myserver
```

Порядок разрешения имён задаётся в **/etc/nsswitch.conf** (строка `hosts:` — обычно сначала files, потом dns).

---

## 3. DNS и проверка доступности

### Как можно проверить, работает ли DNS-имя?

```bash
getent hosts example.com
dig example.com
nslookup example.com
host example.com
ping example.com
```

`getent hosts` использует настройки системы (nsswitch, resolv.conf). `dig`/`nslookup` показывают детали запроса/ответа DNS.

---

## 4. Порты и сеть

### Как можно посмотреть, какие порты заняты?

```bash
ss -tulnp
netstat -tulnp
lsof -i -P -n
```

- **ss -tulnp** — предпочтительно (быстрее, показывает процесс).
- **-t** — TCP, **-u** — UDP, **-l** — listening, **-n** — номера портов, **-p** — процесс.

---

### Как определить, открыт ли порт на удалённом хосте?

```bash
nc -zv host 80
telnet host 80
nmap -p 80 host
timeout 2 bash -c 'echo >/dev/tcp/host/80' 2>/dev/null && echo open
```

`nc -zv` — быстрая проверка TCP. Для UDP сложнее (нет гарантированного ответа).

---

### Есть nginx и apache. Как узнать, какой кем слушается порт?

```bash
ss -tulnp | grep -E ':80|:443'
lsof -i :80
lsof -i :443
```

По выводу видно PID и имя процесса (nginx или apache). Можно также: `fuser 80/tcp`, `fuser 443/tcp`.

---

### Каким образом можно скопировать файл с сервера на сервер?

- **scp:** `scp user@host:/path/file .` или `scp file user@host:/path/`
- **rsync:** `rsync -avz user@host:/path/ ./` (инкремент, сжатие)
- **sftp** (интерактивно)
- Через туннель или промежуточный хост при необходимости

---

## 5. iptables

### Какие есть цепочки iptables?

**В filter (по умолчанию):**
- **INPUT** — пакеты, пришедшие **на** хост.
- **FORWARD** — пакеты, проходящие **через** хост (маршрутизация).
- **OUTPUT** — пакеты, исходящие **с** хоста.

В **nat**: PREROUTING, INPUT, OUTPUT, POSTROUTING. В **mangle** — PREROUTING, INPUT, FORWARD, OUTPUT, POSTROUTING.

---

### Какие есть таблицы iptables?

- **filter** — фильтрация (принятие/отбрасывание). Цепочки: INPUT, FORWARD, OUTPUT.
- **nat** — NAT (SNAT, DNAT, MASQUERADE). Цепочки: PREROUTING, OUTPUT, POSTROUTING.
- **mangle** — изменение заголовков (TOS, TTL, маркировка). Все пять цепочек.
- **raw** — отказ от connection tracking для части пакетов (PREROUTING, OUTPUT).
- **security** — метки SELinux (если используется).

---

### Какие таблицы прописывал в iptables?

Ожидается личный опыт. Обычно: **filter** (INPUT/OUTPUT/FORWARD), **nat** (POSTROUTING для MASQUERADE, PREROUTING для DNAT).

---

### Как сохранить правила в iptables, чтобы они не затерлись при перезагрузке?

**Debian/Ubuntu:**
```bash
iptables-save > /etc/iptables/rules.v4
# или
netfilter-persistent save
```

**RHEL/CentOS:** пакет **iptables-services**, затем:
```bash
service iptables save
# или
iptables-save > /etc/sysconfig/iptables
```

В некоторых дистрибутивах правила задаются через systemd или скрипты в `/etc/network/` или firewalld — тогда сохранять нужно в формате этого инструмента.

---

### Работал с ufw?

Ожидается личный опыт. Кратко: **ufw** (Uncomplicated Firewall) — фронтенд к iptables/nftables. Включение: `ufw enable`, правила: `ufw allow 22/tcp`, `ufw deny from 1.2.3.4`, статус: `ufw status`. Правила применяются к iptables и при перезагрузке восстанавливаются (через скрипты ufw).

---

## 6. ulimits

### Что такое ulimits?

**Кратко:** **ulimits** — ограничения ресурсов для процессов пользователя (и их потомков): максимальное число открытых файлов (дескрипторов), размер core-файла, размер стека, число процессов и т.д. Задаются оболочкой (ulimit в bash) или через **/etc/security/limits.conf** и файлы в **/etc/security/limits.d/**.

**Примеры:**
```bash
ulimit -n    # max open files
ulimit -n 65535
```

В limits.conf:
```
* soft nofile 65535
* hard nofile 65535
```

Для systemd-сервисов можно задать **LimitNOFILE** в unit-файле.

---

## 7. SELinux

### Что такое SELinux?

**Кратко:** **SELinux** (Security-Enhanced Linux) — механизм принудительного контроля доступа (MAC). Политики задают, какой процесс с какой меткой может обращаться к какому объекту (файл, порт, сокет) с какой меткой. Даже при правах 777 доступ может быть запрещён политикой. Режимы: **Enforcing** (политика применяется), **Permissive** (логирование без запрета), **Disabled**.

**Проверка:** `getenforce`, `sestatus`. Временное отключение: в `/etc/selinux/config` SELINUX=permissive или enforcing; для полного отключения — disabled и перезагрузка.

---

## 8. Утилиты: поиск, размер, трафик

### Как найти файл, который заканчивается на .txt?

```bash
find /path -name '*.txt'
find /path -type f -name '*.txt'
```

---

### Как узнать, сколько весит файл? Папка?

- Файл: `ls -l file`, `stat file`
- Папка (с содержимым): `du -sh /path/to/dir`

---

### Из сети вырос трафик на 25-й порт. Как посмотреть, откуда в локальной сети трафик?

- **tcpdump:** `tcpdump -i any port 25 -n` (источники по IP).
- **ss/netstat:** кто держит соединения на порту 25: `ss -tnp | grep :25`.
- **iftop**, **nethogs** — по интерфейсам/процессам.
- Логи сервиса (например, почта), если логируют подключения.

По IP-источникам можно определить хост в локальной сети (arp, DHCP-логи, инвентарь).

---

### В контейнере без утилит — как посмотреть IP?

- **/proc:** `cat /proc/net/fib_trie` или `hostname -I` (если есть).
- Через **/sys:** например, `ls /sys/class/net/`, чтение адресов из подкаталогов.
- Если есть только shell: `ip addr` из базового образа или `cat /etc/hosts`, переменные окружения (часто передают IP в контейнер).

В минимальном образе без `ip`/`ifconfig`: смотреть **/proc/net** и **/sys/class/net/**.

---

## 9. Проверка сервиса на другом хосте (туннель)

### Сервер А (есть SSH), сервер Б (нет SSH), на Б сервис на порту 30080 — как убедиться, что сервис отвечает?

Если с А до Б есть сеть и порт 30080 доступен с А:
```bash
curl -v http://IP_B:30080
nc -zv IP_B 30080
```

Если с рабочей станции до Б нет прямого доступа, но есть SSH на А и с А до Б сеть есть:
- **SSH-туннель** с рабочей станции: `ssh -L 30080:IP_B:30080 user@A`, затем локально: `curl http://localhost:30080`.
- Или с А выполнить проверку: `curl http://IP_B:30080` и сообщить результат.

---

## 10. Оглавление по файлам

| Файл | Темы |
|------|------|
| **01-load-processes-signals.md** | Load Average, top, процессы, зомби, init, сигналы, дескрипторы, логи, I/O, большие данные |
| **02-filesystem-inode-disks.md** | Файловая система, inode, hard/soft link, df/du, место, фрагментация, LVM, RAID |
| **03-permissions-bash-sudo.md** | Права (включая suid/sgid/sticky), bash (переменные, set -e, $@, функции), sudo/su, systemd |
| **04-network-ssh-iptables-tools.md** | SSH, DNS, порты, iptables, ufw, ulimits, SELinux, поиск файлов, трафик |

Изучайте по порядку или по нужной теме; в каждом файле есть и краткие ответы, и углублённые пояснения для уверенных ответов на собеседовании.
