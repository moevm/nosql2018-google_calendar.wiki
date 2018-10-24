# Нереляционная модель данных (MongoDB)
## Графическое представление модели данных
![](https://github.com/moevm/nosql2018-google_calendar/blob/master/1Var.png)
## Описание назначений коллекций, типов данных и сущностей.
2 Коллекции. Первая коллекция хранит данные о всех пользователях, загруженных в базу. Вторая коллекция хранит данные о всех мероприятиях всех пользователей. Связь коллекций осуществляется ссылочно по _id пользователя.

1 Коллекция users  
* _id: "user_id" - идентификатор пользователя(автоматически) 
* email: "something@gmail.com" - email

2 Коллекция events
  * _id: "event_id" - идентификатор мероприятия(автоматически) 
  * user_id: "user_id" - идентификатор пользователя(владельца календаря) из коллекции 1
  * summary: "Event's name" - название мероприятия
  * dtstart: "DataFormat" - дата и время начала мероприятия
  * dtend: "DataFormat" - дата и время окончания мероприятия
  * location: "Location" - место проведения мероприятия
  * organizer: "something@gmail.com" - email организатора мероприятия
  * visitors:
    * email: "something@gmail.com" - email гостей мероприятия
## Оценка удельного объема информации, хранимой в модели
### Описание типов используемых данных и объем занимаемой памяти
1 Коллекция users  
* _id: (Object ID) - 12 байт
* email: (String) - 32 байта

2 Коллекция events
* _id: (Object ID) - 12 байт
* user_id: (String) - 32 байт 
* summary: (String) - 32 байт
* dtstart: (Date) - 8 байт
* dtend: (Date) - 8 байт 
* location: (String) - 32 байт
* organizer: (String) - 32 байт
* visitors: (Array of String) 
  * email: (String) - 32 байт
### Удельный объем используемых данных
 * Пусть совокупность полей ("_id","email") занимает n памяти, m - количество пользователей;
       совокупность полей ("_id","user_id","summary","dtstart","dtend","location","organizer","visitors") занимает k 
       памяти, p – количество мероприятий 
 * Тогда при условии того, что:
   *  n  = (32+12) байт
   *  среднее количество пользователей m = 10 
   *  k = (12+32+32+8+8+32+32+32*f)байт, где f = 5 – среднее количество visitor
   *  среднее количество мероприятий  p = 700  
 * Тогда хранение данных будет занимать
   * S=S1+S2=m×n+k×p=10×44+316×700=440+221200=221640 (байт)

## Запросы к модели, с помощью которых реализуются сценарии использования
### Гистограмма организованные мероприятия (экран 5)
* db.users.find({email:"myemail@gmail.com"}) - находим _id 
* db.events.find({user_id: "_id", organizer: "myemail@gmail.com"}).count() - подсчет организованных мероприятий
* db.events.find({user_id: "_id").count() - подсчет всего мероприятий
### Cвободное время (экран 6)
* db.users.find({email:"myemail@gmail.com"}) - находим _id 
* db.events.find({user_id: "_id", dtend:{"$gt" : ISODate("2015-06-17 10:03:46.000Z")}, dtstart:{"$lt" : ISODate("2015-06-17 10:03:46.000Z")}}).sort({"dtstart": 1}) - в ISODate подаем дату НАЧАЛА выбранную пользователем
* db.events.aggregate([ {$match:{ dtstart:{ $gte: ISODate("2015-06-17 10:03:46.000Z"), $lte: ISODate("2019-11-10 00:00:00.000Z") } } },{$sort:{dtstart:1}}])-в ISODate подаем дату НАЧАЛА и КОНЦА выбранную пользователем
# Реляционная модель данных
## Графическое представление модели данных
![](https://github.com/moevm/nosql2018-google_calendar/blob/master/rel.model.png)      
## Описание назначений коллекций, типов данных и сущностей
Реляционная модель бд состоить из следующих таблиц:
### User:
* _id_calendar - длинное целое (ключ)
* e-mail - varchar(25)
### User's_calendar (ключ)
* _id - длинное целое
* _id_summury - длинное целое
Ключом является данная пара значений
### Event
* _id_summury - длинное целое
* Place - varchar(100)
* Sdata - дата/время 
* Edata - дата/время
* Organiser - varchar(25)
### Visitors
* _id_summury - длинное цело  (ключ)
* visitors_e-mail - varchar(25)
## Оценка удельного объема информации, хранимой в модели
Пусть m = 10 - количество пользователей, p = 700 - количество мероприятий, f = 5 - количество посетителей.
* User
(25+4) * m = 290 байт
* User's_calendar 
(4+4) * m = 80 байт
* Event
(4+10+10+100+25)* m * p = 1 043 000 байт
* Visitors
(25+4) * m * p * f = 1 015 000 байт
S = 2 058 370 байт
## Запросы к модели, с помощью которых реализуются сценарии использования
* Подсчет того, сколько раз человек был приглашен на мероприятия   

`select top 3 count(visitors_e-mail ) as valueCount, visitors_e-mail from Visitors  `  

`group by visitors_e-mail    `  

`order by valueCount desc`
* Подсчет того, кто чаще всех организовывал мероприятия  

`select top 3 count(Organiser) as valueCount, Organiser from  `   

`(select user's_calendar.[_id_summury], Event.organiser from user's_calendar, Event`   

`where user's_calendar.[_id_summury]=Event.[_id_summury])`    

`group by Organiser    `  

`order by valueCount desc`
* Подсчет количества мероприятий, где пользователь был организатором  

`select count(table1.Organiser) from `

`(select user's_calendar.[_id_summury], Event.organiser as table1 from user's_calendar, Event`   

`where user's_calendar.[_id_summury]=Event.[_id_summury])`   

`where table1.Organiser = user.e-mail`

`group by table1.organiser`
* Подсчет количества приглашений на мероприятия

`select count(visitors.visitors_e-mail) from visitors `  

`where visitors.visitors_e-mail = user.e-mail`

`gro`up by  visitors.visitors_e-mail``
`* Синхронизация с другом`
Запросы на добавление календаря друга:
`insert id_calendar, email IN User`  

`insert ... IN User's_calendar`

`insert ... IN Event`  

`insert ... IN Visitors`
# Сравнение моделей
* Запросы на mongodb-языке являются более громоздкими, чем на языке SQL. 
* При равных параметрах удельный объем NoSQL - модели будет занимать много меньше места, благодаря отсутствию дублирования информации. 
* Количество запросов в mongodb требуется примерно столько же, сколько и у SQL, но в mongodb они еще и более сложные.
Так как наша программа требует хранения большого объема данных, то можно сделать вывод, что NoSQL - модель предпочтительнее SQL. 