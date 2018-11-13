## List of methods:  
_NOTE_: This will throw an error if the user is not logged in.  

### User information  

`getUserInfo` - return user informations.  

`setUserInfo(params)` - this will update the user information.  The following information can be updated:  
1) Name
2) Email
3) Birthday
4) Anniversary,
5) Gender 

Required params:  
```
{
   name: <String>,
   email: <String>,
   birthday: <Time in milli sec>,
   anniversary: <Time in milli sec>,
   gender: <String>,
}
```