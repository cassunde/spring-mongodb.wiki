# Entity POST

This entity contains a attribute call `Author` of data type `User`, see the value save in mongodb

```
{
  "_id":"5b761f200cf98c246452ae5e",
  "date":"2018-01-01T03:00:00.000Z",
  "title":"Prmeiro post",
  "body":"Descrição do Prmeiro post",
  "author":{
    "_id":"5b761f200cf98c246452ae5b",
    "name":"Maria Brown",
    "email":"maria@gmail.com"
   },
   "_class":"br.com.cassunde.domain.Post"
}

the spring save all object `User` in document `Post`, this follow the principle of data aggregation, you no need join documents, all in one Document.
```