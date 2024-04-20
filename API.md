# Создание выражения
```
curl -i -X POST http://localhost:8080/expressions?expression=<выражение>
```
![1](https://github.com/DoUrA2Sp5Am4P/test-repository/assets/113227954/91dbaf76-bedf-4e3b-88ea-7d70de29aae4)
# Просмотр статусов всех выражений
```
curl -i -X GET http://localhost:8080/expressions
```
Поля  возвращаемого JSON
## id
## expression
## status
Возможные статусы: "Createad","Processing","Compleated"
## created_at
Время в формате RFC3339
## completed_at
Время в формате RFC3339
![2](https://github.com/DoUrA2Sp5Am4P/test-repository/assets/113227954/38b6e274-65fc-4d78-9ca1-2f31bbde0437)
# Просмотр статуса выражения по id
```
curl -i -X GET http://localhost:8080/expressions/<id выражения>
```
Если выражение не найдено возвращает 404
Поля  возвращаемого JSON
## id
## expression
## status
Возможные статусы: "Createad","Processing","Compleated"
## created_at
Время в формате RFC3339
## completed_at
Время в формате RFC3339
![3](https://github.com/DoUrA2Sp5Am4P/test-repository/assets/113227954/991c98e4-90d7-4b6c-9521-de04e2ba8ee9)
# Информация о времени выполнения операций
```
curl -i -X GET http://localhost:8080/operations
```
Поля  возвращаемого JSON
## name
("Сложение", "Вычитание", "Умножение", "Деление")
## execution_time
Время выполнения в секундах (по умолчанию для сложения - 1, для вычитания -2, для умножения - 3, для деления - 4)
![4](https://github.com/DoUrA2Sp5Am4P/test-repository/assets/113227954/c99815a3-fafb-4ead-8cd0-43e188321c06)
# Изменение времени выполнения для операций
```
curl -i -X POST http://localhost:8080/operations/addition?time=<время в секундах>
curl -i -X POST http://localhost:8080/operations/subtraction?time=<время в секундах>
curl -i -X POST http://localhost:8080/operations/multiplication?time=<время в секундах>
curl -i -X POST http://localhost:8080/operations/division?time=<время выполнения в секундах>
```
При успешном изменении возвращает "Changed OK"
При ошибке "Invalid operations"
![5](https://github.com/DoUrA2Sp5Am4P/test-repository/assets/113227954/620b4a51-4034-4e55-99f3-9ae539032755)
# Получение задачи для вычисления
```
curl -i -X GET http://localhost:8080/tasks
```
Данную операцию совершает worker, для получения новой задачи.
**Внимание: полученная задача удаляется из списка задач.**
_Не рекомендую выполнять данную операцию, так как какое-нибудь выражение может навсегда остаться в статусе Processing._
# Получение результатов вычислений
```
curl -i -X GET http://localhost:8080/results
```
## id
## value
По умолчанию, если выражение не посчитано, у него value "Не посчитано".
Если произошла ошибка при вычислении, то value "Error, when calculating".
![6](https://github.com/DoUrA2Sp5Am4P/test-repository/assets/113227954/249c71b5-bc27-4b9c-886a-6ec9eaaa77b6)
# Отправка задачи для вычисления
```
curl -i -X POST http://localhost:8080/results
```
Отправка результата производится воркером, посчитавшим выражение.
## id
## value
По умолчанию, если выражение не посчитано, у него value "Не посчитано".
Если произошла ошибка при вычислении, то value "Error, when calculating".
# Получение результата выражения по id
```
curl -i -X GET http://localhost:8080/results/<id of expression>
```
## id
## value
По умолчанию, если выражение не посчитано, у него value "Не посчитано".
Если произошла ошибка при вычислении, то value "Error, when calculating".
# Получение результата выражения по id
![7](https://github.com/DoUrA2Sp5Am4P/test-repository/assets/113227954/f522898a-24e3-49b9-9c4c-6eee5b42eeb7)
# Получение времени в секундах, через которое будет сохраняться состояние в БД
```
curl -i -X GET http://localhost:8080/database
```
![8](https://github.com/DoUrA2Sp5Am4P/test-repository/assets/113227954/99847684-3491-452c-ae71-0429a50e9d74)
# Установка времени в секундах, через которое будет сохраняться состояние в БД
```
curl -i -X POST http://localhost:8080/database?time=<time in second>
```
![9](https://github.com/DoUrA2Sp5Am4P/test-repository/assets/113227954/f5a64b4a-45ee-482b-95d6-d3ddbe9e8c04)
# Получение информации о статусе воркеров
```
curl -i -X GET http://localhost:8080/workers
```
## worker_number
## status
Статусы: "Free", "Busy".
![10](https://github.com/DoUrA2Sp5Am4P/test-repository/assets/113227954/f5326bde-fe1b-4d10-907c-210aea2c3c6c)
# Регистрация нового пользователя
```
curl -v -X POST -H "Content-type:application/json" -d "{\"username\":\"andrey2\",\"password\":\"pass\"}" localhost:8080/signin
```
При успешном выполнение запроса возвращаются cookie **token** и **303 See Other** на **index.html**.
![signin](https://github.com/DoUrA2Sp5Am4P/test-repository-2/assets/113227954/391c5c65-08d1-4f47-a2c8-2905af02e326)
# Вход уже зарегистрированного пользователя
```
curl -v -X POST -H "Content-type:application/json" -d "{\"username\":\"andrey2\",\"password\":\"pass\"}" localhost:8080/login
```
При успешном выполнение запроса возвращаются cookie **token** и **303 See Other** на **index.html**.
![login](https://github.com/DoUrA2Sp5Am4P/test-repository-2/assets/113227954/9d37c2f2-b26d-423a-b7f5-869cdc1f5118)
# Выход из системы
```
curl -v --cookie "token=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VybmFtZSI6IiIsImV4cCI6MTcxMzY4MTgxMH0.wwj3sX31mO7_qThYVKkWBjowDpbMwYlJcvlVjof74eo; Expires=Sun, 21 Apr 2024 06:43:30 GMT" -X POST -H "Content-type:application/json" localhost:8080/logout
```
При успешном выполнение запроса возвращаются cookie **token** с невалидными (пустыми) значениями и **303 See Other** на **login.html**.
![logout](https://github.com/DoUrA2Sp5Am4P/test-repository-2/assets/113227954/87012463-ad2f-4442-80a9-85d22e80ba04)
# Завершение работы программы
```
curl -v -X GET  localhost:8080/exit
```
При успешном выполнение запроса программа автоматически завершится через 10 секунд. Данный запрос очень важен, так если в базу данных ещё не сохранились данные (а они сохраняются через промежутки времени **localhost:8080/page7.html**), то после перезагрузки они не восстановятся.
![exit](https://github.com/DoUrA2Sp5Am4P/test-repository-2/assets/113227954/766fa1c6-07d3-4b75-9440-1c9a21aa4bda)