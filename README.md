# world-explorer.<!DOCTYPE html>

<html lang="en">

<head>

<meta charset="UTF-8">

<meta name="viewport" content="width=device-width, initial-scale=1.0">

<title>WORLD EXPLORER 🌍</title>

<style>

*{box-sizing:border-box}

body{

 margin:0;font-family:Arial,sans-serif;

 background:#080d19;color:white;

}

header{

 padding:25px 7%;background:#101a30;

 display:flex;justify-content:space-between;

 align-items:center;flex-wrap:wrap;gap:15px;

 border-bottom:1px solid #263858;

}

.logo{font-size:25px;font-weight:bold;color:#55c8ff}

.hero{text-align:center;padding:65px 20px 35px}

.hero h1{font-size:clamp(35px,7vw,60px);margin:10px}

.hero p{color:#aabbd5;font-size:17px}

button,select,input{

 padding:13px;border-radius:9px;border:1px solid #344969;

 background:#172641;color:white;font-size:15px;

}

button{cursor:pointer;background:#087fce;border:0}

button:hover{background:#159fe9}

.controls{

 display:flex;gap:10px;justify-content:center;

 flex-wrap:wrap;padding:20px;

}

.controls input{width:min(300px,90vw)}

#countries{

 display:grid;grid-template-columns:repeat(auto-fit,minmax(220px,1fr));

 gap:18px;padding:20px 7% 50px;

}

.card{

 background:#111d32;border:1px solid #263858;

 border-radius:15px;overflow:hidden;

 transition:.2s;

}

.card:hover{transform:translateY(-5px);border-color:#36bfff}

.card img{width:100%;height:145px;object-fit:cover}

.card-content{padding:17px}

.card h3{margin:5px 0 12px}

.card p{color:#aabbd5;font-size:14px}

.card button{width:100%;margin-top:8px}

.section{text-align:center;padding:35px 20px}

.section h2{color:#55c8ff}

.panel{

 max-width:650px;margin:15px auto;padding:25px;

 background:#111d32;border:1px solid #263858;

 border-radius:15px;

}

#fact{font-size:19px;line-height:1.5}

footer{text-align:center;padding:30px;color:#8192ad}

#details{

 display:none;position:fixed;inset:0;background:#000c;

 justify-content:center;align-items:center;padding:20px;

}

.modal{

 background:#14223b;padding:25px;border-radius:15px;

 max-width:450px;width:100%;max-height:85vh;overflow:auto;

}

.modal img{width:100%;border-radius:10px}

.close{float:right;background:#394b69}

</style>

</head>

<body>

<header>

 <div class="logo">🌍 WORLD EXPLORER</div>

 <div>DISCOVER • LEARN • EXPLORE</div>

</header>

<section class="hero">

 <h1>Explore Our World 🌎</h1>

 <p>Discover countries, learn amazing facts and test your knowledge.</p>

 <button onclick="showRandom()">🎲 Explore a Random Country</button>

</section>

<div class="controls">

 <input id="search" placeholder="Search for a country..." oninput="render()">

 <select id="region" onchange="render()">

  <option value="All">All regions</option>

  <option>Africa</option><option>Asia</option>

  <option>Europe</option><option>Americas</option>

  <option>Oceania</option>

 </select>

</div>

<div id="countries"></div>

<section class="section">

 <h2>💡 Amazing World Fact</h2>

 <div class="panel">

  <p id="fact">Did you know? There are 7 continents on Earth!</p>

  <button onclick="newFact()">Another fact</button>

 </div>

</section>

<section class="section">

 <h2>🧠 World Explorer Quiz</h2>

 <div class="panel">

  <h3 id="question">What is the capital of Japan?</h3>

  <div id="answers"></div>

  <p id="result"></p>

  <button onclick="nextQuestion()">Next question ➜</button>

 </div>

</section>

<div id="details" onclick="if(event.target.id==='details')closeDetails()">

 <div class="modal" id="modal"></div>

</div>

<footer>🌍 WORLD EXPLORER — Discover something new every day.</footer>

<script>

const countries=[

{name:"Qatar",capital:"Doha",region:"Asia",population:"3 million",flag:"🇶🇦",fact:"Qatar hosted the FIFA World Cup in 2022."},

{name:"Lebanon",capital:"Beirut",region:"Asia",population:"5.5 million",flag:"🇱🇧",fact:"Lebanon is famous for its cedar trees."},

{name:"Japan",capital:"Tokyo",region:"Asia",population:"124 million",flag:"🇯🇵",fact:"Japan has thousands of islands."},

{name:"France",capital:"Paris",region:"Europe",population:"68 million",flag:"🇫🇷",fact:"The Eiffel Tower is in Paris."},

{name:"United States",capital:"Washington, D.C.",region:"Americas",population:"340 million",flag:"🇺🇸",fact:"The United States has 50 states."},

{name:"Brazil",capital:"Brasília",region:"Americas",population:"212 million",flag:"🇧🇷",fact:"Brazil is home to much of the Amazon rainforest."},

{name:"Egypt",capital:"Cairo",region:"Africa",population:"114 million",flag:"🇪🇬",fact:"Ancient pyramids can be found in Egypt."},

{name:"Australia",capital:"Canberra",region:"Oceania",population:"27 million",flag:"🇦🇺",fact:"Australia is both a country and a continent."},

{name:"Italy",capital:"Rome",region:"Europe",population:"59 million",flag:"🇮🇹",fact:"Rome is home to the Colosseum."},

{name:"Canada",capital:"Ottawa",region:"Americas",population:"41 million",flag:"🇨🇦",fact:"Canada has many beautiful lakes."},

{name:"India",capital:"New Delhi",region:"Asia",population:"1.4 billion",flag:"🇮🇳",fact:"India is the world's most populous country."},

{name:"South Africa",capital:"Pretoria",region:"Africa",population:"63 million",flag:"🇿🇦",fact:"South Africa has three capital cities."}

];

function render(){

 const search=document.getElementById("search").value.toLowerCase();

 const region=document.getElementById("region").value;

 const list=countries.filter(c=>

  c.name.toLowerCase().includes(search)&&

  (region==="All"||c.region===region)

 );

 document.getElementById("countries").innerHTML=list.map(c=>`

  <div class="card">

   <div style="font-size:75px;text-align:center;padding:20px">${c.flag}</div>

   <div class="card-content">

    <h3>${c.name}</h3>

    <p>📍 ${c.capital}</p>

    <p>🌎 ${c.region}</p>

    <button onclick="showDetails('${c.name}')">Explore country</button>

   </div>

  </div>

 `).join("")||"<p>No countries found. Try another search!</p>";

}

function showDetails(name){

 const c=countries.find(x=>x.name===name);

 document.getElementById("modal").innerHTML=`

  <button class="close" onclick="closeDetails()">✕</button>

  <div style="font-size:65px">${c.flag}</div>

  <h2>${c.name}</h2>

  <p>Capital: ${c.capital}</p>

  <p>Region: ${c.region}</p>

  <p>Population: ${c.population}</p>

  <h3>Did you know?</h3><p>${c.fact}</p>

 `;

 document.getElementById("details").style.display="flex";

}

function closeDetails(){

 document.getElementById("details").style.display="none";

}

function showRandom(){

 const c=countries[Math.floor(Math.random()*countries.length)];

 showDetails(c.name);

}

const facts=[

 "Earth has seven continents.",

 "The Pacific Ocean is the largest ocean.",

 "The Sahara is the largest hot desert.",

 "Mount Everest is the highest mountain above sea level.",

 "Russia is the largest country by area.",

 "The Nile is one of the world's longest rivers."

];

function newFact(){

 document.getElementById("fact").textContent=

 facts[Math.floor(Math.random()*facts.length)];

}

const quiz=[

 {q:"What is the capital of Japan?",a:["Tokyo","Paris","Rome"],correct:"Tokyo"},

 {q:"Which country has the Eiffel Tower?",a:["Brazil","France","Egypt"],correct:"France"},

 {q:"How many continents are there?",a:["5","7","9"],correct:"7"},

 {q:"What is the capital of Qatar?",a:["Doha","Dubai","Beirut"],correct:"Doha"},

 {q:"Which is the largest ocean?",a:["Atlantic","Indian","Pacific"],correct:"Pacific"}

];

let current=0;

function loadQuestion(){

 const q=quiz[current];

 document.getElementById("question").textContent=q.q;

 document.getElementById("result").textContent="";

 document.getElementById("answers").innerHTML=q.a.map(a=>

 `<button style="margin:5px" onclick="checkAnswer('${a}')">${a}</button>`

 ).join("");

}

function checkAnswer(answer){

 document.getElementById("result").textContent=

 answer===quiz[current].correct?"✅ Correct! Great job!":"❌ Not quite. Try the next question!";
}

function nextQuestion(){

 current=(current+1)%quiz.length;

 loadQuestion();

}

render();

loadQuestion();

</script>

</body>

</html>