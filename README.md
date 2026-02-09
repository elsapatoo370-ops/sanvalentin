<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<title>San Valentín</title>

<style>
    body {
        background-color: #ffdde1;
        text-align: center;
        font-family: Arial, sans-serif;
        margin-top: 100px;
    }

    h1 {
        font-size: 40px;
        color: #b3003b;
    }

    button {
        padding: 15px 30px;
        font-size: 20px;
        margin: 20px;
        border: none;
        border-radius: 10px;
        cursor: pointer;
        transition: 0.3s;
    }

    #si {
        background-color: #ff4d6d;
        color: white;
    }

    #no {
        background-color: #999;
        color: white;
        position: relative;
    }

    #invitacion {
        display: none;
        margin-top: 40px;
        font-size: 22px;
        color: #80002a;
    }
</style>
</head>

<body>

<h1>¿Querés ser mi San Valentín?</h1>

<button id="si">Sí</button>
<button id="no">No</button>

<div id="invitacion">
    💌 Cita el 14 de febrero a las 15:30 horas<br><br>
    Vestirse elegante 👔✨<br>
    Ir con ganas de comer rico 🍝🍰<br><br>
    Te amo ❤️
</div>

<script>
let botonSi = document.getElementById("si");
let botonNo = document.getElementById("no");
let invitacion = document.getElementById("invitacion");

let tamaño = 20;

botonNo.addEventListener("mouseover", function() {
    tamaño += 10;
    botonSi.style.fontSize = tamaño + "px";
    
    // Mueve el botón "No"
    let x = Math.random() * 300 - 150;
    let y = Math.random() * 300 - 150;
    botonNo.style.transform = "translate(" + x + "px," + y + "px)";
});

botonSi.addEventListener("click", function() {
    invitacion.style.display = "block";
    botonNo.style.display = "none";
    botonSi.style.display = "none";
});
</script>

</body>
</html>
