
1) In the controller :
  Change the implementation of the action of the controller in order to implements the decorator of the corresponding entity.

***

2) In the current version of the project there are 2 differents classes (ElGamaSignature.java , ElGamaSignEntite) with the same structure. We should create just one class to replace the both.      

3) After the search of the item and check there  signatures ,we have to notify the controller.
We have to process the case where the signature is wrong.

***

4) Create the annotation resilience.

5) Add the resilience annotation in the fields of the class that will be send on the network.  

6) Implements the action of resilience in the parser.

***

7) Writing Tests for actions check, encrypt, decrypt and resilience action.

