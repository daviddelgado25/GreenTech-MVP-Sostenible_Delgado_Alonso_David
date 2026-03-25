Imagen
Había Bootstrap, jQuery y Moment.js solo para pintar un botón y poner el año actual y lo he cambiado por CSS.

Tipografía
Había Google Fonts y lo he cambiado a System Fonts  El peso de la tipografía ahora es 0 eliminando tiempo de carga y consumo de datos.

Iconos
Había Font Awesome y cargaba una hoja de estilos entera a cambio he insertado el icono como un SVG Inline. El icono ahora son solo unas líneas de código de texto y no pesa nada.

Obsolescencia Programada
El problema: El código obligaba al móvil a leer y ejecutar líneas de JavaScript innecesarias. En móviles antiguos, esto genera calor y lentitud. Ahora la web es ligera. Esto alarga la vida útil del hardware del usuario.
El ahorro: es de >90%.

Background: linear-gradient(rgba(0,0,0,0.5), rgba(0,0,0,0.5))
Esta es una de las técnicas más óptimas para mejorar la legibilidad ahorraría tiempo y energía de procesamiento.
Imagina que pones una foto brillante en tu web y encima escribes un texto en blanco. ¡No se leería nada! El linear-gradient oscurece la foto.

RGBA (Red, Green, Blue, Alpha)
0, 0, 0: Son los niveles de Rojo, Verde y Azul. El 0 significa color negro.
0.5: En el canal Alpha hay un 50% de transparencia.
Esto es mejor que subir una imagen oscurecida de tu ordenador
Ahorro de transferencia de datos: Si editas la imagen para que sea oscura y la guardas, el archivo puede pesar más. 
Accesibilidad: Garantizas que el contraste entre el texto y el fondo sea suficiente para personas con visibilidad reducida, cumpliendo con los estándares de Inclusión Digital.

Font-main
Lo que hace: No descarga ninguna fuente de internet. Usa la que viene instalada en el sistema operativo el usuario.
Impacto Sostenible: Usar Google Fonts puede pesar bastante. Al usar las del sistema el peso es 0.
<!doctype html>
<html lang="es">
<head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <meta name="description" content="MVP Sostenible de GreenTech para la protección del planeta.">
    <title>Salvemos el Planeta - GreenTech Solutions</title>
    <style>
        /* Variables para facilitar mantenimiento y reducir repetición */
        :root {
            --primary-green: #28a745;
            --dark-green: #1e7e34;
            --light-bg: #f4fdf4;
            --white: #ffffff;
            --font-main: system-ui, -apple-system, sans-serif; /* Fuente del sistema: 0KB de carga */
        }
        body {
            font-family: var(--font-main);
            background-color: var(--light-bg);
            margin: 0;
            color: #333;
        }
        .hero {
            background: linear-gradient(rgba(0,0,0,0.5), rgba(0,0,0,0.5)),
                        url('tierra.WebP') center/cover no-repeat;
            height: 100vh;
            display: flex;
            flex-direction: column;
            justify-content: center;
            align-items: center;
            text-align: center;
            color: white;
            padding: 20px;
        }
        h1 { font-size: clamp(2rem, 8vw, 4rem); margin: 0; }
        p { font-size: 1.2rem; margin-top: 1rem; }
        .btn-eco {
            background-color: green;
            color: white;
            padding: 12px 30px;
            font-size: 1.2rem;
            border-radius: 50px;
            transition: transform 0.2s, background 0.3s;
            align-items: center;
            gap: 10px;
        }
        .btn-eco:hover { background-color: green; transform: scale(1.05); }
        footer {
            text-align: center;
            padding: 1rem;
            background: #222;
            color: white;
        }
    </style>
</head>
<body>
    <main class="hero">
        <h1>Salvemos el Planeta</h1>
        <p>Únete a la revolución verde de GreenTech.</p>
        <button class="btn-eco">
            <svg width="20" height="20" viewBox="0 0 24 24" fill="currentColor"><path d="M17,8C8,10 5.9,16.17 3.82,21.34L5.71,22L6.66,19.7C7.14,19.87 7.64,20 8,20C19,20 22,3 22,3C21,5 14,5.25 9,6.25C4,7.25 2,11.5 2,13.5C2,15.5 3.75,17.25 3.75,17.25C7,8 17,8 17,8Z"/></svg>
            Quiero ayudar
        </button>
    </main>
    <footer>
        GreenTech Solutions &copy; <span id="year"></span> - Software de bajo impacto.
    </footer>
    <script>
        // Sustitución de Moment.js y jQuery por JS Nativo
        document.getElementById('year').textContent = new Date().getFullYear();
    </script>
</body>
</html>