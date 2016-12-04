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
 
mark field to be encrypted or decrypted by using attribute annotation `cryptByKey` and `decryptByKey`.

*  2- `CryptHashAnnotation` : 

mark field to be hashed by using `@CryptHashAnnotation` above the field.

*  3- `CryptSigneAnnotation`

using `@CryptSigneAnnotation` on field to generate a signature for that entity by concatenate data from other fields, the fields list described by the attribute `signeWithFields`, and can be checked using the key stored in field described by the attribute `checkByKey`. 
Example :

    @CryptSigneAnnotation(signeWithFields={"title","description","username","pbkey"},checkByKey="pbkey")
    private ElGamalSignEntity signature;



`crypt.utils` : contains `CryptoParser` and `AbstractParser`. 

in AbstractParser we store the fields of each categories in a HashTable and in `CryptoParser` we execute action on that table categories according to parameter ParserAction.

for each action in `CryptoParser` we have a function that well be executed.

    for (ParserAction action : actions) {
			switch (action) {
			case HasherAction:
				hasherFields();
				break;
			case CryptAction:
				cryptFields();
				break;
			case DecryptAction:
				decryptFields();
				break;
			case SigneAction:
				signeFields();
				break;
			case CheckAction:
				checkSignature();
				break;
			case Resilience:
				resilienceFields();
				break;
			}
		}
  
#* `model.entity`

using annotation on entities to hash action :

        @CryptHashAnnotation
        @XmlElement(name="passwordHash")
        @NotNull
        private byte[] passwordHash;

using annotation on entities to sign :

        @CryptSigneAnnotation(signeWithFields={"id","nick","createdAt","passwordHash","salt"},checkByKey="keys")
        @XmlElement(name="signature")
        @NotNull
        private ElGamalSignEntity signature;

