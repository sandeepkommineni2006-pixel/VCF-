<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Virtual Career Fair & Networking Platform</title>

<style>
*{
    margin:0;
    padding:0;
    box-sizing:border-box;
    font-family: Arial, Helvetica, sans-serif;
}

body{
    background:#0f172a;
    color:white;
    scroll-behavior:smooth;
}

nav{
    background:#1e293b;
    padding:20px;
    display:flex;
    justify-content:space-between;
}

nav ul{
    list-style:none;
    display:flex;
}

nav ul li{
    margin-left:20px;
}

nav ul li a{
    text-decoration:none;
    color:white;
}

section{
    padding:60px 10%;
}

h1,h2{
    margin-bottom:20px;
}

.card{
    background:#1e293b;
    padding:25px;
    border-radius:10px;
    margin:20px 0;
}

button{
    padding:10px 20px;
    border:none;
    border-radius:6px;
    cursor:pointer;
    background:#2563eb;
    color:white;
}

button:hover{
    background:#1d4ed8;
}

input, select{
    width:100%;
    padding:10px;
    margin:10px 0;
    border-radius:6px;
    border:none;
}

table{
    width:100%;
    border-collapse:collapse;
}

th,td{
    border:1px solid #334155;
    padding:10px;
    text-align:center;
}

.hero{
    text-align:center;
    padding:100px 20px;
    background:linear-gradient(to right,#0f172a,#1e3a8a);
}

footer{
    background:#1e293b;
    text-align:center;
    padding:20px;
}
</style>
</head>

<body>

<nav>
<h2>🌐 VCF Platform</h2>
<ul>
<li><a href="#about">About</a></li>
<li><a href="#modules">Modules</a></li>
<li><a href="#booths">Booths</a></li>
<li><a href="#advantages">Advantages</a></li>
<li><a href="#future">Future</a></li>
<li><a href="#register">Register</a></li>
</ul>
</nav>

<div class="hero">
<h1>Virtual Career Fair & Networking Platform</h1>
<p>Modern Digital Solution for Recruitment & Networking</p>
<br>
<button onclick="welcome()">Explore Platform</button>
</div>

<!-- ABOUT -->
<section id="about">
<h2>Project Overview</h2>
<div class="card">
<p>
The project <b>“Virtual Career Fair & Networking Platform”</b> is an online system developed for academic purposes. 
It connects job seekers and recruiters in a virtual environment.
Users can register, explore company booths, attend scheduled events,
chat with recruiters, and submit resumes digitally.
</p>
<p>
The platform provides a modern and scalable recruitment solution accessible from anywhere in the world.
</p>
</div>
</section>

<!-- MODULES -->
<section id="modules">
<h2>System Modules</h2>
<div class="card">
<ul>
<li>✔ User Management Module</li>
<li>✔ Booth Management Module</li>
<li>✔ Chat & Networking Module</li>
<li>✔ Event Scheduling Module</li>
<li>✔ Dashboard Module</li>
</ul>
</div>
</section>

<!-- BOOTHS -->
<section id="booths">
<h2>Virtual Company Booths</h2>

<div class="card">
<h3>🚀 TechNova</h3>
<p>Hiring: Software Developers & AI Engineers</p>
<button onclick="visitBooth('TechNova')">Visit Booth</button>
</div>

<div class="card">
<h3>🏢 FinCorp</h3>
<p>Hiring: Data Analysts</p>
<button onclick="visitBooth('FinCorp')">Visit Booth</button>
</div>

</section>

<!-- SCHEDULE -->
<section>
<h2>Event Schedule</h2>
<table>
<tr>
<th>Time</th>
<th>Session</th>
</tr>
<tr>
<td>9:00 AM</td>
<td>Opening Ceremony</td>
</tr>
<tr>
<td>11:00 AM</td>
<td>Technical Interviews</td>
</tr>
<tr>
<td>2:00 PM</td>
<td>Networking Session</td>
</tr>
</table>
</section>

<!-- ADVANTAGES -->
<section id="advantages">
<h2>Advantages</h2>
<div class="card">
<ul>
<li>✔ Cost-effective recruitment</li>
<li>✔ Global accessibility</li>
<li>✔ Time efficiency</li>
<li>✔ Scalable system</li>
</ul>
</div>
</section>

<!-- FUTURE -->
<section id="future">
<h2>Future Enhancements</h2>
<div class="card">
<ul>
<li>🔹 Database Integration (MySQL)</li>
<li>🔹 Admin Panel</li>
<li>🔹 Video Interview Integration</li>
<li>🔹 AI Resume Screening</li>
<li>🔹 Cloud Deployment</li>
</ul>
</div>
</section>

<!-- REGISTER -->
<section id="register">
<h2>Candidate Registration</h2>
<div class="card">
<form onsubmit="return registerUser()">
<label>Full Name</label>
<input type="text" id="name" required>

<label>Email</label>
<input type="email" id="email" required>

<label>Role Interested</label>
<select>
<option>Software Developer</option>
<option>Data Analyst</option>
<option>AI Engineer</option>
</select>

<label>Upload Resume</label>
<input type="file" required>

<button type="submit">Register</button>
</form>
</div>
</section>

<footer>
<p>© 2026 Virtual Career Fair Platform | Academic Project</p>
</footer>

<script>

function welcome(){
alert("Welcome to the Virtual Career Fair Platform!");
}

function visitBooth(company){
alert("You are visiting " + company + " Booth.");
}

function registerUser(){

let name = document.getElementById("name").value;
let email = document.getElementById("email").value;

if(name.length < 3){
alert("Name must be at least 3 characters.");
return false;
}

if(!email.includes("@")){
alert("Enter valid email.");
return false;
}

alert("Registration Successful!");
return false;
}

</script>

</body>
</html>
