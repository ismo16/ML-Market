<!DOCTYPE html>
<html lang="fr">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>MARKET STOCK</title>
<meta name="claude:search" content="MARKET STOCK est une application de gestion de boutique en français avec trois espaces séparés : Stock (produits, photos, prix unitaires, entrées), Ventes (panier, nom du client, avance versée, reste à payer, monnaie à rendre) et Historique (ventes, dettes à encaisser et entrées). Connexion par numéro et code PIN. Style bleu et orange.">
<style>
:root{--b:#0066df;--bd:#003b91;--o:#ff9d00;--bg:#eef3fb;--card:#fff;--tx:#222;--mut:#666;--line:#d5dbe6;box-sizing:border-box;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px)}
@media (prefers-color-scheme:dark){:root:not([data-theme="light"]){--bg:#0d1526;--card:#16213a;--tx:#eef2fa;--mut:#9fb0cc;--line:#2c3a58;--bd:#7fb2ff}}
:root[data-theme="dark"]{--bg:#0d1526;--card:#16213a;--tx:#eef2fa;--mut:#9fb0cc;--line:#2c3a58;--bd:#7fb2ff}
html{scroll-padding-top:env(safe-area-inset-top,0px);height:100%}
*{margin:0;padding:0;box-sizing:border-box}
body{font-family:Arial,Helvetica,sans-serif;background:var(--bg);color:var(--tx);min-height:100%}
.hide{display:none!important}
#loginView{min-height:100vh;display:flex;justify-content:center;align-items:center;background:linear-gradient(135deg,#001c54,#087cff);padding:16px}
.login{background:var(--card);width:100%;max-width:380px;padding:30px 25px;border-radius:20px;text-align:center;box-shadow:0 10px 30px #00123d55}
.logo{font-size:30px;font-weight:bold;color:var(--bd);margin-bottom:10px}
.logo span{color:var(--o)}
.login p{color:var(--mut);margin-bottom:22px}
input,select{width:100%;padding:14px;margin-bottom:12px;border:1px solid var(--line);border-radius:10px;font-size:16px;background:var(--card);color:var(--tx)}
button{width:100%;padding:14px;border:none;border-radius:10px;background:var(--b);color:#fff;font-size:16px;font-weight:bold;cursor:pointer}
button:active{opacity:.85}
button:disabled{opacity:.35}
#message{margin-top:14px;font-size:14px;font-weight:bold;min-height:18px}
.footer{margin-top:20px;font-size:12px;color:var(--mut)}
header{background:var(--b);color:#fff;padding:14px;text-align:center;position:relative}
header h1{font-size:22px}header h1 span{color:var(--o)}
#out{position:absolute;right:10px;top:10px;width:auto;padding:6px 10px;font-size:13px;background:rgba(255,255,255,.2)}
nav{display:flex;background:var(--card);border-bottom:1px solid var(--line);position:sticky;top:env(safe-area-inset-top,0px);z-index:5}
nav button{border-radius:0;background:transparent;color:var(--mut);padding:13px 4px;font-size:14px;border-bottom:3px solid transparent;font-weight:normal}
nav button.on{color:var(--b);border-bottom-color:var(--b);font-weight:bold}
.box{background:var(--card);border-radius:12px;padding:15px;margin:12px;box-shadow:0 1px 5px rgba(0,0,0,.12)}
.box h2{font-size:17px;margin-bottom:10px;color:var(--bd)}
.two{display:grid;grid-template-columns:1fr 1fr;gap:8px}
.stats{display:grid;grid-template-columns:1fr 1fr 1fr;gap:8px;margin:12px}
.stat{background:var(--card);border-radius:12px;padding:10px 4px;text-align:center;font-size:12px;color:var(--mut);box-shadow:0 1px 5px rgba(0,0,0,.12)}
.stat b{display:block;font-size:18px;color:var(--b)}
.stat.warn b{color:#d63a2a}
.item{border-bottom:1px solid var(--line);padding:12px 0}
.item:last-child{border:0}
.top{display:flex;justify-content:space-between;align-items:center;gap:8px}
.qty{font-size:20px;font-weight:bold}
.low{color:#d63a2a;font-size:13px}
.thumb{width:56px;height:56px;object-fit:cover;border-radius:8px;margin-right:10px;flex:none}
.ph{width:56px;height:56px;border-radius:8px;margin-right:10px;background:var(--bg);display:flex;align-items:center;justify-content:center;font-size:24px;flex:none}
#pPrev{width:100px;height:100px;object-fit:cover;border-radius:10px;margin-bottom:10px}
.ctl{display:grid;grid-template-columns:1fr auto;gap:6px;margin-top:8px}
.ctl input{margin:0;padding:10px}.ctl button{padding:10px;font-size:14px}
.in{background:#0a8a4a}.red{background:#d63a2a}.del{background:transparent;color:var(--mut);border:1px solid var(--line);font-weight:normal}
.small{width:auto;padding:10px 14px;font-size:14px}
.q{display:flex;align-items:center;gap:6px}.q button{width:32px;height:32px;padding:0;font-size:16px}
.err{color:#d63a2a;font-size:14px;min-height:18px;margin-bottom:6px}
.muted{color:var(--mut);font-size:14px}
.tot{font-size:18px;font-weight:bold;color:var(--b);margin:10px 0}
.tag{font-size:12px;color:#fff;padding:2px 8px;border-radius:10px}
.rowl{display:flex;justify-content:space-between;padding:4px 0;font-size:14px}
.pay{border:1px solid var(--line);border-radius:10px;padding:10px;margin-bottom:12px}
.pay .rowl{font-size:16px}
.dueb{color:#d63a2a}.chgb{color:#0a8a4a}
</style>
</head>
<body>

<div id="loginView">
  <div class="login">
    <div class="logo">MARKET <span>STOCK</span></div>
    <p>Connectez-vous à votre espace</p>
    <input type="tel" id="numero" inputmode="numeric" placeholder="Numéro de téléphone" autocomplete="off">
    <input type="password" id="pin" inputmode="numeric" placeholder="Code PIN" maxlength="4" autocomplete="off">
    <button onclick="connexion()">SE CONNECTER</button>
    <div id="message"></div>
    <div class="footer">MARKET STOCK © 2026</div>
  </div>
</div>

<div id="home" class="hide">
  <header><h1>MARKET <span>STOCK</span></h1><button id="out" onclick="deconnexion()">Quitter</button></header>
  <nav>
    <button id="t-vente" class="on" onclick="tab('vente')">🛒 Ventes</button>
    <button id="t-stock" onclick="tab('stock')">📦 Stock</button>
    <button id="t-hist" onclick="tab('hist')">📋 Historique</button>
  </nav>

  <section id="stock" class="hide">
    <div class="stats">
      <div class="stat"><b id="nProd">0</b>Produits</div>
      <div class="stat warn"><b id="nLow">0</b>Stock faible</div>
      <div class="stat"><b id="vStock">0</b>Valeur (FCFA)</div>
    </div>
    <div class="box">
      <h2>➕ Ajouter un produit</h2>
      <input id="pName" placeholder="Nom du produit">
      <div class="two">
        <input id="pPrice" type="number" inputmode="numeric" min="0" placeholder="Prix unitaire (FCFA)">
        <input id="pQty" type="number" inputmode="numeric" min="0" placeholder="Quantité">
      </div>
      <input id="pMin" type="number" inputmode="numeric" min="0" placeholder="Alerte stock faible (ex. 5)">
      <p class="muted" style="margin-bottom:6px">📷 Photo du produit (galerie ou appareil photo)</p>
      <input id="pFile" type="file" accept="image/*" onchange="pickPhoto(this)">
      <img id="pPrev" class="hide" alt="">
      <p class="err" id="addErr"></p>
      <button onclick="addProduct()">Ajouter</button>
    </div>
    <div class="box"><h2>📦 Mon stock</h2><input id="qStock" type="search" placeholder="🔍 Rechercher un produit" oninput="renderStock()" autocomplete="off"><div id="list"></div></div>
  </section>

  <section id="vente">
    <div class="box"><h2>🛒 Produits à vendre</h2><input id="qSell" type="search" placeholder="🔍 Rechercher un produit à vendre" oninput="renderVente()" autocomplete="off"><div id="sellList"></div></div>
    <div class="box">
      <h2>Panier de vente</h2>
      <div id="cartItems"></div>
      <div class="tot">Total : <span id="total">0</span> FCFA</div>
      <input id="client" placeholder="Nom du client (facultatif)">
      <input id="paid" type="number" inputmode="numeric" min="0" placeholder="Montant versé par le client (avance)" oninput="calcPay()">
      <div class="pay">
        <div class="rowl"><span>Reste à payer</span><b class="dueb"><span id="reste">0</span> FCFA</b></div>
        <div class="rowl"><span>Monnaie à rendre</span><b class="chgb"><span id="rendre">0</span> FCFA</b></div>
      </div>
      <p class="err" id="saleErr"></p>
      <button onclick="validerVente()">Valider la vente</button>
      <button class="del" style="margin-top:8px" onclick="cart=[];renderVente()">Vider le panier</button>
    </div>
  </section>

  <section id="hist" class="hide">
    <div class="stats">
      <div class="stat"><b id="hCount">0</b>Ventes du jour</div>
      <div class="stat"><b id="hTotal">0</b>Total du jour (FCFA)</div>
      <div class="stat warn"><b id="hDue">0</b>Reste à encaisser</div>
    </div>
    <div class="box">
      <select id="filt" onchange="filt=this.value;renderHist()">
        <option value="all">Tout</option><option value="vente">Ventes seulement</option><option value="entree">Entrées de stock seulement</option>
      </select>
      <div id="histList"></div>
    </div>
  </section>
</div>

<script>
var NUM="91040388",PIN="2208",stock=[],log=[],cart=[],filt="all",openId=null,pPhoto="";
function $(id){return document.getElementById(id)}
function load(k,d){try{var v=localStorage.getItem(k);return v?JSON.parse(v):d}catch(e){return d}}
function save(k,v){try{localStorage.setItem(k,JSON.stringify(v))}catch(e){}}
function esc(s){var d=document.createElement("div");d.textContent=s;return d.innerHTML}
function fmt(n){return String(n).replace(/\B(?=(\d{3})+(?!\d))/g," ")}
function byId(id){return stock.find(function(p){return p.id===id})}
function thumb(p){return p.photo?'<img class="thumb" src="'+p.photo+'" alt="">':'<div class="ph">📦</div>'}

function connexion(){
  var n=$("numero").value.replace(/\D/g,""),p=$("pin").value.trim(),m=$("message");
  if(n===NUM&&p===PIN){m.style.color="#0a8a4a";m.textContent="Connexion réussie !";save("ms_session",1);setTimeout(entrer,500)}
  else{m.style.color="#d63a2a";m.textContent="Numéro ou PIN incorrect !"}
}
function entrer(){
  $("loginView").classList.add("hide");$("home").classList.remove("hide");
  stock=load("ms_stock",[]).map(function(p){p.price=p.price||0;return p});log=load("ms_log",[]);renderAll();
}
function deconnexion(){save("ms_session",0);$("home").classList.add("hide");$("loginView").classList.remove("hide");$("pin").value="";$("message").textContent=""}
["numero","pin"].forEach(function(id){$(id).addEventListener("keydown",function(e){if(e.key==="Enter")connexion()})});
function tab(t){["stock","vente","hist"].forEach(function(x){$(x).classList.toggle("hide",x!==t);$("t-"+x).classList.toggle("on",x===t)});renderAll()}

function pickPhoto(inp){var f=inp.files[0];if(!f)return;var r=new FileReader();r.onload=function(){var im=new Image();im.onload=function(){var s=Math.min(1,300/Math.max(im.width,im.height)),c=document.createElement("canvas");c.width=Math.round(im.width*s);c.height=Math.round(im.height*s);c.getContext("2d").drawImage(im,0,0,c.width,c.height);pPhoto=c.toDataURL("image/jpeg",0.7);$("pPrev").src=pPhoto;$("pPrev").classList.remove("hide")};im.src=r.result};r.readAsDataURL(f)}
function nextLog(){return log.reduce(function(x,l){return Math.max(x,l.id)},0)+1}
function addLog(o){o.id=nextLog();o.ts=Date.now();o.date=new Date().toLocaleString("fr-FR");log.unshift(o);save("ms_log",log)}

/* STOCK */
function addProduct(){
  var n=$("pName").value.trim(),pr=parseInt($("pPrice").value,10),q=parseInt($("pQty").value,10),a=parseInt($("pMin").value,10);
  if(!n||isNaN(pr)||pr<0||isNaN(q)||q<0){$("addErr").textContent="Entrez un nom, un prix et une quantité valides.";return}
  var id=stock.reduce(function(x,p){return Math.max(x,p.id)},0)+1;
  stock.push({id:id,name:n,price:pr,qty:q,min:isNaN(a)?5:a,photo:pPhoto});save("ms_stock",stock);
  if(q>0)addLog({type:"entree",name:n,qty:q});
  ["pName","pPrice","pQty","pMin"].forEach(function(i){$(i).value=""});
  $("pFile").value="";$("pPrev").classList.add("hide");pPhoto="";$("addErr").textContent="";renderAll();
}
function entree(id){
  var inp=$("m"+id),v=parseInt(inp.value,10),p=byId(id);
  if(!p||isNaN(v)||v<=0)return;
  p.qty+=v;save("ms_stock",stock);addLog({type:"entree",name:p.name,qty:v});renderAll();
}
function setPrice(id){
  var inp=$("pr"+id),v=parseInt(inp.value,10),p=byId(id);
  if(!p||isNaN(v)||v<0)return;
  p.price=v;save("ms_stock",stock);renderAll();
}
function del(id){stock=stock.filter(function(p){return p.id!==id});cart=cart.filter(function(l){return l.id!==id});save("ms_stock",stock);renderAll()}
function renderStock(){
  var h="",low=0,val=0,q=$("qStock").value.trim().toLowerCase();
  stock.forEach(function(p){
    var l=p.qty<=p.min;if(l)low++;val+=p.qty*p.price;
    if(!q||p.name.toLowerCase().indexOf(q)<0)return;
    h+='<div class="item"><div class="top"><div style="display:flex;align-items:center">'+thumb(p)+'<div><b>'+esc(p.name)+'</b><br><span class="muted">'+fmt(p.price)+' FCFA / unité</span>'+(l?'<br><span class="low">⚠ Stock faible</span>':'')+'</div></div><div class="qty">'+p.qty+'</div></div>'
     +'<div class="ctl"><input id="m'+p.id+'" type="number" inputmode="numeric" min="1" placeholder="Quantité reçue"><button class="in" onclick="entree('+p.id+')">+ Entrée</button></div>'
     +'<div class="ctl"><input id="pr'+p.id+'" type="number" inputmode="numeric" min="0" placeholder="Nouveau prix unitaire"><button class="small" onclick="setPrice('+p.id+')">Prix</button></div>'
     +'<button class="del" style="margin-top:6px;padding:8px" onclick="del('+p.id+')">✕ Supprimer le produit</button></div>';
  });
  $("list").innerHTML=h||'<p class="muted">'+(q?'Aucun produit trouvé.':stock.length?'Tapez le nom d’un produit pour le rechercher.':'Aucun produit pour le moment.')+'</p>';
  $("nProd").textContent=stock.length;$("nLow").textContent=low;$("vStock").textContent=fmt(val);
}

/* VENTES */
function addCart(id){
  var p=byId(id);if(!p)return;
  var l=cart.find(function(x){return x.id===id}),cur=l?l.qty:0;
  if(cur>=p.qty)return;
  if(l)l.qty++;else cart.push({id:id,name:p.name,price:p.price,qty:1});
  renderVente();
}
function chg(id,d){
  var l=cart.find(function(x){return x.id===id}),p=byId(id);if(!l||!p)return;
  if(d>0&&l.qty>=p.qty)return;
  l.qty+=d;if(l.qty<=0)cart=cart.filter(function(x){return x.id!==id});renderVente();
}
function cartTotal(){return cart.reduce(function(s,l){return s+l.price*l.qty},0)}
function calcPay(){
  var t=cartTotal(),p=parseInt($("paid").value,10)||0;
  $("reste").textContent=fmt(Math.max(0,t-p));$("rendre").textContent=fmt(Math.max(0,p-t));
}
function renderVente(){
  var h="",q=$("qSell").value.trim().toLowerCase();
  stock.forEach(function(p){
    if(!q||p.name.toLowerCase().indexOf(q)<0)return;
    h+='<div class="item"><div class="top"><div style="display:flex;align-items:center">'+thumb(p)+'<div><b>'+esc(p.name)+'</b><br><span class="muted">'+fmt(p.price)+' FCFA · Stock : '+p.qty+'</span></div></div><button class="small" onclick="addCart('+p.id+')"'+(p.qty<=0?' disabled':'')+'>Ajouter</button></div></div>';
  });
  $("sellList").innerHTML=h||'<p class="muted">'+(q?'Aucun produit trouvé.':stock.length?'Tapez le nom d’un produit pour le rechercher.':'Ajoutez d’abord des produits dans l’onglet Stock.')+'</p>';
  var c="";
  cart.forEach(function(l){
    c+='<div class="item"><div class="top"><div>'+esc(l.name)+'<br><span class="muted">'+fmt(l.price)+' × '+l.qty+' = '+fmt(l.price*l.qty)+' FCFA</span></div><div class="q"><button onclick="chg('+l.id+',-1)">−</button><b>'+l.qty+'</b><button onclick="chg('+l.id+',1)">+</button></div></div></div>';
  });
  $("cartItems").innerHTML=c||'<p class="muted">Aucun produit dans le panier.</p>';
  $("total").textContent=fmt(cartTotal());$("saleErr").textContent="";calcPay();
}
function validerVente(){
  if(!cart.length){$("saleErr").textContent="Le panier est vide !";return}
  for(var i=0;i<cart.length;i++){var p=byId(cart[i].id);if(!p||p.qty<cart[i].qty){$("saleErr").textContent="Stock insuffisant pour "+cart[i].name+".";return}}
  var T=cartTotal(),P=parseInt($("paid").value,10)||0,cl=$("client").value.trim();
  if(T-P>0&&!cl){$("saleErr").textContent="Entrez le nom du client : il reste "+fmt(T-P)+" FCFA à payer.";return}
  cart.forEach(function(l){byId(l.id).qty-=l.qty});save("ms_stock",stock);
  addLog({type:"vente",client:cl,lines:cart.slice(),total:T,paid:Math.min(P,T),reste:Math.max(0,T-P),rendre:Math.max(0,P-T)});
  cart=[];$("client").value="";$("paid").value="";$("qSell").value="";renderAll();tab("hist");
}

/* HISTORIQUE */
function payer(id){
  var l=log.find(function(x){return x.id===id}),v=parseInt($("v"+id).value,10);
  if(!l||isNaN(v)||v<=0)return;
  var a=Math.min(v,l.reste);l.paid+=a;l.reste-=a;save("ms_log",log);renderAll();
}
function toggle(id){openId=openId===id?null:id;renderHist()}
function renderHist(){
  var h="",d=new Date().toDateString(),n=0,t=0,u=0;
  log.forEach(function(l){if(l.type==="vente"){if(new Date(l.ts).toDateString()===d){n++;t+=l.total}if(l.reste>0)u+=l.reste}});
  $("hCount").textContent=n;$("hTotal").textContent=fmt(t);$("hDue").textContent=fmt(u);
  log.filter(function(l){return filt==="all"||l.type===filt}).slice(0,100).forEach(function(l){
    if(l.type==="vente"){
      var pd=l.paid==null?l.total:l.paid;
      h+='<div class="item" style="cursor:pointer" onclick="toggle('+l.id+')"><div class="top"><div><span class="tag" style="background:#0a8a4a">Vente</span> <b>'+fmt(l.total)+' FCFA</b>'+(l.reste>0?' <span class="tag" style="background:#d63a2a">Reste '+fmt(l.reste)+'</span>':'')+'<br><span class="muted">'+esc(l.date)+(l.client?' · '+esc(l.client):'')+'</span></div></div>';
      if(openId===l.id){
        l.lines.forEach(function(x){h+='<div class="rowl"><span>'+esc(x.name)+' × '+x.qty+'</span><span>'+fmt(x.price*x.qty)+' FCFA</span></div>'});
        h+='<div class="rowl"><b>Avance / versé</b><b>'+fmt(pd)+' FCFA</b></div><div class="rowl"><b class="dueb">Reste à payer</b><b class="dueb">'+fmt(l.reste||0)+' FCFA</b></div>';
        if(l.rendre>0)h+='<div class="rowl"><b class="chgb">Monnaie rendue</b><b class="chgb">'+fmt(l.rendre)+' FCFA</b></div>';
        if(l.reste>0)h+='<div class="ctl" onclick="event.stopPropagation()"><input id="v'+l.id+'" type="number" inputmode="numeric" min="1" placeholder="Nouveau versement du client"><button class="in" onclick="payer('+l.id+')">Encaisser</button></div>';
      }
      h+='</div>';
    }else{
      h+='<div class="item"><span class="tag" style="background:var(--b)">Entrée</span> <b>'+esc(l.name)+' +'+l.qty+'</b><br><span class="muted">'+esc(l.date)+'</span></div>';
    }
  });
  $("histList").innerHTML=h||'<p class="muted" style="margin-top:8px">Aucune opération pour le moment.</p>';
}
function renderAll(){renderStock();renderVente();renderHist()}
if(load("ms_session",0)===1)entrer();
</script>
</body>
</html>

