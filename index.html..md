from pathlib import Path  
  
html = """  
<!DOCTYPE html>  
<html lang="pt-BR">  
<head>  
<meta charset="UTF-8">  
<meta name="viewport" content="width=device-width, initial-scale=1.0">  
<title>Conexão Jovem</title>  
  
<style>  
  
*{  
    margin:0;  
    padding:0;  
    box-sizing:border-box;  
}  
  
body{  
    font-family:Arial, sans-serif;  
    background:#f4f6f9;  
    color:#222;  
    transition:0.3s;  
}  
  
header{  
    background:#004aad;  
    color:white;  
    padding:20px;  
    position:relative;  
}  
  
.logo-area{  
    display:flex;  
    align-items:center;  
    gap:15px;  
}  
  
.logo{  
    width:70px;  
    height:70px;  
    border-radius:50%;  
    object-fit:cover;  
    border:3px solid white;  
}  
  
.logo-text h1{  
    font-size:28px;  
}  
  
.logo-text p{  
    opacity:0.8;  
}  
  
.top-buttons{  
    position:absolute;  
    top:20px;  
    right:20px;  
    display:flex;  
    gap:10px;  
}  
  
.icon-btn{  
    background:none;  
    border:none;  
    color:white;  
    font-size:24px;  
    cursor:pointer;  
}  
  
.container{  
    max-width:900px;  
    margin:20px auto;  
    padding:15px;  
}  
  
.card{  
    background:white;  
    border-radius:15px;  
    padding:20px;  
    margin-bottom:20px;  
    box-shadow:0 2px 10px rgba(0,0,0,0.08);  
}  
  
.card h2{  
    margin-bottom:15px;  
    color:#004aad;  
}  
  
.post{  
    background:#f9f9f9;  
    border-left:5px solid #004aad;  
    border-radius:12px;  
    padding:15px;  
    margin-top:15px;  
}  
  
.post img{  
    width:100%;  
    border-radius:12px;  
    margin-top:10px;  
}  
  
.post small{  
    color:#666;  
}  
  
button{  
    background:#004aad;  
    color:white;  
    border:none;  
    padding:10px 15px;  
    border-radius:10px;  
    cursor:pointer;  
}  
  
button:hover{  
    opacity:0.9;  
}  
  
.delete-btn{  
    background:#d60000;  
    margin-top:10px;  
}  
  
input, textarea{  
    width:100%;  
    padding:12px;  
    border-radius:10px;  
    border:1px solid #ccc;  
    margin-top:10px;  
    margin-bottom:15px;  
}  
  
.admin-panel{  
    display:none;  
}  
  
/* TEMA ESCURO */  
  
.dark{  
    background:#111;  
    color:white;  
}  
  
.dark .card{  
    background:#1e1e1e;  
}  
  
.dark .post{  
    background:#2a2a2a;  
    color:white;  
}  
  
.dark input,  
.dark textarea{  
    background:#333;  
    color:white;  
    border:1px solid #555;  
}  
  
.dark header{  
    background:#000;  
}  
  
.dark small{  
    color:#bbb;  
}  
  
</style>  
</head>  
  
<body>  
  
<header>  
  
<div class="logo-area">  
  
<img src="logo.jpeg" class="logo">  
  
<div class="logo-text">  
<h1>Conexão Jovem</h1>  
<p>Grêmio Estudantil</p>  
</div>  
  
</div>  
  
<div class="top-buttons">  
  
<button class="icon-btn" onclick="trocarTema()">  
🌙  
</button>  
  
<button class="icon-btn" onclick="abrirLogin()">  
⋮  
</button>  
  
</div>  
  
</header>  
  
<div class="container">  
  
<div class="card">  
  
<h2>Histórico</h2>  
  
<div id="historico"></div>  
  
</div>  
  
<div class="card">  
  
<h2>Mural do Grêmio</h2>  
  
<div id="mural"></div>  
  
</div>  
  
<div class="card admin-panel" id="painelAdmin">  
  
<h2>Painel do Presidente</h2>  
  
<input type="text" id="titulo" placeholder="Título do aviso">  
  
<textarea id="texto" placeholder="Escreva a publicação"></textarea>  
  
<input type="text" id="imagem" placeholder="Link da imagem (opcional)">  
  
<button onclick="publicarMural()">  
Publicar  
</button>  
  
</div>  
  
</div>  
  
<script>  
  
const LOGIN = "jovem124";  
const SENHA = "forca2027";  
  
let admin = false;  
let darkMode = false;  
  
let historico = JSON.parse(localStorage.getItem("historico")) || [  
{  
tipo:"Sugestão",  
mensagem:"Adicionar mais eventos escolares.",  
nome:"Aluno"  
}  
];  
  
let mural = JSON.parse(localStorage.getItem("mural")) || [];  
  
function salvarDados(){  
  
localStorage.setItem(  
"historico",  
JSON.stringify(historico)  
);  
  
localStorage.setItem(  
"mural",  
JSON.stringify(mural)  
);  
  
}  
  
function abrirLogin(){  
  
const login = prompt("Login:");  
  
if(login === null) return;  
  
const senha = prompt("Senha:");  
  
if(  
login === LOGIN &&  
senha === SENHA  
){  
  
admin = true;  
  
document.getElementById("painelAdmin")  
.style.display = "block";  
  
alert("Modo presidente ativado!");  
  
renderHistorico();  
renderMural();  
  
}else{  
  
alert("Login ou senha incorretos!");  
  
}  
  
}  
  
function trocarTema(){  
  
darkMode = !darkMode;  
  
document.body.classList.toggle("dark");  
  
}  
  
function renderHistorico(){  
  
const area =  
document.getElementById("historico");  
  
area.innerHTML = "";  
  
historico.forEach((item,index)=>{  
  
area.innerHTML += `  
  
<div class="post">  
  
<h3>${item.tipo}</h3>  
  
<p>${item.mensagem}</p>  
  
<small>${item.nome}</small>  
  
${admin ?  
  
`<br><button class="delete-btn"  
onclick="apagarHistorico(${index})">  
  
🗑️ Apagar  
  
</button>`  
  
: ""}  
  
</div>  
  
`;  
  
});  
  
}  
  
function apagarHistorico(index){  
  
historico.splice(index,1);  
  
salvarDados();  
  
renderHistorico();  
  
}  
  
function renderMural(){  
  
const area =  
document.getElementById("mural");  
  
area.innerHTML = "";  
  
mural.forEach((post,index)=>{  
  
area.innerHTML += `  
  
<div class="post">  
  
<h3>${post.titulo}</h3>  
  
<p>${post.texto}</p>  
  
${post.imagem ?  
  
`<img src="${post.imagem}">`  
  
: ""}  
  
${admin ?  
  
`<br><button class="delete-btn"  
onclick="apagarMural(${index})">  
  
🗑️ Apagar  
  
</button>`  
  
: ""}  
  
</div>  
  
`;  
  
});  
  
}  
  
function publicarMural(){  
  
if(!admin){  
  
alert("Somente o presidente!");  
  
return;  
  
}  
  
const titulo =  
document.getElementById("titulo").value;  
  
const texto =  
document.getElementById("texto").value;  
  
const imagem =  
document.getElementById("imagem").value;  
  
if(texto.trim() === ""){  
  
alert("Digite uma mensagem!");  
  
return;  
  
}  
  
mural.push({  
titulo,  
texto,  
imagem  
});  
  
salvarDados();  
  
renderMural();  
  
document.getElementById("titulo").value = "";  
document.getElementById("texto").value = "";  
document.getElementById("imagem").value = "";  
  
}  
  
renderHistorico();  
renderMural();  
  
</script>  
  
</body>  
</html>  
"""  
  
path = Path("/mnt/data/index_organizado.html")  
path.write_text(html, encoding="utf-8")  
  
print("Arquivo criado com sucesso!")  
print(path)  
