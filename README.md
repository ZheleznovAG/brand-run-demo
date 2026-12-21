# Brand Run · Зерно Ран

[![Alexander Zheleznov · Brand Run](project-cover.jpg)](https://zheleznovag.github.io/)

**[Играть в браузере](https://zheleznovag.github.io/brand-run-demo/)** · Unity WebGL · Telegram Mini App

Демонстрационный раннер для вымышленной кофейни. Перепрыгивайте ящики и собирайте зёрна. За 300 очков игра покажет пример промокода. Скидка вымышленная.

[![Прыжок в Зерно Ран](gameplay.jpg)](https://zheleznovag.github.io/brand-run-demo/)

## Управление

Нажмите «Играть». Для прыжка коснитесь экрана, щёлкните мышью или нажмите пробел либо ↑. Повторите в воздухе для двойного прыжка. После столкновения можно сразу попробовать ещё раз. Рекорд сохраняется в браузере, если доступно локальное хранилище.

## Как устроена интеграция

В [index.html](index.html) объект BRAND задаёт название, палитру, цель и награду. Дизайн акции можно менять без пересборки Unity.

- Оболочка ждёт готовности игры и экземпляра Unity. Эти события могут прийти в любом порядке. После этого она передаёт палитру через Configure.
- Команды StartGame и Jump идут из браузера в Unity. Через обратные вызовы BrandRun игра сообщает об изменении счёта, сборе предметов и конце забега.
- В Telegram доступны тактильный отклик и отправка результата. В браузере игра запускается по прямой ссылке.

Результат и промокод доступны на клиенте. Для реальной акции проверку результата и выдачу одноразовых кодов нужно перенести на сервер.

В репозитории опубликованы WebGL-сборка и веб-оболочка. Исходники Unity здесь отсутствуют. 

[Другие проекты Александра Железнова](https://zheleznovag.github.io/)

## English

[Play Brand Run](https://zheleznovag.github.io/brand-run-demo/) in a WebGL browser. Select **Играть** to start. Tap, click or press Space or ↑ to jump. Jump again in the air to double jump. Collect coffee beans and avoid crates. Reach 300 points for a fictional coupon. Select **Ещё раз** to retry.

The JavaScript shell sends input and palette settings to Unity and receives score and end-of-run events. It handles local records and optional Telegram Mini App integration. This repository includes the browser shell and compiled game. The sample reward has no cash value.

[Developer portfolio](https://zheleznovag.github.io/index-en.html)
