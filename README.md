<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>IronCraft - Soportes Metálicos</title>

<link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;600;700&display=swap" rel="stylesheet">

<style>
*{
margin:0;
padding:0;
box-sizing:border-box;
font-family:'Poppins',sans-serif;
}

body{
background:#0d0d0d;
color:white;
overflow-x:hidden;
}

/* --- ESTILO DEL LOGO FLOTANTE CORREGIDO --- */
.logo-flotante {
position: fixed;
top: 20px;          /* Distancia desde arriba */
left: 20px;         /* Distancia desde la izquierda */
width: 120px;       /* Tamaño del logo en pantalla */
height: auto;
z-index: 1000;      /* Se asegura de que quede por encima de todo */
transition: transform 0.3s ease;
filter: drop-shadow(0 4px 10px rgba(0, 0, 0, 0.7)); /* Sombra para que resalte */
}

.logo-flotante:hover {
transform: scale(1.1); /* Se agranda un poquito al pasar el mouse */
}
/* ------------------------------------------ */

.hero{
height:100vh;
background:
linear-gradient(rgba(0,0,0,.65),rgba(0,0,0,.65)),
url('https://images.unsplash.com/photo-1504307651254-35680f356dfd?auto=format&fit=crop&w=1920&q=80');
background-size:cover;
background-position:center;
display:flex;
align-items:center;
justify-content:center;
text-align:center;
}

.hero-content h1{
font-size:5rem;
font-weight:700;
background:linear-gradient(90deg,#ffffff,#c0c0c0,#777);
-webkit-background-clip:text;
-webkit-text-fill-color:transparent;
}

.hero-content p{
font-size:1.3rem;
margin:20px 0;
color:#ddd;
}

.btn{
display:inline-block;
padding:15px 35px;
background:linear-gradient(45deg,#00c6ff,#0072ff);
border-radius:50px;
text-decoration:none;
color:white;
font-weight:600;
transition:.3s;
}

.btn:hover{
transform:scale(1.08);
}

section{
padding:100px 8%;
}

.title{
text-align:center;
font-size:3rem;
margin-bottom:60px;
}

.products{
display:grid;
grid-template-columns:repeat(auto-fit,minmax(320px,1fr));
gap:30px;
}

.card{
background:#171717;
border-radius:20px;
overflow:hidden;
transition:.4s;
box-shadow:0 0 20px rgba(0,114,255,.15);
}

.card:hover{
transform:translateY(-10px);
}

.card img{
width:100%;
height:250px;
object-fit:cover;
}

.card-content{
padding:25px;
}

.card-content h3{
margin-bottom:10px;
font-size:1.5rem;
}

.card-content p{
color:#c7c7c7;
}

.about{
text-align:center;
max-width:900px;
margin:auto;
font-size:1.2rem;
line-height:1.8;
color:#d5d5d5;
}

.contact{
background:linear-gradient(135deg,#111,#1f1f1f);
border-radius:25px;
padding:60px;
text-align:center;
}

.contact h2{
font-size:3rem;
margin-bottom:20px;
}

.socials{
margin-top:30px;
display:flex;
justify-content:center;
gap:20px;
flex-wrap:wrap;
}

.socials a{
padding:15px 35px;
border-radius:50px;
text-decoration:none;
font-weight:700;
color:white;
transition:.3s;
}

.whatsapp{
background:#25D366;
}

.instagram{
background:#E1306C;
}

.socials a:hover{
transform:scale(1.08);
}

footer{
padding:30px;
text-align:center;
background:black;
color:#888;
}
</style>
</head>
<body>

<div class="logo-flotante">
  <svg viewBox="0 0 300 220" xmlns="http://www.w3.org/2000/svg">
    <circle cx="100" cy="60" r="15" stroke="#cccccc" stroke-width="6" fill="none" />
    <path d="M100,75 L100,115 L80,155 M100,115 L120,155 M100,90 L75,100 L75,115 M100,90 L145,65" stroke="#cccccc" stroke-width="6" stroke-linecap="round" stroke-linejoin="round" fill="none"/>
    
    <circle cx="200" cy="60" r="15" stroke="#cccccc" stroke-width="6" fill="none" />
    <path d="M200,75 L200,115 L180,155 M200,115 L220,155 M200,90 L225,100 L225,115 M200,90 L155,65" stroke="#cccccc" stroke-width="6" stroke-linecap="round" stroke-linejoin="round" fill="none"/>
    
    <path d="M150,40 L150,15 M135,45 L115,25 M165,45 L185,25" stroke="#FFC107" stroke-width="5" stroke-linecap="round"/>
    <circle cx="150" cy="55" r="6" fill="#FFC107"/>

    <rect x="15" y="165" width="270" height="50" rx="12" stroke="#cccccc" stroke-width="5" fill="#141414" />
    <text x="32" y="200" font-family="'Poppins', sans-serif" font-weight="700" font-size="25" fill="#ffffff">METAL</text>
    <text x="165" y="200" font-family="'Poppins', sans-serif" font-weight="700" font-size="25" fill="#FFC107">BROS</text>
  </svg>
</div>

<section class="hero">
<div class="hero-content">
<h1>METALBROS</h1>
<p>Soportes metálicos premium para celulares, plantas y decoración.</p>
<a href="#contacto" class="btn">Consultar Ahora</a>
</div>
</section>

<section>
<h2 class="title">Nuestros Productos</h2>

<div class="products">

<div class="card">
<img src="https://images.unsplash.com/photo-1511707171634-5f897ff02aa9?auto=format&fit=crop&w=1200&q=80">
<div class="card-content">
<h3>Soportes para Celulares</h3>
<p>Diseño moderno, resistente y elegante para cualquier escritorio.</p>
</div>
</div>

<div class="card">
<img src="https://images.unsplash.com/photo-1485955900006-10f4d324d411?auto=format&fit=crop&w=1200&q=80">
<div class="card-content">
<h3>Soportes para Plantas</h3>
<p>Fabricados en metal de alta calidad con acabados profesionales.</p>
</div>
</div>

<div class="card">
<img src="https://images.unsplash.com/photo-1505693416388-ac5ce068fe85?auto=format&fit=crop&w=1200&q=80">
<div class="card-content">
<h3>Diseños Personalizados</h3>
<p>Realizamos proyectos únicos según tus necesidades.</p>
</div>
</div>

</div>
</section>

<section>
<h2 class="title">Quiénes Somos</h2>
<div class="about">
Somos una empresa dedicada a la fabricación de soportes metálicos de alta calidad.
Cada pieza está diseñada para combinar resistencia, funcionalidad y estética,
ofreciendo productos duraderos y con terminaciones profesionales.
</div>
</section>

<section id="contacto">
<div class="contact">
<h2>Consultar Precios</h2>
<p>No publicamos precios porque realizamos trabajos personalizados para cada cliente.</p>

<div class="socials">
<a href="https://wa.me/5493541639091" class="whatsapp">WhatsApp</a>
<a href="https://instagram.com/metalbros.ok" class="instagram">Instagram</a>
</div>

</div>
</section>

<footer>
© 2026 Metalbros - Soportes Metálicos 
</footer>

</body>
</html>
