# CryptoDecoratedSXP

There are three main java package in this project we working on.

* `controller.managers`
* `crypt`
* `model.entity`

***

#* `controller.managers`
Contains decorator class's for Entities like `User`, `Item` we have `CryptoUserManagerDecorator`, `CryptoItemManagerDecorator`

in these class we decorate our action like persist action ( `persist(Item entity)` ) to do additional work like hashing by parsing the entity before inserting it into database.

note : 
* were using a `ParserFactory` to create our parser (façade Design Pattern must be respected at all times).
* `CryptoUserManagerDecorator` and `CryptoItemManagerDecorator` will be used in controller.

***

#* `crypt`
* `crypt.annotations` : contains the interface class's for annotations
1. `CryptCryptAnnotation` 
2. `CryptHashAnnotation`
3. `CryptSigneAnnotation`
