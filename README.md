# Bulle-
<!DOCTYPE html>
<html lang="fr">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="theme-color" content="#f9e8f1">
<title>Bubulle 🫧</title>
<style>
*{box-sizing:border-box}
body{margin:0;background:#fff9fc;color:#594b5b;font-family:Georgia,serif}
header{background:#f9e8f1;padding:25px 20px;text-align:center;border-radius:0 0 30px 30px}
header h1{font-size:38px;margin:0;color:#a66d91}
header p{margin:8px 0 0;color:#9b8296}
nav{display:flex;justify-content:center;gap:8px;flex-wrap:wrap;padding:16px 8px}
nav button{border:0;background:#f5eaf2;color:#8e6685;padding:11px 14px;border-radius:20px;font-size:14px}
nav button.active{background:#dcb9d1;color:white}
main{max-width:650px;margin:auto;padding:12px 18px 35px}
h2{color:#a66d91;font-size:25px}
.card{background:white;border:1px solid #f1e2ed;border-radius:22px;padding:18px;margin:13px 0;box-shadow:0 4px 15px #e8d8e333}
input,textarea{width:100%;padding:13px;border:1px solid #ead8e5;border-radius:13px;margin:7px 0;font:inherit;background:#fffafd}
textarea{min-height:90px;resize:vertical}
.action{background:#dcb9d1;color:white;border:0;border-radius:18px;padding:12px 18px;font:inherit;margin-top:8px}
.muted{color:#a995a7;font-size:14px}
.polaroid{background:#fff;padding:10px;border:1px solid #eee;margin:8px 0;border-radius:12px}
.polaroid img{width:100%;border-radius:8px;max-height:300px;object-fit:cover}
.bubble{font-size:30px}
footer{text-align:center;color:#b29bad;padding:25px}
</style>
</head>
<body>
<header>
<div class="bubble">🫧 ✨ 🫧</div>
<h1>Bubulle</h1>
<p>Notre petit monde à nous deux ♡</p>
</header>

<nav>
<button class="active" onclick="show('home',this)">🏠 Accueil</button>
<button onclick="show('messages',this)">💌 Messages</button>
<button onclick="show('album',this)">📸 Album</button>
<button onclick="show('recipes',this)">🍓 Recettes</button>
<button onclick="show('profile',this)">🎀 Profil</button>
</nav>

<main>
<section id="home">
<h2>Bienvenue dans Bubulle ♡</h2>
<div class="card">
<h3>🌷 Notre petit coin secret</h3>
<p>Un endroit pour partager nos photos, nos recettes, nos souvenirs et nos petits mots.</p>
</div>
<div class="card">
<h3>✨ Le défi du jour</h3>
<p id="challenge">Photographie quelque chose qui te fait sourire aujourd'hui !</p>
<textarea id="dailyNote" placeholder="Ajoute ton petit mot..."></textarea>
<button class="action" onclick="saveNote()">Enregistrer mon mot</button>
<p id="noteResult" class="muted"></p>
</div>
<div class="card">
<h3>💗 Notre phrase du jour</h3>
<p>Les petits souvenirs font les grandes amitiés.</p>
</div>
</section>

<section id="messages" hidden>
<h2>💌 Nos messages</h2>
<div class="card">
<p class="muted">Notre conversation</p>
<div id="messageList">Bienvenue dans notre petit espace ! ♡</div>
<textarea id="messageText" placeholder="Écris un petit message..."></textarea>
<button class="action" onclick="sendMessage()">Envoyer ♡</button>
<p class="muted">Cette première version garde les messages sur cet appareil uniquement. La synchronisation entre vos deux téléphones sera ajoutée avec le serveur.</p>
</div>
</section>

<section id="album" hidden>
<h2>📸 Notre album</h2>
<div class="card">
<p>Ajoute un souvenir à notre collection !</p>
<input id="photoFile" type="file" accept="image/*">
<input id="photoCaption" placeholder="Une petite légende...">
<button class="action" onclick="addPhoto()">Ajouter à l'album</button>
</div>
<div id="photoList"></div>
</section>

<section id="recipes" hidden>
<h2>🍓 Notre livre de recettes</h2>
<div class="card">
<input id="recipeName" placeholder="Nom de la recette">
<textarea id="recipeIngredients" placeholder="Ingrédients..."></textarea>
<textarea id="recipeSteps" placeholder="Préparation..."></textarea>
<button class="action" onclick="addRecipe()">Ajouter la recette ♡</button>
</div>
<div id="recipeList"></div>
</section>

<section id="profile" hidden>
<h2>🎀 Nos petits profils</h2>
<div class="card">
<h3>Mon profil</h3>
<input id="profileName" placeholder="Mon prénom ou surnom">
<textarea id="profileBio" placeholder="Quelques mots sur moi..."></textarea>
<input id="profileColor" type="color" value="#eac9df">
<button class="action" onclick="saveProfile()">Enregistrer mon profil</button>
<p id="profileResult"></p>
</div>
</section>
</main>
<footer>Fait avec ♡ pour notre petite bulle</footer>

<script>
function show(id,button){
document.querySelectorAll('main section').forEach(s=>s.hidden=true);
document.getElementById(id).hidden=false;
document.querySelectorAll('nav button').forEach(b=>b.classList.remove('active'));
button.classList.add('active');
}
function saveNote(){
localStorage.setItem('dailyNote',document.getElementById('dailyNote').value);
document.getElementById('noteResult').textContent='Ton petit mot est enregistré ♡';
}
document.getElementById('dailyNote').value=localStorage.getItem('dailyNote')||'';

function sendMessage(){
let input=document.getElementById('messageText');
if(!input.value.trim())return;
let messages=JSON.parse(localStorage.getItem('messages')||'[]');
messages.push(input.value);
localStorage.setItem('messages',JSON.stringify(messages));
input.value='';
renderMessages();
}
function renderMessages(){
let messages=JSON.parse(localStorage.getItem('messages')||'[]');
document.getElementById('messageList').innerHTML=messages.map(m=>'<div class="card">'+escapeHTML(m)+'</div>').join('');
}
function escapeHTML(s){
return s.replace(/[&<>"']/g,c=>({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;'}[c]));
}
renderMessages();

function addPhoto(){
let file=document.getElementById('photoFile').files[0];
if(!file)return alert('Choisis une photo !');
let reader=new FileReader();
reader.onload=()=>{
let photos=JSON.parse(localStorage.getItem('photos')||'[]');
photos.push({src:reader.result,caption:document.getElementById('photoCaption').value});
localStorage.setItem('photos',JSON.stringify(photos));
renderPhotos();
};
reader.readAsDataURL(file);
}
function renderPhotos(){
let photos=JSON.parse(localStorage.getItem('photos')||'[]');
document.getElementById('photoList').innerHTML=photos.map(p=>'<div class="polaroid"><img src="'+p.src+'"><p>'+escapeHTML(p.caption||'Un joli souvenir ♡')+'</p></div>').join('');
}
renderPhotos();

function addRecipe(){
let name=document.getElementById('recipeName').value.trim();
if(!name)return alert('Donne un nom à ta recette !');
let recipes=JSON.parse(localStorage.getItem('recipes')||'[]');
recipes.push({name,ingredients:document.getElementById('recipeIngredients').value,steps:document.getElementById('recipeSteps').value});
localStorage.setItem('recipes',JSON.stringify(recipes));
renderRecipes();
document.getElementById('recipeName').value='';
document.getElementById('recipeIngredients').value='';
document.getElementById('recipeSteps').value='';
}
function renderRecipes(){
let recipes=JSON.parse(localStorage.getItem('recipes')||'[]');
document.getElementById('recipeList').innerHTML=recipes.map(r=>'<div class="card"><h3>'+escapeHTML(r.name)+'</h3><b>Ingrédients</b><p>'+escapeHTML(r.ingredients).replace(/\n/g,'<br>')+'</p><b>Préparation</b><p>'+escapeHTML(r.steps).replace(/\n/g,'<br>')+'</p></div>').join('');
}
renderRecipes();

function saveProfile(){
localStorage.setItem('profileName',document.getElementById('profileName').value);
localStorage.setItem('profileBio',document.getElementById('profileBio').value);
localStorage.setItem('profileColor',document.getElementById('profileColor').value);
document.getElementById('profileResult').textContent='Profil enregistré ♡';
}
document.getElementById('profileName').value=localStorage.getItem('profileName')||'';
document.getElementById('profileBio').value=localStorage.getItem('profileBio')||'';
document.getElementById('profileColor').value=localStorage.getItem('profileColor')||'#eac9df';
</script>
</body>
</html>
