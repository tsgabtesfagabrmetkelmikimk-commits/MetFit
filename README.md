# MetFit 
<!DOCTYPE html>
<html lang="de">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>MetFit</title>

<style>

body{
margin:0;
font-family:Arial;
background:#0f0f0f;
color:white;
}

nav{
display:flex;
justify-content:space-between;
padding:20px 40px;
background:black;
}

.logo{
color:red;
font-size:28px;
font-weight:bold;
}

.hero{
height:90vh;
display:flex;
flex-direction:column;
justify-content:center;
align-items:center;
text-align:center;
padding:20px;
}

.hero h1{
font-size:55px;
}

.btn{
background:red;
padding:15px 30px;
border:none;
color:white;
font-size:18px;
margin-top:20px;
}

.section{
padding:80px 20px;
text-align:center;
}

.cards{
display:flex;
flex-wrap:wrap;
justify-content:center;
gap:30px;
}

.card{
background:#1c1c1c;
padding:30px;
width:250px;
border-radius:10px;
}

.price{
color:red;
font-size:26px;
margin:15px 0;
}

footer{
background:black;
padding:30px;
text-align:center;
}

</style>

</head>

<body>

<nav>
<div class="logo">METFIT</div>
</nav>

<section class="hero">
<h1>Transformiere deinen Körper</h1>
<p>Trainingspläne für Muskelaufbau und Fettverbrennung</p>
<button class="btn">Jetzt starten</button>
</section>

<section class="section">
<h2>Unsere Trainingspläne</h2>

<div class="cards">

<div class="card">
<h3>Muskelaufbau Plan</h3>
<p>12 Wochen Trainingsprogramm</p>
<div class="price">29€</div>
<button class="btn">Kaufen</button>
</div>

<div class="card">
<h3>Fettverbrennung</h3>
<p>Cardio + Krafttraining</p>
<div class="price">25€</div>
<button class="btn">Kaufen</button>
</div>

<div class="card">
<h3>Home Workout</h3>
<p>Training ohne Gym</p>
<div class="price">19€</div>
<button class="btn">Kaufen</button>
</div>

</div>

</section>

<section class="section">
<h2>Über MetFit</h2>
<p>
MetFit hilft dir stärker, fitter und gesünder zu werden.
Unsere Trainingsprogramme sind effektiv und einfach zu folgen.
</p>
</section>

<footer>
<p>© 2026 MetFit</p>
</footer>

</body>
</html>
