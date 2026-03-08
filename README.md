<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>FreeFlix - Free Movies</title>

<style>

*{
margin:0;
padding:0;
box-sizing:border-box;
font-family:Arial, Helvetica, sans-serif;
}

body{
background:#0f0f0f;
color:white;
}

/* Navbar */

nav{
display:flex;
justify-content:space-between;
align-items:center;
padding:20px 40px;
background:#141414;
position:sticky;
top:0;
}

.logo{
font-size:28px;
font-weight:bold;
color:#e50914;
}

.search{
padding:8px 15px;
border-radius:20px;
border:none;
outline:none;
}

/* Hero */

.hero{
height:60vh;
background:linear-gradient(rgba(0,0,0,0.6),rgba(0,0,0,0.9)),
url("https://images.unsplash.com/photo-1489599849927-2ee91cede3ba");
background-size:cover;
display:flex;
flex-direction:column;
justify-content:center;
padding-left:60px;
}

.hero h1{
font-size:50px;
margin-bottom:10px;
}

.hero p{
color:#ccc;
max-width:500px;
}

/* Movies */

.container{
padding:40px;
}

.movies{
display:grid;
grid-template-columns:repeat(auto-fit,minmax(200px,1fr));
gap:25px;
margin-top:20px;
}

.card{
background:#1a1a1a;
border-radius:10px;
overflow:hidden;
transition:0.3s;
cursor:pointer;
}

.card:hover{
transform:scale(1.05);
}

.card img{
width:100%;
height:300px;
object-fit:cover;
}

.card-content{
padding:15px;
}

.card-content h3{
margin-bottom:10px;
}

.watch{
background:#e50914;
border:none;
padding:8px 12px;
color:white;
border-radius:5px;
cursor:pointer;
}

/* Footer */

footer{
text-align:center;
padding:20px;
background:#141414;
margin-top:40px;
color:#aaa;
}

</style>
</head>

<body>

<nav>
<div class="logo">FreeFlix</div>
<input type="text" class="search" placeholder="Search movies..." onkeyup="searchMovies()">
</nav>

<section class="hero">
<h1>Watch Free Movies</h1>
<p>Discover classic and public domain movies you can watch for free online.</p>
</section>

<div class="container">

<h2>Popular Free Movies</h2>

<div class="movies" id="movieList">

<div class="card">
<img src="https://m.media-amazon.com/images/I/51oBxmV-dML._AC_.jpg">
<div class="card-content">
<h3>Night of the Living Dead</h3>
<a href="https://www.youtube.com/results?search_query=night+of+the+living+dead+full+movie" target="_blank">
<button class="watch">Watch Free</button>
</a>
</div>
</div>

<div class="card">
<img src="https://m.media-amazon.com/images/I/81o4Yx7+PQL._AC_SY679_.jpg">
<div class="card-content">
<h3>The Gold Rush</h3>
<a href="https://www.youtube.com/results?search_query=the+gold+rush+1925+full+movie" target="_blank">
<button class="watch">Watch Free</button>
</a>
</div>
</div>

<div class="card">
<img src="https://m.media-amazon.com/images/I/71E2+XhH3DL._AC_SY679_.jpg">
<div class="card-content">
<h3>Metropolis</h3>
<a href="https://www.youtube.com/results?search_query=metropolis+1927+full+movie" target="_blank">
<button class="watch">Watch Free</button>
</a>
</div>
</div>

<div class="card">
<img src="https://m.media-amazon.com/images/I/81Qv1O9G4-L._AC_SY679_.jpg">
<div class="card-content">
<h3>The General</h3>
<a href="https://www.youtube.com/results?search_query=the+general+1926+full+movie" target="_blank">
<button class="watch">Watch Free</button>
</a>
</div>
</div>

</div>
</div>

<footer>
<p>FreeFlix © 2026 | Free Public Domain Movies</p>
</footer>

<script>

function searchMovies(){

let input=document.querySelector(".search").value.toLowerCase()
let cards=document.querySelectorAll(".card")

cards.forEach(card=>{

let title=card.innerText.toLowerCase()

if(title.includes(input)){
card.style.display="block"
}
else{
card.style.display="none"
}

})

}

</script>

</body>
</html>
