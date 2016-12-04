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

The main classes in this package are located in the two sub-packages `crypt.annotations` and `crypt.utils`

`crypt.annotations` : this package contains three annotation interface, each interface represents one or two action that will be executed on field.  

*  1- `CryptCryptAnnotation` :
 
mark field to be encrypted and decrypted by using attribute annotation `cryptByKey` and `decryptByKey` 

*  2- `CryptHashAnnotation` : 

mark field to be hashed by using `@CryptHashAnnotation` above the field

*  3- `CryptSigneAnnotation`

using `@CryptSigneAnnotation` on field to generate a signature for that entity by concatenate data from other fields. 
the fields list described by the attribute `signeWithFields`, and can be checked using key stored in field described by the attribute `checkByKey`. 
Example :

    @CryptSigneAnnotation(signeWithFields={"title","description","username","pbkey"},checkByKey="pbkey")
    private ElGamalSignEntity signature;



