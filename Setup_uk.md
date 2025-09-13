# Встановлення та налаштування TinyOPDS

## Системні вимоги

### Мінімальні вимоги
- **Для малих бібліотек (до 50 000 книг):**
  - Процесор: ARM Cortex-A53 1 ГГц або x86/x64 1 ГГц
  - Пам'ять: 1 ГБ RAM
  - Місце на диску: 100 МБ + розмір бази даних
  - ОС: Windows 10 версії 1903+, Windows 11, Windows 7 SP1/8/8.1 (потребує встановлення .NET 4.8), Linux, macOS 10.12+
  - .NET Framework: 4.8 (для Windows)
  - Працює навіть на Raspberry Pi Zero 2 W

### Рекомендовані вимоги
- **Для великих бібліотек (500 000+ книг):**
  - Процесор: багатоядерний 2+ ГГц
  - Пам'ять: мінімум 4 ГБ RAM
  - Місце на диску: 500 МБ + розмір бази даних
  - SSD диск для швидкого сканування

> **Примітка:** Розмір бази даних становить приблизно 3-4 МБ на 1000 книг. Для бібліотеки у 500 000 книг база даних займе близько 1.7 ГБ.

## Встановлення GUI версії

### Windows

1. Завантажте останню версію з [GitHub Releases](https://github.com/sensboston/tinyopds/releases)
2. Розпакуйте архів до будь-якої папки
3. Для Windows 7 SP1, 8, 8.1 - встановіть [.NET Framework 4.8](https://dotnet.microsoft.com/download/dotnet-framework/net48) якщо його немає
4. Запустіть `TinyOPDS.exe`

Програма повністю портативна і не потребує встановлення. Всі налаштування зберігаються у файлі `TinyOPDS.config` в папці програми.

> **Примітка:** Windows 10 версії 1903 і вище, а також Windows 11 вже включають .NET Framework 4.8.

### Linux

#### Встановлення Mono

**Ubuntu/Debian:**
```bash
sudo apt update
sudo apt install mono-complete
```

**Fedora/CentOS/RHEL:**
```bash
sudo dnf install mono-complete
```

**Arch Linux:**
```bash
sudo pacman -S mono
```

**openSUSE:**
```bash
sudo zypper install mono-complete
```

#### Запуск TinyOPDS

```bash
# Зробіть файл виконуваним
chmod +x TinyOPDS.exe

# Запустіть через Mono
mono TinyOPDS.exe
```

### macOS

#### Встановлення Mono

**Через Homebrew (рекомендовано):**
```bash
# Встановіть Homebrew якщо його немає
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# Встановіть Mono
brew install mono
```

**Через офіційний встановлювач:**
1. Завантажте Mono з [офіційного сайту](https://www.mono-project.com/download/stable/#download-mac)
2. Запустіть .pkg встановлювач
3. Слідуйте інструкціям

#### Запуск TinyOPDS

```bash
# Перейдіть до папки з програмою
cd /path/to/tinyopds

# Запустіть через Mono
mono TinyOPDS.exe
```

## Встановлення консольної версії як служби

TinyOPDSCLI може бути встановлений як системна служба для автоматичного запуску при завантаженні системи.

> **Важливо:** Перед встановленням служби рекомендується спочатку налаштувати всі параметри через GUI версію (TinyOPDS.exe), потім використовувати готовий файл конфігурації TinyOPDS.config для консольної версії.

### Windows

Консольна версія використовує SC.EXE для реєстрації служби Windows:

```cmd
# Відкрийте командний рядок від імені адміністратора

# Встановлення служби
TinyOPDSCLI.exe install

# Запуск служби
TinyOPDSCLI.exe start

# Зупинка служби
TinyOPDSCLI.exe stop

# Видалення служби
TinyOPDSCLI.exe uninstall
```

**Особливості Windows служби:**
- Встановлюється з автозапуском (delayed-auto)
- Працює під LocalSystem
- Налаштована політика відновлення (перезапуск при збої)
- Логи зберігаються у файл `TinyOPDS.log` в папці програми

### Linux

Встановлювач автоматично визначає систему ініціалізації (systemd або init.d):

```bash
# Потрібні права root
sudo mono TinyOPDSCLI.exe install

# Керування службою
sudo mono TinyOPDSCLI.exe start
sudo mono TinyOPDSCLI.exe stop
sudo mono TinyOPDSCLI.exe uninstall
```

#### Systemd (сучасні дистрибутиви)

При встановленні створюється файл `/etc/systemd/system/tinyopds.service`:

```ini
[Unit]
Description=TinyOPDS OPDS Server
After=network.target

[Service]
Type=simple
User=tinyopds
Group=tinyopds
WorkingDirectory=/opt/tinyopds
Environment="TINYOPDS_SERVICE=1"
ExecStart=/usr/bin/mono /opt/tinyopds/TinyOPDSCLI.exe start
Restart=always
RestartSec=10

[Install]
WantedBy=multi-user.target
```

**Розташування файлів:**
- Дані: `/var/lib/tinyopds/`
- Логи: `/var/log/tinyopds/`
- Конфігурація: в папці програми

#### Init.d (старі дистрибутиви)

Створюється скрипт `/etc/init.d/tinyopds` з підтримкою стандартних команд init.d (сам скрипт підтримує status, але TinyOPDSCLI.exe не має цієї команди)

### macOS

Використовується launchd для керування службою:

```bash
# Встановлення (потребує sudo для системної служби)
sudo mono TinyOPDSCLI.exe install

# Або встановлення для поточного користувача (без sudo)
mono TinyOPDSCLI.exe install

# Керування службою
mono TinyOPDSCLI.exe start
mono TinyOPDSCLI.exe stop
mono TinyOPDSCLI.exe uninstall
```

#### Системна служба (LaunchDaemon)

При встановленні з правами root створюється `/Library/LaunchDaemons/com.senssoft.tinyopds.plist`:
- Запускається при завантаженні системи
- Працює у фоні для всіх користувачів
- Логи: `/usr/local/var/log/tinyopds/`

#### Користувацька служба (LaunchAgent)

При встановленні без root створюється `~/Library/LaunchAgents/com.senssoft.tinyopds.plist`:
- Запускається при вході користувача
- Працює тільки для поточного користувача
- Логи: `~/Library/Logs/TinyOPDS/`

**Особливості macOS служби:**
- Автоматичний перезапуск при збої
- Затримка 5 секунд між перезапусками
- Підтримка Apple Silicon (M1/M2) та Intel

## Початкове налаштування

### 1. Налаштування бібліотеки

1. Запустіть TinyOPDS
2. Перейдіть на вкладку "Сканер"
3. Вкажіть шлях до папки з книгами
4. Натисніть "Почати сканування"

### 2. Налаштування сервера

1. Перейдіть на вкладку "Сервер"
2. Якщо в комп'ютері кілька мережевих карт, виберіть потрібний мережевий інтерфейс
3. Встановіть порт (за замовчуванням 8080)
4. Натисніть "Запустити сервер"

> **Примітка:** За замовчуванням сервер прослуховує всі мережеві інтерфейси. Вибір конкретного інтерфейсу потрібен тільки при наявності кількох мережевих карт.

### 3. Перевірка роботи

Відкрийте браузер і перейдіть за адресою:
- Локальний доступ: `http://localhost:8080/`
- Мережа: `http://[ваша-ip]:8080/`
- OPDS каталог: `http://[ваша-ip]:8080/opds`

## Файли конфігурації

> **Рекомендація:** Для консольної версії спочатку налаштуйте всі параметри через GUI версію, потім скопіюйте файл `TinyOPDS.config` в папку з `TinyOPDSCLI.exe`. Якщо обидва виконуваних файли знаходяться в одній папці, вони автоматично використовують спільний конфігураційний файл.

### Windows
- Налаштування: `TinyOPDS.config`
- База даних: `books.sqlite` в папці програми
- Логи: `TinyOPDS.log` в папці програми

### Linux/macOS
- Налаштування: `TinyOPDS.config`
- База даних: `books.sqlite` в папці програми
- Логи програми: `TinyOPDS.log` в папці програми
- Логи служби: `/var/log/tinyopds/` (Linux) або `~/Library/Logs/TinyOPDS/` (macOS)

## Консольна версія - TinyOPDSCLI

![](https://github.com/sensboston/tinyopds/blob/master/wiki/ss8.png?raw=true)

TinyOPDSCLI - версія програми для роботи з командного рядка, призначена для встановлення як системної служби.

**Доступні команди:**
- `install` - встановити та запустити TinyOPDS як службу Windows/Linux/macOS
- `uninstall` - видалити службу TinyOPDS
- `start` - запустити службу (або працювати в консольному режимі, якщо служба не встановлена)
- `stop` - зупинити службу
- `scan` - виконати сканування бібліотеки
- `encred user pwd` - закодувати облікові дані для конфігурації

**Команда encred:**
Використовується для шифрування паролів користувачів при налаштуванні HTTP авторизації. Зашифрований пароль можна безпечно включити у файл конфігурації TinyOPDS.config.

```bash
# Windows
TinyOPDSCLI.exe encred admin mypassword

# Linux/macOS
mono TinyOPDSCLI.exe encred admin mypassword
```

Отриману зашифровану строку вставте в секцію авторизації файлу конфігурації.

**Примітка:** Команди керування службою потребують прав адміністратора.

### Встановлення як служби

**Windows:**
```cmd
TinyOPDSCLI.exe install
```

**Linux (з Mono):**
```bash
sudo mono TinyOPDSCLI.exe install
```

**macOS (з Mono):**
```bash
sudo mono TinyOPDSCLI.exe install
```

Після встановлення служба буде автоматично запускатися при завантаженні системи.

## Оновлення

1. Зупиніть службу/програму
2. Збережіть копію бази даних `books.sqlite`
3. Замініть файли програми новою версією
4. Запустіть програму/службу

База даних сумісна між версіями і не потребує конвертації.

## Усунення неполадок

### Служба не запускається

**Windows:**
```cmd
# Перевірте статус служби
sc query TinyOPDS

# Перегляд логів в Event Viewer
eventvwr.msc
```

**Linux:**
```bash
# Для systemd
sudo systemctl status tinyopds
sudo journalctl -u tinyopds -f

# Для init.d
sudo service tinyopds status
tail -f /var/log/tinyopds/*.log
```

**macOS:**
```bash
# Перевірка статусу
launchctl list | grep tinyopds

# Перегляд логів
tail -f ~/Library/Logs/TinyOPDS/*.log
# або для системної служби
tail -f /usr/local/var/log/tinyopds/*.log
```

### Помилка "Port already in use"

Змініть порт в налаштуваннях або знайдіть процес, що використовує порт:

```bash
# Linux/macOS
lsof -i :8080

# Windows
netstat -ano | findstr :8080
```

### Повільне сканування

- Використовуйте SSD для бази даних
- Виконайте первинне сканування на потужному комп'ютері
- Скопіюйте готову базу на цільовий пристрій

## Безпека

### Обмеження доступу

1. Використовуйте HTTP авторизацію (вкладка "Авторизація")
2. Налаштуйте файрвол для обмеження доступу за IP
3. Використовуйте VPN для віддаленого доступу

### Резервне копіювання

Регулярно зберігайте копії:
- База даних: `books.sqlite`
- Конфігурація: `*.config` файли

## Додаткові можливості

### Автоматичне сканування

Для Linux/macOS можна налаштувати cron завдання:

```bash
# Додайте в crontab
0 3 * * * mono /path/to/TinyOPDSCLI.exe scan
```

### Робота за проксі/NAT

Для доступу з інтернету:
1. Налаштуйте пробрі́с портів на роутері
2. Використовуйте динамічний DNS сервіс
3. Або встановіть зворотний проксі (nginx/Apache)