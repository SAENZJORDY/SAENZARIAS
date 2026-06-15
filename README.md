[index.html](https://github.com/user-attachments/files/28939850/index.html)
<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Para mi renegona de mi corazón ❤️</title>
    <style>
        body {
            background-color: #7A5DC7;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            margin: 0;
            padding: 20px;
            display: flex;
            flex-direction: column;
            align-items: center;
            min-height: 100vh;
            overflow-x: hidden;
            position: relative;
            box-sizing: border-box;
        }

        /* --- VIDEOS DE FONDO GIGANTES (ESCRITORIO) --- */
        .bg-video-side {
            position: fixed;
            top: 0;
            width: 50vw;
            height: 100vh;
            object-fit: cover;
            z-index: 1;
            filter: blur(4px) brightness(0.6);
            pointer-events: none;
        }

        .video-left { left: 0; }
        .video-right { right: 0; }

        /* --- LETRAS DE LA CANCIÓN (ESCRITORIO) --- */
        .lyrics-container {
            position: fixed;
            top: 50%;
            transform: translateY(-50%);
            width: 32vw;
            z-index: 2;
            pointer-events: auto;
            text-align: center;
            text-shadow: 2px 2px 6px rgba(0, 0, 0, 0.85);
            font-weight: 500;
            transition: transform 0.4s ease-in-out;
        }

        .lyrics-container:hover {
            transform: translateY(-55%); 
        }

        .lyrics-left { left: 1.5vw; }
        .lyrics-right { right: 1.5vw; }

        .en {
            color: rgba(255, 255, 255, 0.95);
            font-size: 17px;
            margin: 2px 0 0 0;
            font-style: italic;
            letter-spacing: 0.5px;
        }

        .es {
            color: rgba(235, 235, 235, 0.75);
            font-size: 14px;
            margin: 0 0 14px 0;
            font-weight: normal;
        }

        /* Pantalla de bienvenida */
        #welcome-screen {
            position: fixed;
            top: 0;
            left: 0;
            width: 100vw;
            height: 100vh;
            background-color: #7A5DC7;
            display: flex;
            flex-direction: column;
            justify-content: center;
            align-items: center;
            z-index: 9999;
            transition: opacity 0.8s ease;
        }

        .enter-btn {
            background-color: white;
            color: #800020;
            border: none;
            padding: 15px 35px;
            font-size: 18px;
            font-weight: bold;
            border-radius: 30px;
            cursor: pointer;
            box-shadow: 0 10px 20px rgba(0,0,0,0.2);
            transition: transform 0.3s ease, background-color 0.3s ease;
            animation: pulseBtn 1.5s infinite;
        }

        .enter-btn:hover {
            transform: scale(1.1);
            background-color: #fdf0f2;
        }

        @keyframes pulseBtn {
            0% { transform: scale(1); box-shadow: 0 10px 20px rgba(0,0,0,0.2); }
            50% { transform: scale(1.05); box-shadow: 0 15px 25px rgba(255,255,255,0.4); }
            100% { transform: scale(1); box-shadow: 0 10px 20px rgba(0,0,0,0.2); }
        }

        /* Contenedor Principal */
        .card {
            background: white;
            padding: 25px;
            border-radius: 20px;
            box-shadow: 0 15px 35px rgba(0,0,0,0.4);
            max-width: 450px;
            width: 100%;
            text-align: center;
            box-sizing: border-box;
            z-index: 10;
            position: relative;
            opacity: 0;
            transform: translateY(20px);
            transition: all 1s ease;
        }

        .card.show {
            opacity: 1;
            transform: translateY(0);
        }

        h1 {
            color: #800020;
            font-size: 24px;
            margin-bottom: 5px;
        }

        .subtitle {
            color: #555;
            font-size: 14px;
            margin-bottom: 20px;
        }

        /* Muro de Galería */
        .gallery-grid {
            display: grid;
            grid-template-columns: repeat(2, 1fr);
            gap: 12px;
            margin-bottom: 25px;
            position: relative;
        }

        .gallery-item {
            width: 100%;
            height: 150px;
            object-fit: cover;
            border-radius: 12px;
            box-shadow: 0 4px 10px rgba(0,0,0,0.08);
            transition: all 0.5s cubic-bezier(0.34, 1.56, 0.64, 1);
            position: relative;
            z-index: 1;
        }

        .zoom-active {
            transform: scale(1.8); /* Ajustado levemente para que en celulares no se salga de los bordes */
            z-index: 99; 
            box-shadow: 0 20px 40px rgba(0, 0, 0, 0.5);
            border: 3px solid #800020;
        }

        /* Sección del Mensaje Especial */
        .message-box {
            background: #fdf0f2;
            border-left: 5px solid #800020;
            padding: 15px;
            border-radius: 4px 15px 15px 4px;
            text-align: left;
            margin-bottom: 25px;
            font-size: 15px;
            line-height: 1.6;
            color: #333;
        }

        /* Contador de Tiempo */
        .counter-title {
            color: #800020;
            font-weight: bold;
            margin-bottom: 10px;
            font-size: 16px;
        }

        #timer {
            display: grid;
            grid-template-columns: repeat(4, 1fr);
            gap: 5px;
            margin-bottom: 25px;
        }

        .time-box {
            background: #800020;
            color: white;
            padding: 10px 5px;
            border-radius: 10px;
            font-size: 18px;
            font-weight: bold;
        }

        .time-box span {
            display: block;
            font-size: 10px;
            font-weight: normal;
            text-transform: uppercase;
            margin-top: 3px;
        }

        /* Firma Personalizada */
        .signature-box {
            margin-top: 25px;
            margin-bottom: 15px;
            padding-top: 15px;
            border-top: 1px dashed #ccc;
            font-weight: bold;
            color: #4A0E17;
            font-size: 16px;
            letter-spacing: 2px;
        }

        audio {
            width: 100%;
            margin-top: 10px;
        }

        /* =======================================================
           📱 ADAPTACIÓN PARA CELULARES (PANTALLAS DISPOSITIVOS MÓVILES)
           ======================================================= */
        @media (max-width: 768px) {
            body {
                padding: 10px;
                display: block; /* Permite scroll natural hacia abajo */
            }

            /* Los videos se fusionan ocupando toda la pantalla de fondo */
            .bg-video-side {
                width: 100vw;
                height: 100vh;
                filter: blur(5px) brightness(0.4);
            }
            .video-right { display: none; } /* Ocultamos uno para ahorrar datos y batería en celular */

            /* Traemos la tarjeta al flujo normal del scroll */
            .card {
                max-width: 100%;
                margin: 10px auto 20px auto;
            }

            /* Las letras dejan de estar flotando fijas y se vuelven secciones scrolleables abajo de la carta */
            .lyrics-container {
                position: relative;
                top: 0;
                transform: none;
                width: 100%;
                max-width: 450px;
                margin: 25px auto;
                padding: 15px;
                background: rgba(0, 0, 0, 0.4); /* Fondo sutil para leer perfecto en la calle */
                border-radius: 15px;
                box-sizing: border-box;
            }

            /* Animación táctil suave en móvil */
            .lyrics-container:hover {
                transform: translateY(-5px);
            }

            .lyrics-left { left: 0; }
            .lyrics-right { right: 0; }

            .en { font-size: 16px; }
            .es { font-size: 13px; margin-bottom: 10px; }
            
            .gallery-item { height: 120px; }
            .zoom-active { transform: scale(1.4); } /* Zoom controlado para pantallas pequeñas */
        }
    </style>
