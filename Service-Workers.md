# Service workers и где они могут пригодиться. Пример использования в Золушке (call-center).

**Service Worker** (далее SW) - это JS-скрипт, который выполняется браузером в фоновом режиме отдельно от основной страницы. Он запускается в, так называемом, worker контексте, поэтому у него нет доступа к DOM и он работает в потоке, отдельном от основного потока, т.е. его работа не блокирует наш основной поток. У SW нет доступа к Local и Session Storage, но есть доступ к IndexedDB.

## Как установить SW

### Область видимости

SW имеет определенную область видимости, которая зависит от пути, в котором он лежит. Например, если sw.js лежит в коренной папке нашего проекта ( / ), то его областью видимости будут все JS-файлы проекта. Если же он лежит в /src/scenes/, то его область видимости ограничивается данной папкой. 

### Установка SW
Для того, чтобы SW заработал, он должен пройти обряд посвящения:
1. Регистрация
2. Установка
3. Активация

Ниже приведен пример установки SW (sw.js)


```javascript
//Проверяем поддержку SW браузером
if ('serviceWorker' in navigator) {
    // Весь код регистрации у нас асинхронный. 
    navigator.serviceWorker.register('./sw.js')
      .then(() => navigator.serviceWorker.ready.then((worker) => {
        worker.sync.register('syncdata');
      }))
      .catch((err) => console.log(err));
}
```
_index.js_

```javascript
//Базовые события SW
self.addEventListener('install', (event) => {
    console.log('Установлен');
});

self.addEventListener('activate', (event) => {
    console.log('Активирован');
});

self.addEventListener('fetch', (event) => {
    console.log('Происходит запрос на сервер');
});

self.addEventListener('push', (event) => {
    console.log('Я поймал web-push!');
});
```
_sw.js_

Посмотреть статус подключения, а также список ВСЕХ подключенных SW с разных ресурсов можно с помощью Chrome DevTools:
Application -> Service Workers

