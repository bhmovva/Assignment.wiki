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
