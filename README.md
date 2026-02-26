<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Nubex Beta</title>

<!-- 🔥 FAVICON -->
<link rel="icon" type="image/png" href="favicon.png">

<style>
*{margin:0;padding:0;box-sizing:border-box;font-family:'Poppins', sans-serif;}
body{background:#f0f7ff;color:#111;}

/* ===== Navegación ===== */
nav{
background:linear-gradient(90deg,#6a11cb,#2575fc);
color:white;
padding:18px 30px;
display:flex;
justify-content:space-between;
align-items:center;
box-shadow:0 4px 10px rgba(0,0,0,0.2);
border-radius:0 0 15px 15px;
}

.cart{
cursor:pointer;
background:#ff5ec4;
padding:10px 20px;
border-radius:30px;
margin-left:10px;
font-weight:bold;
transition:0.3s;
}

.cart:hover{
background:#ff1ca3;
}

/* ===== Hero ===== */
.hero{
background:linear-gradient(135deg,#12c2e9,#c471ed,#f64f59);
color:white;
text-align:center;
padding:60px 20px;
border-radius:20px;
box-shadow:0 5px 15px rgba(0,0,0,0.2);
}

/* ===== Productos ===== */
.products{
display:grid;
grid-template-columns:repeat(auto-fit,minmax(250px,1fr));
gap:25px;
padding:40px;
}

.card{
background:white;
padding:20px;
border-radius:20px;
text-align:center;
position:relative;
transition:transform 0.3s, box-shadow 0.3s;
}

.card:hover{
transform:translateY(-5px);
box-shadow:0 10px 20px rgba(0,0,0,0.2);
}

.card img{
width:100%;
height:200px;
object-fit:cover;
border-radius:15px;
}

.card button{
margin-top:10px;
padding:10px 20px;
border:none;
background:#6a11cb;
color:white;
border-radius:25px;
cursor:pointer;
transition:0.3s;
}

.card button:hover{
background:#2575fc;
}

.delete-btn{
background:#ff3860;
margin-top:5px;
}

/* ===== Perfil ===== */
.profile{
display:none;
padding:40px;
background:linear-gradient(135deg,#43e97b,#38f9d7);
border-radius:20px;
box-shadow:0 5px 15px rgba(0,0,0,0.2);
color:#111;
}

/* ===== Zona VIP ===== */
.vip-section{
display:none;
padding:30px;
background:linear-gradient(135deg,#fcd34d,#f97316);
border-radius:20px;
margin:40px 20px;
text-align:center;
color:white;
font-weight:bold;
font-size:1.2em;
box-shadow:0 5px 15px rgba(0,0,0,0.2);
}

/* ===== Modal ===== */
.modal{
display:none;
position:fixed;
top:0;
left:0;
width:100%;
height:100%;
background:rgba(0,0,0,0.6);
justify-content:center;
align-items:center;
}

.modal-content{
background:white;
padding:25px;
border-radius:20px;
width:350px;
}

input,select{
margin:8px 0;
padding:10px;
width:100%;
border-radius:10px;
border:1px solid #ccc;
}

footer{
background:#111;
color:white;
text-align:center;
padding:30px;
margin-top:50px;
border-radius:15px 15px 0 0;
}
</style>
</head>
<body>

<nav>
<h1 onclick="goHome()" style="cursor:pointer;">Super World</h1>
<div style="display:flex;">
<div class="cart" id="profileButton" style="display:none;">👤 Perfil</div>
<div class="cart" id="authButton">👤 Iniciar sesión</div>
</div>
</nav>

<section class="hero" id="heroSection">
<h2>Bienvenido a tu mercado online</h2>
<p>¡Compra, vende y descubre productos únicos!</p>
</section>

<!-- ===== Zona VIP ===== -->
<section class="vip-section" id="vipSection">
<h2>Zona VIP</h2>
<p>¡Bienvenido VIP! Tus comisiones son más bajas y tienes acceso a ofertas exclusivas 🎉</p>
</section>

<section style="padding:20px;text-align:center;">
<select id="filterCategory" onchange="displayProducts()">
<option value="all">Todas</option>
<option value="Ropa">Ropa</option>
<option value="Tecnología">Tecnología</option>
<option value="Segunda">Segunda mano</option>
</select>
</section>

<section class="products" id="product-list"></section>

<section class="profile" id="profileSection">
<h2 id="profileTitle"></h2>

<h3>Publicar producto</h3>
<input type="text" id="newName" placeholder="Nombre">
<input type="number" id="newPrice" placeholder="Precio">
<input type="file" id="newImg" accept="image/*">
<select id="newCategory">
<option value="Ropa">Ropa</option>
<option value="Tecnología">Tecnología</option>
<option value="Segunda">Segunda mano</option>
</select>
<button onclick="addProduct()">Publicar</button>

<h3 style="margin-top:30px;">Mis publicaciones</h3>
<div id="myProducts"></div>
</section>

<!-- MODAL -->
<div class="modal" id="authModal">
<div class="modal-content">
<h3 id="formTitle">Iniciar sesión</h3>
<form id="authForm">
<input type="text" id="nombre" placeholder="Nombre" style="display:none;">
<input type="email" id="email" placeholder="Email" required>
<input type="password" id="password" placeholder="Contraseña" required>
<button type="submit">Continuar</button>
</form>
<p>
<span id="toggleText">¿No tienes cuenta?</span>
<a href="#" onclick="toggleMode()">Registrarse</a>
</p>
<button onclick="closeAuth()">Cerrar</button>
</div>
</div>

<footer>© 2026 Super World</footer>

<script>
let isRegister=false;
let products=JSON.parse(localStorage.getItem("products"))||[];

function displayProducts(){
const list=document.getElementById("product-list");
list.innerHTML="";
const filter=document.getElementById("filterCategory").value;
const user=JSON.parse(localStorage.getItem("user"));

products.forEach((p,index)=>{
if(filter==="all"||p.category===filter){
list.innerHTML+=`
<div class="card">
<img src="${p.img}">
<h3>${p.name}</h3>
<p>$${p.price}</p>
<small>${p.category}</small>
${user && p.owner===user.email ? `<button class="delete-btn" onclick="deleteProduct(${index})">Eliminar</button>`:""}
</div>`;
}
});
}

function addProduct(){
if(!localStorage.getItem("token")){
alert("Debes iniciar sesión");
return;
}

const file=document.getElementById("newImg").files[0];
if(!file){
alert("Selecciona una imagen");
return;
}

const reader=new FileReader();

reader.onload=function(e){
const name=document.getElementById("newName").value;
const price=document.getElementById("newPrice").value;
const category=document.getElementById("newCategory").value;
const user=JSON.parse(localStorage.getItem("user"));

const newProduct={
name,
price,
category,
img:e.target.result,
owner:user.email
};

products.push(newProduct);
localStorage.setItem("products",JSON.stringify(products));

displayProducts();
loadMyProducts();
alert("Producto publicado");
};

reader.readAsDataURL(file);
}

function deleteProduct(index){
if(confirm("¿Eliminar producto?")){
products.splice(index,1);
localStorage.setItem("products",JSON.stringify(products));
displayProducts();
loadMyProducts();
}
}

function loadMyProducts(){
const container=document.getElementById("myProducts");
container.innerHTML="";
const user=JSON.parse(localStorage.getItem("user"));

products.forEach((p,index)=>{
if(p.owner===user.email){
container.innerHTML+=`
<div class="card">
<img src="${p.img}">
<h4>${p.name}</h4>
<p>$${p.price}</p>
<button class="delete-btn" onclick="deleteProduct(${index})">Eliminar</button>
</div>`;
}
});
}

function loadProfile(){
if(!localStorage.getItem("token"))return;

document.getElementById("product-list").style.display="none";
document.getElementById("heroSection").style.display="none";
document.getElementById("profileSection").style.display="block";

const user=JSON.parse(localStorage.getItem("user"));
document.getElementById("profileTitle").innerText="Perfil de "+user.nombre;

loadMyProducts();
checkVIP();
}

function goHome(){
document.getElementById("profileSection").style.display="none";
document.getElementById("product-list").style.display="grid";
document.getElementById("heroSection").style.display="block";
}

const authForm=document.getElementById("authForm");

authForm.addEventListener("submit",function(e){
e.preventDefault();

const nombre=document.getElementById("nombre").value;
const email=document.getElementById("email").value;
const password=document.getElementById("password").value;

if(isRegister){
const user={nombre,email,password,isVIP:false};
localStorage.setItem("user",JSON.stringify(user));
alert("Cuenta creada");
}else{
const savedUser=JSON.parse(localStorage.getItem("user"));
if(!savedUser||savedUser.email!==email||savedUser.password!==password){
alert("Credenciales incorrectas");
return;
}
}

localStorage.setItem("token","logged");
closeAuth();
updateAuthUI();
});

const authButton=document.getElementById("authButton");
const profileButton=document.getElementById("profileButton");

function updateAuthUI(){
if(localStorage.getItem("token")){
authButton.innerText="Cerrar sesión";
profileButton.style.display="block";
}else{
authButton.innerText="👤 Iniciar sesión";
profileButton.style.display="none";
goHome();
}
}

profileButton.addEventListener("click",loadProfile);

authButton.addEventListener("click",()=>{
if(localStorage.getItem("token")){
localStorage.removeItem("token");
updateAuthUI();
document.getElementById("vipSection").style.display="none";
}else{
document.getElementById("authModal").style.display="flex";
}
});

function closeAuth(){
document.getElementById("authModal").style.display="none";
}

function toggleMode(){
isRegister=!isRegister;
document.getElementById("nombre").style.display=isRegister?"block":"none";
document.getElementById("formTitle").innerText=isRegister?"Crear cuenta":"Iniciar sesión";
document.getElementById("toggleText").innerText=isRegister?"¿Ya tienes cuenta?":"¿No tienes cuenta?";
}

function checkVIP(){
const user=JSON.parse(localStorage.getItem("user"));
if(user && user.isVIP){
document.getElementById("vipSection").style.display="block";
}else{
document.getElementById("vipSection").style.display="none";
}
}

displayProducts();
updateAuthUI();
</script>

</body>
</html>
