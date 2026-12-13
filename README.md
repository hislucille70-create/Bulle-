
<!DOCTYPE html>
<html lang="fr">
<head>
<link rel="manifest" href="./bubullemanifest.json">
<meta name="theme-color" content="#f8d9eb">
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Bubulle 🫧</title>
<script src="https://cdn.jsdelivr.net/npm/@supabase/supabase-js@2"></script>
<style>
*{box-sizing:border-box}
body{margin:0;background:#fff8fc;color:#594d65;font-family:Georgia,serif}
header{text-align:center;padding:25px 12px;background:#f4e7f7}
h1{margin:0;color:#a77bb7;font-size:34px}
header p{margin:7px 0 0}
main{max-width:650px;margin:auto;padding:16px}
.card{background:white;border:1px solid #f0e2f2;border-radius:20px;padding:17px;margin:14px 0;box-shadow:0 3px 12px #eaddec55}
button{border:0;border-radius:14px;background:#cdaed9;color:white;padding:11px 15px;font-size:15px;cursor:pointer;margin:4px}
button.secondary{background:#eee3f1;color:#755e7c}
input,textarea{width:100%;padding:12px;border:1px solid #e6d6e9;border-radius:12px;margin:7px 0;font:inherit;background:#fffaff;color:#594d65}
textarea{min-height:75px}
nav{display:flex;flex-wrap:wrap;justify-content:center;gap:5px;margin:15px 0}
nav button{background:#eadcf0;color:#70587a}
nav button.active{background:#ad87bc;color:white}
.panel{display:none}
.panel.active{display:block}
.item{background:#fff8fc;padding:12px;border-radius:13px;margin:9px 0;overflow-wrap:anywhere}
small{color:#987fa1}
img.photo{width:100%;border-radius:13px;margin-top:8px}
.hidden{display:none!important}
#status{padding:10px;text-align:center;color:#8b6a95}
</style>
</head>
<body>
<header>
<h1>🫧 Bubulle 🫧</h1>
<p>Notre petit monde à nous deux ♡</p>
</header>

<main>
<div id="login" class="card">
<h2>Bienvenue dans Bubulle !</h2>
<p>Connecte-toi avec ton compte.</p>
<input id="email" type="email" placeholder="Adresse e-mail">
<input id="password" type="password" placeholder="Mot de passe">
<button onclick="signIn()">Se connecter</button>
<p id="loginError"></p>
</div>

<div id="app" class="hidden">
<p id="welcome" style="text-align:center"></p>
<nav>
<button class="active" onclick="showTab('home',this)">Accueil</button>
<button onclick="showTab('messages',this)">Messages</button>
<button onclick="showTab('album',this)">Album</button>
<button onclick="showTab('recipes',this)">Recettes</button>
<button onclick="showTab('profile',this)">Profil</button>
</nav>

<section id="home" class="panel active">
<div class="card">
<h2>Bienvenue chez nous ✨</h2>
<p>Un petit espace pour partager nos souvenirs, nos recettes et nos journées.</p>
</div>
<div class="card">
<h2>Le défi du jour 🌷</h2>
<p id="challenge"></p>
<p>Envoyez une photo dans l'album avec un petit mot !</p>
</div>
</section>

<section id="messages" class="panel">
<div class="card">
<h2>Notre messagerie 💌</h2>
<div id="messageList"></div>
<textarea id="messageText" placeholder="Écris ton message..."></textarea>
<button onclick="sendMessage()">Envoyer ♡</button>
<button class="secondary" onclick="loadMessages()">Actualiser</button>
</div>
</section>

<section id="album" class="panel">
<div class="card">
<h2>Notre album photo 📸</h2>
<input id="photoFile" type="file" accept="image/*">
<textarea id="photoCaption" placeholder="Un petit mot pour accompagner la photo..."></textarea>
<button onclick="uploadPhoto()">Ajouter à l'album</button>
<div id="photoList"></div>
</div>
</section>

<section id="recipes" class="panel">
<div class="card">
<h2>Notre carnet de recettes 🍪</h2>
<input id="recipeTitle" placeholder="Nom de la recette">
<textarea id="recipeIngredients" placeholder="Ingrédients"></textarea>
<textarea id="recipeInstructions" placeholder="Préparation"></textarea>
<button onclick="addRecipe()">Enregistrer la recette</button>
<div id="recipeList"></div>
</div>
</section>

<section id="profile" class="panel">
<div class="card">
<h2>Notre petit profil 🌙</h2>
<p id="profileName"></p>
<p>Un compte réservé aux membres de Bubulle.</p>
<button class="secondary" onclick="signOut()">Se déconnecter</button>
</div>
</section>
</div>
<p id="status">Bubulle se prépare... 🫧</p>
</main>

<script 
src="https://cdn.jsdelivr.net/npm/@supabase/supabase-js@2"></script>

<script>
const SUPABASE_URL = "https://zyijxxmeztccgncywlls.supabase.co";
const SUPABASE_KEY = "sb_publishable_QKe-EIj_TTQAq8t7atqnQQ_-D3LdKFB";

const db = window.supabase.createClient(SUPABASE_URL, SUPABASE_KEY);
let currentUser = null;
let displayName = "Membre";

function status(message){
 document.getElementById("status").textContent=message;
}

async function signIn(){
 const email=document.getElementById("email").value.trim();
 const password=document.getElementById("password").value;
 const result=await db.auth.signInWithPassword({email,password});
 if(result.error){
  document.getElementById("loginError").textContent=result.error.message;
  return;
 }
 await startApp();
}

async function startApp(){
 const {data}=await db.auth.getUser();
 currentUser=data.user;
 if(!currentUser)return;

 const member=await db.from("bubulle_members")
  .select("display_name")
  .eq("user_id",currentUser.id)
  .single();

 if(member.error){
  status("Ce compte n'est pas autorisé dans Bubulle.");
  await db.auth.signOut();
  return;
 }

 displayName=member.data.display_name;
 document.getElementById("login").classList.add("hidden");
 document.getElementById("app").classList.remove("hidden");
 document.getElementById("welcome").textContent="Coucou "+displayName+" ♡";
 document.getElementById("profileName").textContent="Connectée en tant que "+displayName;
 setChallenge();
 await loadMessages();
 await loadRecipes();
 await loadPhotos();

 db.channel("bubulle-messages")
  .on("postgres_changes",{event:"*",schema:"public",table:"messages"},loadMessages)
  .subscribe();

 status("Bubulle est prête ! 🫧");
}

function showTab(id,button){
 document.querySelectorAll(".panel").forEach(p=>p.classList.remove("active"));
 document.getElementById(id).classList.add("active");
 document.querySelectorAll("nav button").forEach(b=>b.classList.remove("active"));
 button.classList.add("active");
 if(id==="messages")loadMessages();
 if(id==="album")loadPhotos();
 if(id==="recipes")loadRecipes();
}

async function sendMessage(){
 const field=document.getElementById("messageText");
 const content=field.value.trim();
 if(!content)return;
 const {error}=await db.from("messages").insert({
  content,
  sender:displayName,
  user_id:currentUser.id
 });
 if(error){status("Impossible d'envoyer le message.");return;}
 field.value="";
 await loadMessages();
}

async function loadMessages(){
 if(!currentUser)return;
 const {data,error}=await db.from("messages")
  .select("content,sender,created_at")
  .order("created_at",{ascending:true});
 const list=document.getElementById("messageList");
 if(error){list.textContent="Impossible de charger les messages.";return;}
 list.innerHTML="";
 (data||[]).forEach(m=>{
  const div=document.createElement("div");
  div.className="item";
  const name=document.createElement("strong");
  name.textContent=m.sender+" : ";
  const content=document.createElement("span");
  content.textContent=m.content;
  const date=document.createElement("small");
  date.textContent=" · "+new Date(m.created_at).toLocaleString("fr-FR");
  div.append(name,content,date);
  list.appendChild(div);
 });
}

async function addRecipe(){
 const title=document.getElementById("recipeTitle").value.trim();
 const ingredients=document.getElementById("recipeIngredients").value.trim();
 const instructions=document.getElementById("recipeInstructions").value.trim();
 if(!title)return;
 const {error}=await db.from("recipes").insert({title,ingredients,instructions});
 if(error){status("Impossible d'enregistrer la recette.");return;}
 document.getElementById("recipeTitle").value="";
 document.getElementById("recipeIngredients").value="";
 document.getElementById("recipeInstructions").value="";
 await loadRecipes();
}

async function loadRecipes(){
 if(!currentUser)return;
 const {data,error}=await db.from("recipes").select("*").order("created_at",{ascending:false});
 const list=document.getElementById("recipeList");
 if(error){list.textContent="Impossible de charger les recettes.";return;}
 list.innerHTML="";
 (data||[]).forEach(r=>{
  const div=document.createElement("div");
  div.className="item";
  const title=document.createElement("h3");
  title.textContent="🍰 "+r.title;
  const ingredients=document.createElement("p");
  ingredients.textContent="Ingrédients : "+(r.ingredients||"");
  const instructions=document.createElement("p");
  instructions.textContent="Préparation : "+(r.instructions||"");
  div.append(title,ingredients,instructions);
  list.appendChild(div);
 });
}

async function uploadPhoto(){
 const file=document.getElementById("photoFile").files[0];
 const caption=document.getElementById("photoCaption").value.trim();
 if(!file){status("Choisis d'abord une photo.");return;}
 if(file.size>8*1024*1024){status("La photo doit faire moins de 8 Mo.");return;}
 const path=currentUser.id+"/"+Date.now()+"-"+file.name.replace(/[^a-zA-Z0-9._-]/g,"_");
 const upload=await db.storage.from("bubulle-photos").upload(path,file);
 if(upload.error){status("Envoi de la photo impossible.");return;}
 const saved=await db.from("photos").insert({image_url:path,caption});
 if(saved.error){status("Photo envoyée, mais enregistrement impossible.");return;}
 document.getElementById("photoFile").value="";
 document.getElementById("photoCaption").value="";
 await loadPhotos();
 status("Photo ajoutée à l'album ♡");
}

async function loadPhotos(){
 if(!currentUser)return;
 const {data,error}=await db.from("photos").select("*").order("created_at",{ascending:false});
 const list=document.getElementById("photoList");
 if(error){list.textContent="Impossible de charger les photos.";return;}
 list.innerHTML="";
 for(const p of (data||[])){
  const signed=await db.storage.from("bubulle-photos").createSignedUrl(p.image_url,3600);
  const div=document.createElement("div");
  div.className="item";
  if(!signed.error){
   const img=document.createElement("img");
   img.className="photo";
   img.src=signed.data.signedUrl;
   img.alt="Photo partagée";
   div.appendChild(img);
  }
  const caption=document.createElement("p");
  caption.textContent=p.caption||"Un souvenir de nous ♡";
  div.appendChild(caption);
  list.appendChild(div);
 }
}

function setChallenge(){
 const challenges=[
  "Photographiez quelque chose qui vous fait penser à l'autre.",
  "Partagez un petit détail joli de votre journée.",
  "Envoyez une photo de quelque chose qui vous fait rire.",
  "Photographiez votre endroit préféré du moment.",
  "Montrez quelque chose qui vous rappelle un souvenir ensemble.",
  "Partagez une petite gourmandise d'aujourd'hui.",
  "Prenez en photo une couleur qui représente votre humeur."
 ];
 const day=Math.floor(Date.now()/86400000);
 document.getElementById("challenge").textContent=challenges[day%challenges.length];
}

async function signOut(){
 await db.auth.signOut();
 location.reload();
}

db.auth.getSession().then(({data})=>{
 if(data.session)startApp();
 else status("Connecte-toi pour entrer dans Bubulle ♡");
});
</script>

<script>
if ("serviceWorker" in navigator) {
  window.addEventListener("load", () => {
    navigator.serviceWorker.register("./sw.js").catch(console.error);
  });
}
</script>
</body>
</html>

