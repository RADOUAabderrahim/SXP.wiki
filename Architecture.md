# CryptoDecoratedSXP

There are three main java package in this project we working on.

* `controller.managers`
* `crypt`
* `model.entity`

***

#* `controller.managers`
Contains decorator class's for Entities like `User`, `Item` we have `CryptoUserManagerDecorator`, `CryptoItemManagerDecorator`

in these class we decorate our action like persist action ( `persist(Item entity)` ) to do additional work like hashing by parsing the entity before inserting it into database.


    public void persist(User entity) {
       ParserAnnotation parser = ParserFactory.createDefaultParser(entity, user);

       entity = (User) parser.parseAnnotation(ParserAction.HasherAction,ParserAction.SigneAction);

       super.persist(entity);
    }


note : 
* were using a `ParserFactory` to create our parser (façade Design Pattern must be respected at all times).
* `CryptoUserManagerDecorator` and `CryptoItemManagerDecorator` will be used in controller.

example : 

    User u = new User();
    ManagerAdapter<User> adapter = new ManagerAdapter<User>(new UserSyncManagerImpl());
    CryptoUserManagerDecorator hasherDecoratorUser = new CryptoUserManagerDecorator(adapter,u);
    hasherDecoratorUser.persist(u);
    

***

#* `crypt`
* `crypt.annotations` : contains the interface class's for annotations
*  1- `CryptCryptAnnotation` 
*  2- `CryptHashAnnotation`
*  3- `CryptSigneAnnotation`

