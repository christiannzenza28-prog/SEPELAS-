<!DOCTYPE html>
<html lang="fr">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<title>SEPELA - Jeu de Tirage</title>

<style>
*{
    margin:0;
    padding:0;
    box-sizing:border-box;
    font-family:Arial, sans-serif;
}

body{
    background:#f2f5f9;
    color:#333;
}

header{
    background:#0066cc;
    color:white;
    padding:20px;
    text-align:center;
}

header h1{
    font-size:40px;
}

nav{
    background:#004c99;
    padding:12px;
    text-align:center;
}

nav a{
    color:white;
    text-decoration:none;
    margin:15px;
    font-weight:bold;
}

.container{
    width:90%;
    max-width:1100px;
    margin:30px auto;
}

.card{
    background:white;
    padding:25px;
    border-radius:15px;
    box-shadow:0 5px 15px #ccc;
    margin-bottom:25px;
}

h2{
    color:#0066cc;
    margin-bottom:15px;
}

.countdown{
    font-size:35px;
    text-align:center;
    color:#e60000;
    font-weight:bold;
}

.numbers{
    display:flex;
    flex-wrap:wrap;
    justify-content:center;
    gap:10px;
}

.number{
    width:55px;
    height:55px;
    border-radius:50%;
    background:#eee;
    display:flex;
    justify-content:center;
    align-items:center;
    font-size:20px;
    cursor:pointer;
    transition:0.3s;
}

.number:hover,
.number.active{
    background:#0066cc;
    color:white;
}

button{
    background:#0066cc;
    color:white;
    border:none;
    padding:15px 30px;
    border-radius:10px;
    cursor:pointer;
    font-size:18px;
}

button:hover{
    background:#004c99;
}

.result{
    display:flex;
    justify-content:center;
    gap:15px;
}

footer{
    background:#222;
    color:white;
    text-align:center;
    padding:20px;
}
</style>

</head>

<body>

<header>
<h1>🎯 SEPELA</h1>
<p>Plateforme de tirage numérique</p>
</header>


<nav>
<a href="#">Accueil</a>
<a href="#">Jouer</a>
<a href="#">Résultats</a>
<a href="#">Contact</a>
</nav>


<div class="container">


<div class="card">
<h2>⏳ Prochain tirage</h2>

<div class="countdown" id="timer">
01:00:00
</div>

</div>



<div class="card">

<h2>Choisissez 4 numéros</h2>

<p>Sélectionnez vos numéros entre 1 et 50 :</p>

<br>

<div class="numbers" id="numbers"></div>

<br>

<center>
<button onclick="valider()">Valider ma sélection</button>
</center>

<p id="message"></p>

</div>




<div class="card">

<h2>Dernier résultat</h2>

<div class="result">

<div class="number">7</div>
<div class="number">18</div>
<div class="number">29</div>
<div class="number">44</div>

</div>

</div>



<div class="card">

<h2>Comment ça marche ?</h2>

<ul>
<li>Choisissez 4 numéros.</li>
<li>Attendez le prochain tirage.</li>
<li>Comparez avec le résultat publié.</li>
<li>Consultez votre résultat.</li>
</ul>

</div>


</div>



<footer>

© 2026 SEPELA - Tous droits réservés

</footer>



<script>

// création des numéros

let selected=[];

let zone=document.getElementById("numbers");

for(let i=1;i<=50;i++){

let div=document.createElement("div");

div.className="number";

div.innerHTML=i;


div.onclick=function(){

if(selected.includes(i)){

selected=selected.filter(n=>n!==i);
div.classList.remove("active");

}else{

if(selected.length<4){

selected.push(i);
div.classList.add("active");

}

}

}

zone.appendChild(div);

}



// validation

function valider(){

let msg=document.getElementById("message");

if(selected.length!==4){

msg.innerHTML="❌ Choisissez exactement 4 numéros.";

}else{

msg.innerHTML="✅ Votre sélection : "+selected.join(" - ");

}

}



// compteur 1 heure

let seconds=3600;

setInterval(()=>{

let h=Math.floor(seconds/3600);
let m=Math.floor((seconds%3600)/60);
let s=seconds%60;


document.getElementById("timer").innerHTML=

(h<10?"0":"")+h+":"+
(m<10?"0":"")+m+":"+
(s<10?"0":"")+s;


if(seconds>0) seconds--;


},1000);


</script>


</body>
</html>
