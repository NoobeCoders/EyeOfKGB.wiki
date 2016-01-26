### 1.1 Личности

* Получить список всех личностей

**GET api-persons/v1/**

Ответ:

    [
        {
            "id": 1,
            "name": "Vova"
        }, 
        {
            "id": 2,
            "name": "Misha"
        }
    ]

* Получить личность

**GET api-persons/v1/{id}**

Ответ:

    [
        { 
            "id": 1,
            "name": "Vova"
        }
    ]

### 1.2 Сайты

* Получить список сайтов

**GET api-sites/v1/**

Ответ:

    [
        {
            "id": 1,
            "name": "site1"
        }, 
        {
            "id": 2,
            "name": "site2"
        }
    ]

* Получить сайт

**GET api-sites/v1/{id}**

Ответ:

    [
        {
            "id": 1,
            "name": "site1"
        }
    ]


### 1.3 Статистика

* Получить общую статистику с указанного сайта

**GET api-stats/v1/{siteId}**

Ответ:

    [
        {
            "name": "Vova",
            "rank": 40
        }, 
        {
            "name": "Misha",
            "rank": 20
        }
    ]
* Получить статистику за указанный период

GET api-sites/v1/{siteid}?start={date1}&end={date1}&personId={id}

    api-sites/v1/1?start=2016-01-21&end=2016-01-25&personId=1

Ответ:

    [
         {
            "lastscandate": "2016-01-22",
            "persons" :
             [
                {
                    "name": "Vova",
                    "rank": 20
                }
            ]
        }
    ]
### 1.4 Коды ответов

* 200 ОК
* 400 Bad Request (некорректный запрос)
* 500 Internal server error (внутренняя ошибка сервера)
* 404 Not Found (Данные не найдены)
