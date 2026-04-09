# triple-e-lodge
TRIPLE E LODGE in Kibaha, Tanzania
<!DOCTYPE html>
<html lang="sw">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>TRIPLE E LODGE</title>
<link rel="stylesheet" href="style.css">
</head>

<body>

<header>
<h1>TRIPLE E LODGE</h1>
<p>Kibaha, Dar es Salaam - Tanzania</p>
</header>

<nav>
<a href="#home">Home</a>
<a href="#about">About</a>
<a href="#rooms">Rooms</a>
<a href="#gallery">Gallery</a>
<a href="#booking">Booking</a>
<a href="#contact">Contact</a>
</nav>

<section id="home">
<h2>Karibu TRIPLE E LODGE</h2>
<p>Sehemu nzuri ya kupumzika yenye vyumba safi, huduma bora na mazingira mazuri.</p>
</section>

<section id="about">
<h2>About Us</h2>
<p>TRIPLE E LODGE ipo Kibaha na inatoa huduma bora za malazi kwa wageni wote wanaotembelea eneo la Dar es Salaam.</p>
</section>

<section id="rooms">
<h2>Rooms</h2>
<ul>
<li>Single Room</li>
<li>Double Room</li>
<li>VIP Room</li>
<li>Family Room</li>
</ul>
</section>

<section id="gallery">
<h2>Gallery</h2>

<img src="room1.jpg" width="300">
<img src="room2.jpg" width="300">
<img src="room3.jpg" width="300">

</section>

<section id="booking">
<h2>Book a Room</h2>

<form>
<input type="text" placeholder="Your Name" required><br><br>

<input type="email" placeholder="Email"><br><br>

<input type="date"><br><br>

<select>
<option>Single Room</option>
<option>Double Room</option>
<option>VIP Room</option>
<option>Family Room</option>
</select><br><br>

<button type="submit">Book Now</button>

</form>

</section>

<section id="contact">
<h2>Contact Us</h2>
<p>Location: Kibaha, Dar es Salaam</p>
<p>Phone: +255 XXX XXX XXX</p>
<p>Email: tripleelodge@gmail.com</p>
</section>

<footer>
<p>© 2026 TRIPLE E LODGE - All Rights Reserved</p>
</footer>

</body>
</html>body{
font-family: Arial;
margin:0;
background:#f4f4f4;
}

header{
background:#0f4c81;
color:white;
text-align:center;
padding:30px;
}

nav{
background:#333;
text-align:center;
padding:15px;
}

nav a{
color:white;
margin:15px;
text-decoration:none;
font-size:18px;
}

section{
padding:40px;
text-align:center;
}

img{
margin:10px;
border-radius:10px;
}

form input, form select{
padding:10px;
width:250px;
}

button{
padding:10px 20px;
background:#0f4c81;
color:white;
border:none;
cursor:pointer;
}

footer{
background:#111;
color:white;
text-align:center;
padding:20px;
}
