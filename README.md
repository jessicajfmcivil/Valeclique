
<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Vale O Click | Achadinhos</title>
<style>
*{box-sizing:border-box}
body{margin:0;background:#fff3f9;color:#30422d;font-family:Arial,sans-serif}
header{background:linear-gradient(120deg,#ff1493 35%,#405a36);color:white;text-align:center;padding:45px 16px}
h1{font-size:clamp(36px,8vw,60px);margin:15px 0}
header p{font-size:17px}
.click{color:#dcffac}
main{max-width:1050px;margin:auto;padding:20px}
#busca{width:100%;padding:16px;border:2px solid #ff1493;border-radius:14px;font-size:16px}
.categorias{display:flex;gap:8px;overflow-x:auto;padding:20px 0}
.categorias button{border:0;border-radius:24px;padding:12px 15px;white-space:nowrap;background:#e4efdd;color:#405a36;font-weight:bold}
.categorias .ativo{background:#405a36;color:white}
.produtos{display:grid;grid-template-columns:repeat(auto-fit,minmax(160px,1fr));gap:15px}
.produto{background:white;border-radius:18px;overflow:hidden;box-shadow:0 4px 15px #405a3620;display:flex;flex-direction:column}
.foto{height:170px;background:#ffe4f1;display:grid;place-items:center;text-align:center;color:#405a36}
.foto img{width:100%;height:100%;object-fit:contain}
.info{padding:15px;display:flex;flex-direction:column;gap:10px;flex:1}
.loja{color:#405a36;font-size:12px;font-weight:bold}
.preco{color:#e60083;font-size:22px;font-weight:bold}
.comprar{background:#ff1493;color:white;padding:13px;border-radius:10px;text-align:center;text-decoration:none;font-weight:bold;margin-top:auto}
footer{text-align:center;padding:25px;color:#405a36;font-size:12px}
</style>
</head>
<body>
<header>
<p>GARIMPOS • CUPONS • OFERTAS</p>
<h1>Vale O <span class="click">Click</span> 💗</h1>
<p>Achadinhos que valem cada click!</p>
</header>
<main>
<input id="busca" placeholder="🔎 Buscar achadinhos...">
<div id="categorias" class="categorias"></div>
<h2>Ofertas e achadinhos</h2>
<div id="produtos" class="produtos"></div>
</main>
<footer>
Links de afiliada: podemos receber comissões por compras.
Preços e disponibilidade podem mudar.
</footer>
<script>
const produtos=[
{nome:"Cadeira de escritório preta com encosto em tela",categoria:"Casa e Escritório",loja:"Shopee",preco:189.98,link:"https://s.shopee.com.br/9pgfHNf8qW",foto:""},
{nome:"Produto 2 — a confirmar",categoria:"Outros",loja:"Mercado Livre",preco:null,link:"https://meli.la/2Vu7HM9",foto:""},
{nome:"Produto 3 — a confirmar",categoria:"Outros",loja:"Shopee",preco:null,link:"https://s.shopee.com.br/AKcuGgHJJA",foto:""},
{nome:"Produto 4 — a confirmar",categoria:"Outros",loja:"Shopee",preco:null,link:"https://s.shopee.com.br/1ChxmNMHj",foto:""},
{nome:"Produto 5 — a confirmar",categoria:"Outros",loja:"Shopee",preco:null,link:"https://s.shopee.com.br/8KrptATGua",foto:""}
];

const categorias=["Todos","Casa e Escritório","Moda e Beleza","Fitness","Tecnologia","Infantil","Outros"];
let atual="Todos";
const lista=document.getElementById("produtos");

function mostrar(){
lista.replaceChildren();
const busca=document.getElementById("busca").value.toLowerCase();
const filtrados=produtos.filter(p=>
(atual==="Todos"||p.categoria===atual)&&
p.nome.toLowerCase().includes(busca));
if(!filtrados.length){
lista.textContent="Nenhum produto encontrado.";
return;
}
filtrados.forEach(p=>{
const card=document.createElement("article");
card.className="produto";
const foto=document.createElement("div");
foto.className="foto";
if(p.foto){
const img=document.createElement("img");
img.src=p.foto;
img.alt=p.nome;
foto.append(img);
}else{
foto.textContent="Foto em preparação";
}
const info=document.createElement("div");
info.className="info";
const loja=document.createElement("div");
loja.className="loja";
loja.textContent=p.loja;
const nome=document.createElement("strong");
nome.textContent=p.nome;
const preco=document.createElement("div");
preco.className="preco";
preco.textContent=p.preco===null?"Consultar preço":p.preco.toLocaleString("pt-BR",{style:"currency",currency:"BRL"});
const comprar=document.createElement("a");
comprar.className="comprar";
comprar.href=p.link;
comprar.target="_blank";
comprar.rel="noopener noreferrer sponsored";
comprar.textContent="Ver oferta";
info.append(loja,nome,preco,comprar);
card.append(foto,info);
lista.append(card);
});
}

const barra=document.getElementById("categorias");
categorias.forEach(c=>{
const botao=document.createElement("button");
botao.textContent=c;
if(c==="Todos")botao.className="ativo";
botao.onclick=()=>{
atual=c;
barra.querySelectorAll("button").forEach(b=>b.classList.remove("ativo"));
botao.className="ativo";
mostrar();
};
barra.append(botao);
});
document.getElementById("busca").oninput=mostrar;
mostrar();
</script>
</body>
</html>
