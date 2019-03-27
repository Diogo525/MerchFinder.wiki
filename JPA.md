The JPA interface allows for easy manipulation of relational databases or persistence data. 

JPQL is the query language used in JPA to interact with JPA entity objects. It doesn't interact directly with database tables.

## Entity class

Create an entity class for the database table that we wil be interacting with through Java code:

![jpa1_img]

[jpa1_img]: https://github.com/Diogo525/MerchFinder/blob/master/images/jpa_1.png

Select and add the desired table:

![jpa2_img]

[jpa2_img]: https://github.com/Diogo525/MerchFinder/blob/master/images/jpa_2.png

Specify or create a package for the entity class:

![jpa3_img]

[jpa3_img]: https://github.com/Diogo525/MerchFinder/blob/master/images/jpa_3.png

And finish. This will create the entity class Productssearches.java.

## Session bean

To interact with the database we need to create a session bean:

![session_bean1]

[session_bean1]: https://github.com/Diogo525/MerchFinder/blob/master/images/session_bean1.png

Select and add the target entity class:

![session_bean2]

[session_bean2]: https://github.com/Diogo525/MerchFinder/blob/master/images/session_bean2.png

And finish. Two classes will be created: AbstractFacade.java and ProductssearchesFacade.java.



