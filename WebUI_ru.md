# Веб-интерфейс TinyOPDS

## Технология

Веб-интерфейс TinyOPDS реализован через автоматическую конвертацию стандартного OPDS XML вывода в HTML код с помощью XSL-трансформации (xml2html.xsl). Это позволяет использовать один и тот же каталог как через OPDS-клиенты, так и через обычный браузер.

## Главная страница

![](https://github.com/sensboston/tinyopds/blob/master/wiki/webui_home.png?raw=true)

Веб-интерфейс работает на любом устройстве - от десктопа до смартфона. Адаптивный дизайн автоматически подстраивается под размер экрана.

## Страница книги

![](https://github.com/sensboston/tinyopds/blob/master/wiki/webui_author.png?raw=true)

Каждая книга может быть открыта для чтения прямо в браузере или скачана в исходном формате.

## Встроенная читалка - Universal Reader

### Чтение FB2

![](https://github.com/sensboston/tinyopds/blob/master/wiki/webui_reader_fb2_1.png?raw=true)

![](https://github.com/sensboston/tinyopds/blob/master/wiki/webui_reader_fb2_2.png?raw=true)

Встроенная читалка Universal Reader полностью поддерживает формат FB2:
- Все стили и форматирование текста
- Встроенные изображения 
- Оглавление с навигацией по главам
- Настройки шрифта и размера текста

### Чтение ePub

![](https://github.com/sensboston/tinyopds/blob/master/wiki/webui_reader_epub.png?raw=true)

Аналогичная поддержка для формата ePub с сохранением всего оформления книги.

### Навигация

![](https://github.com/sensboston/tinyopds/blob/master/wiki/webui_reader_toc.png?raw=true)

Удобная навигация по оглавлению - все главы доступны в один клик.

## Уникальная функция - автоматический перевод

![](https://github.com/sensboston/tinyopds/blob/master/wiki/webui_translate.png?raw=true)

![](https://github.com/sensboston/tinyopds/blob/master/wiki/webui_translated.png?raw=true)

**Важное преимущество:** Поскольку чтение происходит в обычном браузере, доступна встроенная функция автоматического перевода текста! Это особенно полезно для чтения книг на иностранных языках - функция, которой не обладают специализированные читалки на мобильных устройствах.

Chrome, Edge, Firefox и другие современные браузеры могут переводить текст книги "на лету", сохраняя при этом форматирование и структуру.

## Мобильная версия

![](https://github.com/sensboston/tinyopds/blob/master/wiki/webui_mobile_home.png?raw=true)

![](https://github.com/sensboston/tinyopds/blob/master/wiki/webui_mobile_book.png?raw=true)

Веб-интерфейс отлично работает на мобильных устройствах. Интерфейс автоматически адаптируется под размер экрана, обеспечивая комфортное чтение на смартфонах и планшетах.

## Поиск

![](https://github.com/sensboston/tinyopds/blob/master/wiki/webui_search.png?raw=true)

Быстрый поиск по библиотеке работает как по авторам, так и по названиям книг. Результаты отображаются мгновенно.

## Совместимость

Веб-интерфейс работает в любом современном браузере:
- Chrome / Chromium
- Firefox
- Safari
- Edge
- Мобильные браузеры на iOS и Android

Не требуется установка дополнительных плагинов или расширений - всё работает "из коробки".