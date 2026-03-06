<!DOCTYPE html>
<html lang="es">

<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<title>Mystic Bazar</title>

<style>

body{
font-family: Arial;
margin:0;
background:#fff;
color:#000;
}

header{
text-align:center;
padding:30px;
background:white;
border-bottom:1px solid #eee;
}

.logo{
width:160px;
}

h1{
letter-spacing:3px;
}

nav{
background:#ffb6c1;
padding:15px;
text-align:center;
}

nav a{
margin:10px;
text-decoration:none;
color:black;
font-weight:bold;
}

.container{
padding:40px;
max-width:1200px;
margin:auto;
}

.productos{
display:grid;
grid-template-columns:repeat(auto-fit,minmax(250px,1fr));
gap:30px;
}

.producto{
border:1px solid #eee;
padding:20px;
text-align:center;
border-radius:10px;
transition:0.3s;
}

.producto:hover{
box-shadow:0 5px 20px rgba(0,0,0,0.1);
}

.producto img{
width:100%;
border-radius:10px;
}

.precio{
font-size:20px;
color:#ff4f8b;
margin:10px 0;
}

button{
background:black;
color:white;
border:none;
padding:10px 20px;
cursor:pointer;
border-radius:5px;
}

button:hover{
background:#ff4f8b;
}

.envio{
background:#ffe4ec;
padding:30px;
margin-top:40px;
text-align:center;
border-radius:10px;
}

footer{
margin-top:60px;
background:black;
color:white;
text-align:center;
padding:20px;
}

.whatsapp{
position:fixed;
bottom:20px;
right:20px;
background:#25d366;
color:white;
padding:15px;
border-radius:50%;
font-size:22px;
text-decoration:none;
}

</style>

</head>


<body>


<header>

<img src="logo.png" class="logo">

<h1>MYSTIC BAZAR</h1>
<p>Accesorios & Deco</p>

</header>


<nav>

<a href="#">Inicio</a>
<a href="#productos">Productos</a>
<a href="#envios">Envíos</a>
<a href="https://instagram.com/_MysticBazar_" target="_blank">Instagram</a>

</nav>



<div class="container">


<h2 id="productos">Productos</h2>

<div class="productos">


<div class="producto">

<img src="producto1.jpg">

<h3>Velas decorativas</h3>

<p class="precio">$5000</p>

<button onclick="comprar('Velas decorativas')">Comprar</button>

</div>



<div class="producto">

<img src="producto2.jpg">

<h3>Porta sahumerio</h3>

<p class="precio">$3500</p>

<button onclick="comprar('Porta sahumerio')">Comprar</button>

</div>



<div class="producto">

<img src="producto3.jpg">

<h3>Pulsera mística</h3>

<p class="precio">$4200</p>

<button onclick="comprar('Pulsera mística')">Comprar</button>

</div>


</div>



<div id="envios" class="envio">

<h2>Envíos</h2>

<p>Realizamos envíos a todo el país mediante Correo Argentino.</p>

<p>Podes calcular el costo del envío aquí:</p>

<a href="https://www.correoargentino.com.ar/formularios/cotizador-envios" target="_blank">

<button>Calcular envío</button>

</a>

</div>


</div>



<footer>

<p>© Mystic Bazar</p>

<p>Instagram: @_MysticBazar_</p>

</footer>



<a class="whatsapp" href="https://wa.me/5491126921942" target="_blank">

💬

</a>



<script>

function comprar(producto){

let telefono="5491126921942"

let mensaje="Hola! Quiero comprar: "+producto

let url="https://wa.me/"+telefono+"?text="+encodeURIComponent(mensaje)

window.open(url)

}

</script>


</body>

</html>
