const SUPABASE_KEY="sb_publishable_Ew2CHWmmJwaWXfz-8BS4Cg_ZPlpJqvb

<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<meta name="theme-color" content="#101510">
<title>GS Sensi FF</title>
<script src="https://cdn.jsdelivr.net/npm/@supabase/supabase-js@2"></script>
<style>
*{box-sizing:border-box}
body{margin:0;background:#101510;color:white;font-family:Arial,sans-serif}
header{padding:25px;text-align:center;border-bottom:1px solid #293629}
.logo{color:#9dff35;font-size:30px;font-weight:900}
main{max-width:480px;margin:auto;padding:22px}
h1{font-size:27px}
p{color:#b8c4b5;line-height:1.5}
.card{background:#1b241b;border:1px solid #344334;border-radius:15px;padding:18px;margin:15px 0}
input{width:100%;padding:14px;margin:7px 0;background:#101510;border:1px solid #465546;border-radius:9px;color:white;font-size:16px}
button{width:100%;padding:14px;margin:7px 0;border:0;border-radius:9px;background:#9dff35;color:#101510;font-weight:bold;font-size:16px}
.secondary{background:#293629;color:white}
#app{display:none}
</style>
</head>
<body>
<header>
<div class="logo">GS SENSI FF</div>
<small>SEU AUXILIAR DE TREINAMENTO</small>
</header>
<main>
<section id="login">
<h1>Bem-vindo ao GS!</h1>
<p>Entre na sua conta ou crie seu cadastro.</p>
<div class="card">
<input id="email" type="email" placeholder="Seu e-mail">
<input id="password" type="password" placeholder="Sua senha">
<button onclick="signup()">CRIAR CONTA</button>
<button class="secondary" onclick="login()">ENTRAR</button>
<p id="message"></p>
</div>
</section>
<section id="app">
<h1>Olá! 👋</h1>
<p>Bem-vindo à área do jogador.</p>
<div class="card">
<h2>Área gratuita</h2>
<p>Dicas de sensibilidade, HUD e treinamento de mira.</p>
</div>
<h2>Planos Premium</h2>
<div id="plans">Carregando planos...</div>
<button class="secondary" onclick="logout()">SAIR DA CONTA</button>
</section>
</main>
<script>
const SUPABASE_URL="https://dfyvmzfenyotepbzfhue.supabase.co";
const SUPABASE_KEY="sb_publishable_Ew2CHWmmJwaWXfz-8BS4Cg_ZPlpJqvb";
const db=window.supabase.createClient(SUPABASE_URL,SUPABASE_KEY);

async function signup(){
const email=document.getElementById("email").value.trim();
const password=document.getElementById("password").value;
const {error}=await db.auth.signUp({email,password});
document.getElementById("message").textContent=error?error.message:"Cadastro enviado! Confira seu e-mail.";
}
async function login(){
const email=document.getElementById("email").value.trim();
const password=document.getElementById("password").value;
const {error}=await db.auth.signInWithPassword({email,password});
if(error){document.getElementById("message").textContent=error.message;return;}
showApp();
}
async function logout(){await db.auth.signOut();location.reload();}
async function showApp(){
document.getElementById("login").style.display="none";
document.getElementById("app").style.display="block";
const {data,error}=await db.from("plans").select("name,duration_days,price_cents").eq("active",true).order("duration_days");
const area=document.getElementById("plans");
if(error){area.textContent="Erro ao carregar planos.";return;}
area.innerHTML="";
data.forEach(plan=>{
const card=document.createElement("div");
card.className="card";
const name=document.createElement("h3");
name.textContent=plan.name;
const price=document.createElement("p");
price.textContent=(plan.price_cents/100).toLocaleString("pt-BR",{style:"currency",currency:"BRL"});
const duration=document.createElement("p");
duration.textContent=plan.duration_days+" dia(s) de acesso";
card.append(name,price,duration);
area.appendChild(card);
});
}
db.auth.getSession().then(({data})=>{if(data.session)showApp();});
</script>
</body>
</html>
