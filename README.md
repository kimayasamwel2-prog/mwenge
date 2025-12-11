<Doctype html>
<html>
<head>
<title>Home page</title>
<body>
<div class="nav">

<title>Home page</title>
<link rel="stylesheet" type="text/css" href="style.css">
</head>
<body>
<div class="nav">

<ul class="top-left-nav" >
<li><a href="home.html" id="active" style="border-radius: 10px;">Home</a></li>
<li><a href="post.html" style="border-radius: 10px;">Post</a></li>
<li><a href="About us.html" style="border-radius: 10px;">About Us</a></li>
</ul>
<label id="logo"> 
<div class="picha"><img src="AI.png" width="200PX" height="150PX" style="border-radius: 10px;"></div>
</label>
<ul class="top-right-nav">
<li><a href="login.html" style="border-radius: 10px;">Login</a></li>
<li><a href="Signup.html" style="border-radius: 10px;">Signup</a></li>
</ul>
</div><BR><br><br><br><br><br><br><br>
<div class="main content" style="min-height: 700px; background-color:
rgb(15, 189, 171); opacity: 0.7; border-radius: 20px;" ><br><br><br>
    <div class="container">
        <b><h1 align="center" style="font-style: italic;">Welcome To Official Website
             you can get different skills which you are have`nt got before .There is different lesson you can get in my
            Official Website .Example you can get different materials which you can study for your level.
            This is the Website that are specialised for Learning only.


            

  <br><br>
</h1></b>
</div >
    </div>
    

<div class="footer" >
    <div class="footer1">
    <h3>ABOUT US 🎖️🎖️🎖️</h3>
    <ul>
         <li>We are available near the bus terminal of Misuna.</li>
         <li>We are found in Singida region in Mwenge High School.</li>
         <li>Contact us for more Explanation.</li>
    </ul>
</div>
<div class="footer2" >
    <h3>CONTACT US ☎️☎️☎️</h3>
     <ul>
       <li><font color="lawn green">📞📞📞  +255 628 102 162</font></li>
         
    </ul>
</div>
<div class="footer3" >
    <h3>FEEDBACK 📳📳📳</h3>
   <form id="putin form">
       <label for="email"><input type="email" id="email1" name="Email" placeholder="Email Address" style="border-radius: 20px;"><br><br></label> 
       <label for="Content"><textarea name="body" id="content" placeholder="Content" style="border-radius: 20px;"></textarea><br></label>
        <button name="submit" type="button" onclick="validateForm()">submit</button>
    </form>
    
</div>
</div>
<marquee><font color="maroon"><h3> &copy You Are Welcome Again To Visit Our Web Site<h3></font></marquee>
<script>
        function validateForm()
         {
        let content= document.getElementById('content').value;
        let email1= document.getElementById('email1').value;
        if(email1===""||content===null){
        alert("❌Fill all details");
        return false;
        } 
        
        if(content==="") {
            alert("Fill the content📩");
            return true;
        }
        alert("✅Registration Successful");
        return true;
         }
    </script>
</body>
</html>
