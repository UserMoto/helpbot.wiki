# ЛЕГКАЯ ОБУЧАЛКА КАК НАПИСАТЬ ЧАТ-БОТА

***
*  ## Импортируем пакеты

- `import requests`
- `import vk_api`
- `import from vk_api.longpoll import VkLongPoll, VkEventType`

*  ## Подключаем токен

- `vk_session = vk_api.VkApi(token='токен с доступом к сообщениям и фото')`

* ## Вызываем longpoll

- `longpoll = VkLongPoll(vk_session)`
- `vk = vk_session.get_api()`
- `for event in longpoll.listen():`
-    `    if event.type == VkEventType.MESSAGE_NEW and event.to_me and event.text:`

* ## Создаем команду и ответ на неё

* ### Если написали в ЛС боту

- `        if event.text == 'Первый вариант фразы' or event.text == 'Второй вариант фразы':`
- `                if event.from_user:`
- `                    vk.messages.send(user_id=event.user_id,message='Ваш текст')`

* ### Если написали в Беседе

- `        elif event.from_chat:`
- `                vk.messages.send(chat_id=event.chat_id,message='Ваш текст')`