<html>
    <head>
        <title> Welcome! </title>
        <link rel = "stylesheet" type="text/css" href="css/login.css">
    </head>
    <body>
        <div class = "container">
        <div class = "header">
        <h1>log in to google </h1>
        </div>
        <form name="login" onsubmit="return validateForm() ;" method = "post">
        <ul>
        <li> UserName:<input class = "username" type = "text" name= "Username">
        </li>
        <li>Password: <input class = "password" type = "password" name = "Password"> </li> </ul>
        <input type = "button" class="submit" value = "Log On" name="submit" onClick = "clicked()">
       </form>
    </div>
<script>

var count=2
function clicked() {
  
  var user = document.getElementById('username');
  var pass = documn et.getElementById('password');
  
  var coruser = "bhushan";
  var corpass = "12345";
  
  if(user.value == coruser) {
   
   if(pass.value == corpass) {
   
   window.alert("You are logged in as "+ user.value);
   window.open("http://wwww.google.com");
   } else {
       window.alert("Incorrect username or password");
    }
  } else {
       window.alert("Incorrect username or password");
    }
}
</script>
 </body>
</html>