![](https://zolushka.unitbean.ru/pics/5c5eabf8d87ae703e9341fd6)

## Где может понадобиться SW?

Для ответ на этот вопрос необходимо посмотреть, какие вообще события можно обрабатывать в SW.
* Fetch - обработка запросов
* Push - обработка WebPush notification
* Sync - синхронизация версий SW
* Message - единственный канал связи между SW и основным кодом приложения

### Возможные сценарии использования
При обработке http запросов в событии Fetch мы можем кешировать данные. Это значит, что при отсутствии доступа к интернету или же ошибки сервера, мы можем отдавать пользователю ранее закешированную информацию. Так же в кеше можно хранить статичные файлы, тем самым создавая offline версию своего сайта, которая будет отрабатывать во время недоступности сервера. 
Я вижу это полезным в следующем случае:
* Клиент оформляет заказ
* Пытается отправить заказ на сервер
* Получает ошибку
* Нервно тыкает по кнопке "Оформить заказ" несколько десятков раз
* Обижается
* Покидает страницу
* Пишет гневный отзыв о том, какие все плохие

В таком кейсе можно настроить работу SW следующим образом:
* Клиент оформляет заказ
* Пытается отправить заказ на сервер
* В SW мы понимает, что нет доступа к серверу
* Кешируем данные об оформленом заказе
* Благодарим клиента за заказ и сообщаем, что заказ будет отправлен на сервер сразу после того, как доступ к нему будет восстановлен ( не забываем, что SW работает ВНЕ основного потока, поэтому пользователь может идти дальше по своим делам)
* Как только соединение восстановлено, завершаем заказ и отображаем web-push для клиента "Заказ успешно отправлен на сервер"

Следующий кейс это web пуши. 
Можно настроить работу с Firebase (либо генерировать пуши в SW ) и обрабатывать пуши в браузере. Также можно обрабатывать клики по пушам и делать кастомную логику. Про пуши лучше рассказать на примере Золушки, что я и сделаю ниже.

## Работа с SW в Золушке
При разработке call-центра для Золушки необходимо было организовать отображение пушей для операторов, а также обработать клики по пушу для перехода к конкретному диалогу. В Firebase уже были зарегистрированы IOS и Android приложения, поэтому создавать мне ничего не пришлось. На момент работы с web push в Firebase не нужно было отдельно регистрировать web приложение(как сейчас - не знаю). Необходимо было только интегрировать небольшой скрипт в html код. Тк я работал с react, мне было удобнее работать с npm модулем. К счастью, такой имеется.

```javascript
import * as firebase from "firebase";

//Конфигурация для подключения к Firebase
const config = {
    apiKey: "apiKey",
    authDomain: "zolushka.firebaseapp.com",
    databaseURL: "https://zolushka.firebaseio.com",
    projectId: "zolushka",
    storageBucket: "zolushka.appspot.com",
    messagingSenderId: "senderId"
};

...

componentWillMount() {
    ...
    this.registerServiceWorker();
    ...
}

...

async registerServiceWorker(){
    let app = firebase.initializeApp(config);
    let messaging = firebase.messaging()
    //Вызывает алерт для получения разрешения отображения пушей
    messaging.requestPermission()
        .then(() => {
            //Запрос токена в Firebase
            messaging.getToken()
                .then((currentToken) => {
                    if (currentToken) {
                        //Сохраняем токен для оператора
                        CallCanterOperatorAPI.firebaseToken({token: currentToken})
                    }
                })
                .catch((err) => {
                    console.warn('При получении токена произошла ошибка.', err);
                });
    })
    .catch((err) => {
        console.warn('Не удалось получить разрешение на показ уведомлений.', err);
    });
    //Регистрируем SW
    navigator.serviceWorker.register('service-worker.js').then((registration) => {
        messaging.useServiceWorker(registration);
    });
}

...
```
_App.jsx_

Сам файл service-worker.js распологаем в папке /public. При сборке webpack-ом он скопируется в /build и тем самым будет иметь область видимости над всем нашим проектом.

```javascript
self.addEventListener('install', function(event) {
  //Активирует текущую версию SW для всеx вкладок, даже не обновленных
  event.waitUntil(self.skipWaiting());
});
self.addEventListener('activate', function(event) {
  //Позволяет активному SW устанавливать себя в качестве контроллера для всех клиентов в своей области
  event.waitUntil(self.clients.claim());
});

//Слушатель для пушей
self.addEventListener('push', function(event) {
  try {
    //Парсим событие от Firebase
    let push = JSON.parse(event.data.text()).notification
    //Генерируем browser push и отображаем его
    self.registration.showNotification(push.title, {
        body: push.body,
        icon: push.icon,
        data: {
          url: push.click_action
        }
      })
  } catch (e){
    console.error(e)
  }
});
//Обработка клика на push
self.addEventListener('notificationclick', (event)=>{
  const target = event.notification.data.url || '/';
    event.notification.close();

    // этот код должен проверять список открытых вкладок и переключатся на открытую
    // вкладку с ссылкой если такая есть, иначе открывает новую вкладку
    event.waitUntil(clients.matchAll({
        type: 'window',
        includeUncontrolled: true
    }).then(function(clientList) {
        for (var i = 0; i < clientList.length; i++) {
            var client = clientList[i];
            if (client.url == target && 'focus' in client) {
                return client.focus();
            }
        }

        // Открываем новое окно
        return clients.openWindow(target);
    }));
})

```
service-worker.js

В итоге мы получили отображение пушей при новых сообщениях, а также обработали клики по ним для переходя к нужному диалогу.

### Источники
1. https://habr.com/ru/company/2gis/blog/345552/
2. https://habr.com/ru/company/oleg-bunin/blog/348150/
3. https://habr.com/ru/post/351194/ - Подводные камни Service Workers
4. https://developer.mozilla.org/ru/docs/Web/API/Service_Worker_API
5. https://caniuse.com/#feat=serviceworkers - Таблица совместимости