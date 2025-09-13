# Установка и настройка TinyOPDS

## Системные требования

### Минимальные требования
- **Для малых библиотек (до 50 000 книг):**
  - Процессор: ARM Cortex-A53 1 ГГц или x86/x64 1 ГГц
  - Память: 1 ГБ RAM
  - Место на диске: 100 МБ + размер базы данных
  - ОС: Windows 7+, Linux, macOS 10.12+
  - Работает даже на Raspberry Pi Zero 2 W

### Рекомендуемые требования
- **Для больших библиотек (500 000+ книг):**
  - Процессор: многоядерный 2+ ГГц
  - Память: минимум 4 ГБ RAM
  - Место на диске: 500 МБ + размер базы данных
  - SSD диск для быстрого сканирования

> **Примечание:** Размер базы данных составляет примерно 1 МБ на 1000 книг. Для библиотеки в 500 000 книг потребуется около 500 МБ для базы данных.

## Установка GUI версии

### Windows

1. Скачайте последнюю версию с [GitHub Releases](https://github.com/sensboston/tinyopds/releases)
2. Распакуйте архив в любую папку
3. Запустите `TinyOPDS.exe`

Программа полностью портативная и не требует установки. Все настройки сохраняются в файле `TinyOPDS.exe.config` в папке программы.

### Linux

#### Установка Mono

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
# Сделайте файл исполняемым
chmod +x TinyOPDS.exe

# Запустите через Mono
mono TinyOPDS.exe
```

### macOS

#### Установка Mono

**Через Homebrew (рекомендуется):**
```bash
# Установите Homebrew если его нет
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# Установите Mono
brew install mono
```

**Через официальный установщик:**
1. Скачайте Mono с [официального сайта](https://www.mono-project.com/download/stable/#download-mac)
2. Запустите .pkg установщик
3. Следуйте инструкциям

#### Запуск TinyOPDS

```bash
# Перейдите в папку с программой
cd /path/to/tinyopds

# Запустите через Mono
mono TinyOPDS.exe
```

## Установка консольной версии как службы

TinyOPDSCLI может быть установлен как системная служба для автоматического запуска при загрузке системы.

> **Важно:** Перед установкой службы рекомендуется сначала настроить все параметры через GUI версию (TinyOPDS.exe), затем использовать готовый файл конфигурации TinyOPDS.config для консольной версии.

### Windows

Консольная версия использует SC.EXE для регистрации службы Windows:

```cmd
# Откройте командную строку от имени администратора

# Установка службы
TinyOPDSCLI.exe install

# Запуск службы
TinyOPDSCLI.exe start

# Остановка службы
TinyOPDSCLI.exe stop

# Удаление службы
TinyOPDSCLI.exe uninstall
```

**Особенности Windows службы:**
- Устанавливается с автозапуском (delayed-auto)
- Работает под LocalSystem
- Настроена политика восстановления (перезапуск при сбое)
- Логи в Windows Event Log

### Linux

Установщик автоматически определяет систему инициализации (systemd или init.d):

```bash
# Требуются права root
sudo mono TinyOPDSCLI.exe install

# Управление службой
sudo mono TinyOPDSCLI.exe start
sudo mono TinyOPDSCLI.exe stop
sudo mono TinyOPDSCLI.exe uninstall
```

#### Systemd (современные дистрибутивы)

При установке создаётся файл `/etc/systemd/system/tinyopds.service`:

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

**Расположение файлов:**
- Данные: `/var/lib/tinyopds/`
- Логи: `/var/log/tinyopds/`
- Конфигурация: в папке программы

#### Init.d (старые дистрибутивы)

Создаётся скрипт `/etc/init.d/tinyopds` с поддержкой стандартных команд init.d (сам скрипт поддерживает status, но TinyOPDSCLI.exe не имеет этой команды)

### macOS

Используется launchd для управления службой:

```bash
# Установка (требует sudo для системной службы)
sudo mono TinyOPDSCLI.exe install

# Или установка для текущего пользователя (без sudo)
mono TinyOPDSCLI.exe install

# Управление службой
mono TinyOPDSCLI.exe start
mono TinyOPDSCLI.exe stop
mono TinyOPDSCLI.exe uninstall
```

#### Системная служба (LaunchDaemon)

При установке с правами root создаётся `/Library/LaunchDaemons/com.senssoft.tinyopds.plist`:
- Запускается при загрузке системы
- Работает в фоне для всех пользователей
- Логи: `/usr/local/var/log/tinyopds/`

#### Пользовательская служба (LaunchAgent)

При установке без root создаётся `~/Library/LaunchAgents/com.senssoft.tinyopds.plist`:
- Запускается при входе пользователя
- Работает только для текущего пользователя
- Логи: `~/Library/Logs/TinyOPDS/`

**Особенности macOS службы:**
- Автоматический перезапуск при сбое
- Задержка 5 секунд между перезапусками
- Поддержка Apple Silicon (M1/M2) и Intel

## Первоначальная настройка

### 1. Настройка библиотеки

1. Запустите TinyOPDS
2. Перейдите на вкладку "Сканер"
3. Укажите путь к папке с книгами
4. Нажмите "Начать сканирование"

### 2. Настройка сервера

1. Перейдите на вкладку "Сервер"
2. Выберите сетевой интерфейс (или 0.0.0.0 для всех)
3. Установите порт (по умолчанию 8080)
4. Нажмите "Запустить сервер"

### 3. Проверка работы

Откройте браузер и перейдите по адресу:
- Локальный доступ: `http://localhost:8080/`
- Сеть: `http://[ваш-ip]:8080/`
- OPDS каталог: `http://[ваш-ip]:8080/opds`

## Файлы конфигурации

### Windows
- Настройки: `TinyOPDS.exe.config` или `TinyOPDSCLI.exe.config`
- База данных: `books.sqlite` в папке программы

### Linux/macOS
- Настройки: `TinyOPDS.exe.config` или `TinyOPDSCLI.exe.config`
- База данных: `books.sqlite` в папке программы
- Логи службы: `/var/log/tinyopds/` (Linux) или `~/Library/Logs/TinyOPDS/` (macOS)

## Обновление

1. Остановите службу/программу
2. Сохраните копию базы данных `books.sqlite`
3. Замените файлы программы новой версией
4. Запустите программу/службу

База данных совместима между версиями и не требует конвертации.

## Устранение неполадок

### Служба не запускается

**Windows:**
```cmd
# Проверьте статус службы
sc query TinyOPDS

# Просмотр логов в Event Viewer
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
# Проверка статуса
launchctl list | grep tinyopds

# Просмотр логов
tail -f ~/Library/Logs/TinyOPDS/*.log
# или для системной службы
tail -f /usr/local/var/log/tinyopds/*.log
```

### Ошибка "Port already in use"

Измените порт в настройках или найдите процесс, использующий порт:

```bash
# Linux/macOS
lsof -i :8080

# Windows
netstat -ano | findstr :8080
```

### Медленное сканирование

- Используйте SSD для базы данных
- Выполните первичное сканирование на мощном компьютере
- Скопируйте готовую базу на целевое устройство

## Безопасность

### Ограничение доступа

1. Используйте HTTP авторизацию (вкладка "Авторизация")
2. Настройте файрвол для ограничения доступа по IP
3. Используйте VPN для удалённого доступа

### Резервное копирование

Регулярно сохраняйте копии:
- База данных: `books.sqlite`
- Конфигурация: `*.config` файлы

## Дополнительные возможности

### Автоматическое сканирование

Для Linux/macOS можно настроить cron задание:

```bash
# Добавьте в crontab
0 3 * * * mono /path/to/TinyOPDSCLI.exe scan
```

### Работа за прокси/NAT

Для доступа из интернета:
1. Настройте проброс портов на роутере
2. Используйте динамический DNS сервис
3. Или установите обратный прокси (nginx/Apache)