</head>
<body>

    <!-- VIDEOS GRANDES DE FONDO -->
    <video class="bg-video-side video-left" autoplay loop muted playsinline>
        <source src="video1.mp4" type="video/mp4">
    </video>
    <video class="bg-video-side video-right" autoplay loop muted playsinline>
        <source src="video2.mp4" type="video/mp4">
    </video>

    <!-- Pantalla de Bienvenida interactiva -->
    <div id="welcome-screen">
        <h2 style="color: white; margin-bottom: 20px; font-weight: normal; text-align: center; padding: 0 20px;">Hola, mi renegona... ❤️</h2>
        <button class="enter-btn" onclick="startSurprise()">Abrir con amor ❤️</button>
    </div>

    <!-- Caja blanca de la sorpresa (Carta central) -->
    <div class="card" id="main-card">
        <h1>❤️ Hola amor ❤️</h1>
        <div class="subtitle">Preparé esta pequeña sorpresa para ti, mi renegoncita. Gracias por cada momento a tu lado.</div>

        <!-- GALERÍA CENTRAL -->
        <div class="gallery-grid" id="main-gallery">
            <img src="foto1.jpg" alt="Foto 1" class="gallery-item">
            <img src="foto2.jpg" alt="Foto 2" class="gallery-item">
            
            <video class="gallery-item" autoplay loop muted playsinline>
                <source src="video1.mp4" type="video/mp4">
            </video>

            <img src="foto3.jpg" alt="Foto 3" class="gallery-item">
            <img src="foto4.jpg" alt="Foto 4" class="gallery-item">
            
            <video class="gallery-item" autoplay loop muted playsinline>
                <source src="video2.mp4" type="video/mp4">
            </video>

            <img src="foto5.jpg" alt="Foto 5" class="gallery-item">
            <img src="foto6.jpg" alt="Foto 6" class="gallery-item">
            <img src="foto7.jpg" alt="Foto 7" class="gallery-item">
            <img src="foto8.jpg" alt="Foto 8" class="gallery-item">
        </div>

        <!-- Mensaje -->
        <div class="message-box">
            💌 Te conocí pensando que no nos teníamos mucha fe... Que peleábamos, y sí, peleamos mucho. Pero aun así, cuando decías que no duraríamos ni 3 meses, ¡míranos ahora todo este tiempo! Me encantaría que me dijeras de nuevo que solo duraremos 3 meses para que hagamos lo contrario. Te amo.
        </div>

        <!-- Contador Automático -->
        <div class="counter-title">✨ El tiempo que llevamos demostrando lo contrario:</div>
        <div id="timer">
            <div class="time-box"><div id="days">00</div><span>Días</span></div>
            <div class="time-box"><div id="hours">00</div><span>Horas</span></div>
            <div class="time-box"><div id="minutes">00</div><span>Min</span></div>
            <div class="time-box"><div id="seconds">00</div><span>Seg</span></div>
        </div>

        <!-- Firma Fija Base -->
        <div class="signature-box">
            ✒️ SAENZ ARIAS
        </div>

        <!-- Música de fondo -->
        <div style="font-size: 14px; color: #555; margin-bottom: 5px;">🎵 Nuestra canción</div>
        <audio id="bg-music" controls loop>
            <source src="cancion.mp3" type="audio/mp3">
            Tu navegador no soporta este audio.
        </audio>
    </div>

    <!-- LETRAS PARTE 1 (Abajo en celular, a la izq en PC) -->
    <div class="lyrics-container lyrics-left">
        <p class="en">You're such a masterpiece</p>
        <p class="es">Eres una obra maestra</p>

        <p class="en">That's something we should celebrate</p>
        <p class="es">Eso es algo que deberíamos celebrar</p>

        <p class="en">Tell me you'll never leave</p>
        <p class="es">Dime que nunca te irás</p>

        <p class="en">'Cause I've been thinkin' everyday</p>
        <p class="es">Porque he estado pensando todos los días</p>

        <p class="en">Ooh-wee, you're the highlight, no doubt</p>
        <p class="es">Oh, eres el punto culminante, sin duda</p>

        <p class="en">Touch me in the moonlight, I’m down</p>
        <p class="es">Tócame a la luz de la luna, estoy listo</p>
    </div>

    <!-- LETRAS PARTE 2 (Más abajo en celular, a la der en PC) -->
    <div class="lyrics-container lyrics-right">
        <p class="en">Wake me with your lips on my mouth</p>
        <p class="es">Despiértame con tus labios en mi boca</p>

        <p class="en">You got me loving the taste</p>
        <p class="es">Me encanta el sabor que me das</p>

        <p class="en">Any time I'm on the road</p>
        <p class="es">Cada vez que estoy en la carretera</p>

        <p class="en">Just tell me where to go</p>
        <p class="es">Solo dime a dónde ir</p>

        <p class="en">I got dinner on the plate, it's gonna have to wait</p>
        <p class="es">Tengo la cena en el plato, tendrá que esperar</p>

        <p class="en">'Cause I'm going straight for my dessert</p>
        <p class="es">Porque voy directo a mi postre</p>
    </div>

    <script>
        // Reloj automático (06/07/2025)
        const startDate = new Date(2025, 6, 6, 0, 0, 0); 

        function updateTimer() {
            const now = new Date();
            const diff = now - startDate;

            const days = Math.floor(diff / (1000 * 60 * 60 * 24));
            const hours = Math.floor((diff % (1000 * 60 * 60 * 24)) / (1000 * 60 * 60));
            const minutes = Math.floor((diff % (1000 * 60 * 60)) / (1000 * 60));
            const seconds = Math.floor((diff % (1000 * 60)) / 1000);

            document.getElementById('days').innerText = days < 10 ? '0' + days : days;
            document.getElementById('hours').innerText = hours < 10 ? '0' + hours : hours;
            document.getElementById('minutes').innerText = minutes < 10 ? '0' + minutes : minutes;
            document.getElementById('seconds').innerText = seconds < 10 ? '0' + seconds : seconds;
        }
        setInterval(updateTimer, 1000);
        updateTimer();

        // --- FUNCIÓN ACTIVADORA ---
        function startSurprise() {
            const music = document.getElementById('bg-music');
            music.play().catch(error => console.log("Audio play error:", error));
            
            const welcome = document.getElementById('welcome-screen');
            welcome.style.opacity = '0';
            setTimeout(() => { welcome.remove(); }, 800);
            
            document.getElementById('main-card').classList.add('show');
            
            setInterval(startSequentialZoom, 2800);
            startSequentialZoom();
        }

        // --- SISTEMA DE ZOOM SECUENCIAL ---
        let currentZoomIndex = 0;
        const items = document.querySelectorAll('.gallery-item');

        function startSequentialZoom() {
            items.forEach(item => item.classList.remove('zoom-active'));
            if(items[currentZoomIndex]) {
                items[currentZoomIndex].classList.add('zoom-active');
                currentZoomIndex = (currentZoomIndex + 1) % items.length;
            }
        }
    </script>
</body>
</html>
