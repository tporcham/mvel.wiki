The block with operator is a powerful construct for acting on an object instance.
Example:  
```java
with (user = new User()) {  
        name = "John Doe", 
        age = 28,  
        sex = Sex.MALE,  
        admin = true  
    }    
```
The code above is functionally equivalent to:  
```java
user = new User();
    name.setName("John Doe");
    name.setAge(28);
    name.setSex(Sex.MALE);
    name.setAdmin(true);
```
## Nesting `with`
MVEL has support for deep graph hierarchies using 'with' and inline arrays, lists and maps:  
```java
(with ( new EmailMessage() ) { recipients = (with (new Recipients()) { recipients = [(with ( new Recipient() ) {name = user1', email = 'user1@domain.com'}),
                                                                                     (with ( new Recipient() ) {name = user2', email = 'user2@domain.com'}) ] }),
                               `from = 'from@domain.com' } )  
```

To be able to use the 'with' keyword in nested structures and in such a way that it returns a value you must encase the keyword and it's following curly braces in parenthesis, i.e. ( with(...) {...} ).

The above deep graph assignment is the equivalent of:  
```java
Recipient recipient1 = new Recipient();
recipient1.setName( "user1" );
recipient1.setEmail( "user1@domain.com" );

Recipient recipient2 = new Recipient();
recipient2.setName( "user2" );
recipient2.setEmail( "user2@domain.com" );

List list = new ArrayList();
list.add( recipient1 );
list.add( recipient2 );

Recipients  recipients = new Recipients();
recipients.setRecipients( list );

EmailMessage msg = new EmailMessage();
msg.setRecipients( recipients );
msg.setFrom( "from@domain.com" );
```