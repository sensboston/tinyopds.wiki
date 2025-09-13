# Веб-інтерфейс TinyOPDS

## Технологія

Веб-інтерфейс TinyOPDS реалізований через автоматичну конвертацію стандартного OPDS XML виводу в HTML код за допомогою XSL-трансформації (xml2html.xsl). Це дозволяє використовувати той самий каталог як через OPDS-клієнти, так і через звичайний браузер.

## Головна сторінка

![](https://github.com/sensboston/tinyopds/blob/master/wiki/webui_home.png?raw=true)

Веб-інтерфейс працює на будь-якому пристрої - від десктопа до смартфона. Адаптивний дизайн автоматично підлаштовується під розмір екрана.

## Сторінка книги

![](https://github.com/sensboston/tinyopds/blob/master/wiki/webui_author.png?raw=true)

Кожну книгу можна відкрити для читання прямо в браузері або завантажити в оригінальному форматі.

## Вбудована читалка - Universal Reader

### Читання FB2

![](https://github.com/sensboston/tinyopds/blob/master/wiki/webui_reader_fb2_1.png?raw=true)

![](https://github.com/sensboston/tinyopds/blob/master/wiki/webui_reader_fb2_2.png?raw=true)

Вбудована читалка Universal Reader повністю підтримує формат FB2:
- Всі стилі та форматування тексту
- Вбудовані зображення
- Зміст з навігацією по розділах
- Налаштування шрифту та розміру тексту

### Читання ePub

![](https://github.com/sensboston/tinyopds/blob/master/wiki/webui_reader_epub.png?raw=true)

Аналогічна підтримка для формату ePub зі збереженням усього оформлення книги.

### Навігація

![](https://github.com/sensboston/tinyopds/blob/master/wiki/webui_reader_toc.png?raw=true)

Зручна навігація по змісту - всі розділи доступні в один клік.

## Унікальна функція - автоматичний переклад

![](https://github.com/sensboston/tinyopds/blob/master/wiki/webui_translate.png?raw=true)

![](https://github.com/sensboston/tinyopds/blob/master/wiki/webui_translated.png?raw=true)

**Важлива перевага:** Оскільки читання відбувається у звичайному браузері, доступна вбудована функція автоматичного перекладу тексту! Це особливо корисно для читання книг іноземними мовами - функція, якої не мають спеціалізовані читалки на мобільних пристроях.

Chrome, Edge, Firefox та інші сучасні браузери можуть перекладати текст книги "на льоту", зберігаючи при цьому форматування та структуру.

## Мобільна версія

![](https://github.com/sensboston/tinyopds/blob/master/wiki/webui_mobile_home.png?raw=true)

![](https://github.com/sensboston/tinyopds/blob/master/wiki/webui_mobile_book.png?raw=true)

Веб-інтерфейс чудово працює на мобільних пристроях. Інтерфейс автоматично адаптується під розмір екрана, забезпечуючи комфортне читання на смартфонах і планшетах.

## Пошук

![](https://github.com/sensboston/tinyopds/blob/master/wiki/webui_search.png?raw=true)

Швидкий пошук по бібліотеці працює як за авторами, так і за назвами книг. Результати відображаються миттєво.

## Сумісність

Веб-інтерфейс працює в будь-якому сучасному браузері:
- Chrome / Chromium
- Firefox
- Safari
- Edge
- Мобільні браузери на iOS та Android

Не потрібна установка додаткових плагінів або розширень - все працює "з коробки".