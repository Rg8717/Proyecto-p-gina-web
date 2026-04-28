# Proyecto-p-gina-web
La creación de página web 
<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<title>Proyecto Web CBTIS 225</title>

<style>
body {
    font-family: "Segoe UI", "Georgia", serif;
    margin: 0;
    background-color: #2c2c2c;
    color: #e0e0e0;
}

/* HEADER */
header {
    background-color: #1f1f1f;
    text-align: center;
    padding: 20px;
    border-bottom: 2px solid #444;
}

/* NAV */
nav {
    background-color: #3a3a3a;
    text-align: center;
    padding: 10px;
}
nav a {
    color: #e0e0e0;
    margin: 10px;
    cursor: pointer;
    text-decoration: none;
    font-weight: bold;
}
nav a:hover {
    color: white;
}

/* SECCIONES */
section {
    padding: 20px;
    display: none;
    opacity: 0;
    transition: opacity 0.5s ease;
}
section.active {
    display: block;
    opacity: 1;
}

/* CARDS */
.card {
    background: #3a3a3a;
    padding: 15px;
    border-radius: 10px;
    margin-bottom: 15px;
}

/* BOTONES */
button {
    background-color: #555;
    color: white;
    border: none;
    padding: 10px;
    margin-top: 10px;
    border-radius: 5px;
    cursor: pointer;
}
button:hover {
    background-color: #777;
}

/* OCULTO */
.hidden {
    display: none;
}

/* IMÁGENES */
img {
    width: 100%;
    border-radius: 10px;
    margin-top: 10px;
}

/* FOOTER */
footer {
    background-color: #1f1f1f;
    text-align: center;
    padding: 10px;
    border-top: 2px solid #444;
}
</style>
</head>

<body>

<header>
    <h1>Proyecto Página Web</h1>
    <p>Creada mediante un proyecto escolar por alumnos del CBTIS 225</p>
</header>

<nav>
    <a onclick="toggleSeccion('inicio')">Inicio</a>
    <a onclick="toggleSeccion('proyecto')">Proyecto</a>
    <a onclick="toggleSeccion('equipo')">Equipo</a>
    <a onclick="toggleSeccion('contacto')">Contacto</a>
</nav>

<!-- INICIO LARGO -->
<section id="inicio" class="active">

    <div class="card">
        <h2>Bienvenido</h2>
        <p>
            Esta página web fue creada como parte de un proyecto escolar por alumnos del CBTIS 225.
            Nuestro objetivo es demostrar los conocimientos adquiridos en el desarrollo web.
        </p>
        <img src="https://images.unsplash.com/photo-1498050108023-c5249f4df085">
    </div>

    <div class="card">
        <h2>¿Qué encontrarás aquí?</h2>
        <p>
            En esta página podrás conocer más sobre nuestro proyecto, los integrantes del equipo
            y la importancia del desarrollo web.
        </p>
        <img src="https://images.unsplash.com/photo-1518770660439-4636190af475">
    </div>

    <div class="card">
        <h2>Nuestra visión</h2>
        <p>
            Buscamos motivar a más estudiantes a aprender programación y crear soluciones digitales.
        </p>
        <img src="https://images.unsplash.com/photo-1537432376769-00a2d1f8e03c">
    </div>

    <div class="card">
        <h2>Importancia del desarrollo web</h2>
        <p>
            El desarrollo web permite crear proyectos, emprender y desarrollar habilidades clave para el futuro.
        </p>
        <img src="https://images.unsplash.com/photo-1504384308090-c894fdcc538d">
    </div>

</section>

<!-- PROYECTO -->
<section id="proyecto">
    <div class="card">
        <h2>Sobre el Proyecto</h2>
        <button onclick="toggle('infoProyecto')">Ver información</button>
        <p id="infoProyecto" class="hidden">
            Es importante que las nuevas generaciones aprendan a crear páginas web porque vivimos en una era digital.
            Esto fomenta creatividad, pensamiento lógico y oportunidades laborales.
        </p>
        <img src="https://images.unsplash.com/photo-1555066931-4365d14bab8c">
    </div>
</section>

<!-- EQUIPO -->
<section id="equipo">
    <div class="card">
        <h2>Integrantes del Equipo</h2>
        <button onclick="toggle('listaEquipo')">Ver integrantes</button>
        <ul id="listaEquipo" class="hidden">
            <li>Sofía Camila Cruz Méndez</li>
            <li>Fernando Balderas González</li>
            <li>Aarón Morán Rodríguez</li>
            <li>Santiago Isaac Rojas Sánchez</li>
        </ul>
        <img src="https://images.unsplash.com/photo-1522202176988-66273c2fd55f">
    </div>
</section>

<!-- CONTACTO -->
<section id="contacto">
    <div class="card">
        <h2>Contacto</h2>
        <p>Email: Aaron.moranr87@gmail.com</p>
        <p>Teléfono: 477-000-0000</p>
        <img src="https://images.unsplash.com/photo-1516321318423-f06f85e504b3">
    </div>
</section>

<footer>
    <p>© 2026 CBTIS 225</p>
</footer>

<script>
function toggleSeccion(id) {
    let secciones = document.querySelectorAll("section");
    secciones.forEach(sec => {
        if (sec.id === id) {
            sec.classList.toggle("active");
        } else {
            sec.classList.remove("active");
        }
    });
}

function toggle(id) {
    let elemento = document.getElementById(id);
    if (elemento.style.display === "block") {
        elemento.style.display = "none";
    } else {
        elemento.style.display = "block";
    }
}
</script>

</body>
</html>
