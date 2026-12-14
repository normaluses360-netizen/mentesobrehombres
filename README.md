<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Mente Sobre Hombres — Descarga Directa del Libro Completo</title>
    <link href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css" rel="stylesheet">
    <style>
        :root {
            --bg-dark: #07150F;
            --bg-card: #0D241B;
            --bg-card-light: #123326;
            --primary: #1E6B4A;
            --primary-glow: #28A766;
            --gold: #D4AF37;
            --gold-light: #F2D57D;
            --text-light: #F4F7F2;
            --text-muted: #9EB0A3;
            --border: rgba(212, 175, 55, 0.18);
        }

        * {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
            scroll-behavior: smooth;
        }

        body {
            background-color: var(--bg-dark);
            color: var(--text-light);
            font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Helvetica, Arial, sans-serif;
            line-height: 1.6;
        }

        .container {
            max-width: 1140px;
            margin: 0 auto;
            padding: 0 24px;
        }

        header {
            position: sticky;
            top: 0;
            z-index: 100;
            background-color: rgba(7, 21, 15, 0.95);
            backdrop-filter: blur(10px);
            border-bottom: 1px solid var(--border);
            padding: 18px 0;
        }

        .nav-wrapper {
            display: flex;
            justify-content: space-between;
            align-items: center;
        }

        .logo {
            font-weight: 800;
            font-size: 1.25rem;
            letter-spacing: 1.5px;
            color: var(--text-light);
            display: flex;
            align-items: center;
            gap: 10px;
            text-transform: uppercase;
        }

        .logo span {
            color: var(--gold);
        }

        .logo i {
            color: var(--gold);
        }

        nav {
            display: flex;
            gap: 28px;
            align-items: center;
        }

        nav a {
            color: var(--text-muted);
            text-decoration: none;
            font-size: 0.9rem;
            font-weight: 500;
            transition: color 0.2s ease;
        }

        nav a:hover {
            color: var(--gold);
        }

        .btn-nav {
            background: var(--primary);
            color: var(--text-light);
            border: 1px solid var(--gold);
            padding: 10px 20px;
            font-size: 0.85rem;
            font-weight: 700;
            border-radius: 4px;
            text-decoration: none;
            text-transform: uppercase;
            letter-spacing: 0.5px;
            transition: all 0.2s ease;
        }

        .btn-nav:hover {
            background: var(--primary-glow);
            box-shadow: 0 0 15px rgba(40, 167, 102, 0.3);
        }

        .hero {
            padding: 80px 0 100px 0;
            border-bottom: 1px solid var(--border);
            background: radial-gradient(circle at 80% 20%, rgba(30, 107, 74, 0.15) 0%, rgba(7, 21, 15, 0) 60%);
        }

        .hero-grid {
            display: grid;
            grid-template-columns: 1.1fr 0.9fr;
            gap: 60px;
            align-items: center;
        }

        @media (max-width: 900px) {
            .hero-grid {
                grid-template-columns: 1fr;
                gap: 40px;
                text-align: center;
            }
            .hero-right {
                order: -1;
            }
            .trust-badges {
                justify-content: center;
            }
            .hero-ctas {
                flex-direction: column;
                align-items: center;
            }
        }

        .tag {
            display: inline-flex;
            align-items: center;
            gap: 8px;
            border: 1px solid rgba(212, 175, 55, 0.4);
            color: var(--gold);
            font-size: 0.75rem;
            font-weight: 700;
            letter-spacing: 1.5px;
            text-transform: uppercase;
            padding: 6px 14px;
            border-radius: 30px;
            margin-bottom: 24px;
            background: rgba(212, 175, 55, 0.05);
        }

        h1 {
            font-size: 3.2rem;
            line-height: 1.15;
            font-weight: 900;
            margin-bottom: 20px;
            letter-spacing: -0.5px;
        }

        h1 span {
            color: var(--gold);
            display: block;
        }

        .hero-desc {
            font-size: 1.15rem;
            color: var(--text-muted);
            margin-bottom: 32px;
            line-height: 1.6;
        }

        .trust-badges {
            display: flex;
            gap: 20px;
            margin-bottom: 36px;
            font-size: 0.85rem;
            color: var(--text-light);
            flex-wrap: wrap;
        }

        .trust-badges span {
            display: flex;
            align-items: center;
            gap: 8px;
        }

        .trust-badges i {
            color: var(--gold);
        }

        .hero-ctas {
            display: flex;
            gap: 16px;
            margin-bottom: 40px;
        }

        .btn-primary {
            background: var(--primary);
            color: var(--text-light);
            border: 1px solid var(--gold);
            padding: 16px 32px;
            font-size: 1.05rem;
            font-weight: 700;
            border-radius: 6px;
            text-decoration: none;
            text-align: center;
            display: inline-flex;
            align-items: center;
            gap: 12px;
            transition: all 0.2s ease;
            box-shadow: 0 4px 20px rgba(30, 107, 74, 0.3);
        }

        .btn-primary:hover {
            background: var(--primary-glow);
            transform: translateY(-2px);
            box-shadow: 0 6px 24px rgba(40, 167, 102, 0.4);
        }

        .book-showcase {
            position: relative;
            display: flex;
            justify-content: center;
            align-items: center;
        }

        .book-mockup {
            background: linear-gradient(135deg, #153D2F 0%, #0B1F17 100%);
            border: 2px solid var(--gold);
            border-radius: 8px 24px 24px 8px;
            padding: 30px;
            width: 280px;
            height: 400px;
            display: flex;
            flex-direction: column;
            justify-content: space-between;
            box-shadow: 20px 20px 50px rgba(0,0,0,0.6), inset -5px 0 15px rgba(0,0,0,0.4);
            border-left: 8px solid #07150F;
            position: relative;
        }

        .book-mockup::after {
            content: '';
            position: absolute;
            left: 5px;
            top: 0;
            bottom: 0;
            width: 3px;
            background: rgba(212, 175, 55, 0.3);
        }

        .book-top {
            text-align: center;
        }

        .book-title {
            font-family: 'Georgia', serif;
            font-size: 2.2rem;
            font-weight: 700;
            color: var(--gold);
            line-height: 1.1;
            margin-bottom: 12px;
            text-transform: uppercase;
            letter-spacing: 1px;
        }

        .book-subtitle {
            font-size: 0.75rem;
            color: var(--text-light);
            text-transform: uppercase;
            letter-spacing: 1.5px;
            border-top: 1px solid rgba(212, 175, 55, 0.3);
            border-bottom: 1px solid rgba(212, 175, 55, 0.3);
            padding: 6px 0;
            margin: 15px 0;
        }

        .book-badge {
            font-size: 0.65rem;
            color: var(--gold-light);
            letter-spacing: 1px;
            text-transform: uppercase;
        }

        .book-author {
            text-align: center;
            font-size: 0.8rem;
            letter-spacing: 2px;
            text-transform: uppercase;
            color: var(--gold);
            font-weight: 600;
        }

        .excerpt-section {
            padding: 90px 0;
            background-color: var(--bg-card);
            border-bottom: 1px solid var(--border);
        }

        .section-header {
            text-align: center;
            margin-bottom: 50px;
        }

        .section-header h2 {
            font-size: 2.2rem;
            font-weight: 800;
            margin-bottom: 12px;
        }

        .section-header h2 span {
            color: var(--gold);
        }

        .excerpt-box {
            background-color: var(--bg-dark);
            border: 1px solid var(--border);
            border-radius: 12px;
            padding: 40px;
            max-width: 800px;
            margin: 0 auto;
            position: relative;
        }

        .excerpt-box::before {
            content: '“';
            font-family: 'Georgia', serif;
            font-size: 6rem;
            color: rgba(212, 175, 55, 0.15);
            position: absolute;
            top: 10px;
            left: 24px;
            line-height: 1;
        }

        .excerpt-text {
            font-family: 'Georgia', serif;
            font-size: 1.15rem;
            line-height: 1.75;
            color: #DDE5DF;
            margin-bottom: 24px;
            position: relative;
            z-index: 2;
        }

        .excerpt-btn-wrapper {
            text-align: center;
            margin-top: 30px;
        }

        .practices-section {
            padding: 90px 0;
        }

        .grid-practices {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(320px, 1fr));
            gap: 24px;
            margin-top: 40px;
        }

        .card {
            background-color: var(--bg-card);
            border: 1px solid var(--border);
            border-radius: 8px;
            padding: 28px;
            transition: all 0.2s ease;
        }

        .card:hover {
            transform: translateY(-4px);
            border-color: var(--gold);
            background-color: var(--bg-card-light);
        }

        .card-num {
            font-size: 0.85rem;
            color: var(--gold);
            font-weight: 700;
            letter-spacing: 1px;
            margin-bottom: 10px;
            display: block;
        }

        .card-title {
            font-size: 1.25rem;
            font-weight: 700;
            margin-bottom: 12px;
            color: var(--text-light);
        }

        .card-desc {
            font-size: 0.95rem;
            color: var(--text-muted);
            line-height: 1.5;
        }

        .download-box-section {
            padding: 80px 0;
            text-align: center;
        }

        .download-container {
            background: linear-gradient(135deg, #0A1E15 0%, #113525 100%);
            border: 2px solid var(--gold);
            border-radius: 16px;
            padding: 60px 40px;
            max-width: 850px;
            margin: 0 auto;
            box-shadow: 0 10px 40px rgba(0, 0, 0, 0.4);
        }

        .download-container i.fa-file-pdf {
            font-size: 3.5rem;
            color: var(--gold);
            margin-bottom: 20px;
        }

        .download-container h3 {
            font-size: 2rem;
            margin-bottom: 12px;
            color: var(--text-light);
        }

        .download-container p {
            font-size: 1.05rem;
            color: var(--text-muted);
            max-width: 550px;
            margin: 0 auto 30px auto;
            line-height: 1.5;
        }

        .faq-section {
            padding: 90px 0;
            background-color: var(--bg-card);
            border-top: 1px solid var(--border);
            border-bottom: 1px solid var(--border);
        }

        .faq-grid {
            max-width: 800px;
            margin: 40px auto 0 auto;
            display: flex;
            flex-direction: column;
            gap: 20px;
        }

        .faq-item {
            border: 1px solid var(--border);
            border-radius: 8px;
            background-color: var(--bg-dark);
            padding: 24px;
        }

        .faq-q {
            font-size: 1.1rem;
            font-weight: 700;
            margin-bottom: 10px;
            color: var(--gold);
        }

        .faq-a {
            color: var(--text-muted);
            font-size: 0.95rem;
            line-height: 1.5;
        }

        footer {
            padding: 50px 0;
            background-color: var(--bg-dark);
            text-align: center;
            border-top: 1px solid var(--border);
            color: var(--text-muted);
            font-size: 0.85rem;
        }

        footer p {
            margin-bottom: 14px;
        }

        footer a {
            color: var(--gold);
            text-decoration: none;
            margin: 0 10px;
        }
    </style>
</head>
<body>

    <header>
        <div class="container nav-wrapper">
            <div class="logo">
                <i class="fa-solid fa-shield-halved"></i>
                MENTE SOBRE <span>HOMBRES</span>
            </div>
            <nav>
                <a href="#libro">El Libro</a>
                <a href="#extracto">Leer Capítulo</a>
                <a href="#practicas">Las 10 Prácticas</a>
                <a href="#descargar" class="btn-nav"><i class="fa-solid fa-download"></i> Descargar PDF</a>
            </nav>
        </div>
    </header>

    <section class="hero" id="libro">
        <div class="container hero-grid">
            <div class="hero-left">
                <span class="tag"><i class="fa-solid fa-star"></i> Descarga Directa y Gratuita — Libro Completo</span>
                <h1>LO QUE REALMENTE<br>IMPLICA SER <span>HOMBRE HOY.</span></h1>
                <p class="hero-desc">
                    10 prácticas esenciales. Sin humo. Sin falsas promesas. Accede al libro completo en formato PDF con todos los capítulos sobre psicología, disciplina, relaciones y fortaleza mental.
                </p>

                <div class="trust-badges">
                    <span><i class="fa-solid fa-file-pdf"></i> Archivo PDF Completo</span>
                    <span><i class="fa-solid fa-circle-check"></i> Descarga Directa Sin Registro</span>
                    <span><i class="fa-solid fa-clock"></i> Acceso Inmediato</span>
                </div>

                <div class="hero-ctas">
                    <a href="libro.pdf" download="Mente_Sobre_Hombres_Completo.pdf" class="btn-primary">
                        <i class="fa-solid fa-download"></i> DESCARGAR PDF COMPLETO (GRATIS)
                    </a>
                </div>
            </div>

            <div class="hero-right book-showcase">
                <div class="book-mockup">
                    <div class="book-top">
                        <div class="book-badge">Edición Completa</div>
                        <div class="book-title">MENTE<br>SOBRE<br>HOMBRES</div>
                        <div class="book-subtitle">Lo que realmente implica ser hombre hoy</div>
                    </div>
                    <div class="book-author">10 PRÁCTICAS · LIBRO COMPLETO</div>
                </div>
            </div>
        </div>
    </section>

    <section class="excerpt-section" id="extracto">
        <div class="container">
            <div class="section-header">
                <h2>Un fragmento del <span>Capítulo 1:</span></h2>
            </div>
            <div class="excerpt-box">
                <p class="excerpt-text">
                    "La mayoría de los consejos modernos te dicen que 'trabajes hasta reventar' o que 'visualices tu éxito'. Ambas cosas son trampas. Trabajar sin disciplina emocional lleva al agotamiento; visualizar sin actuar genera resentimiento. La verdad es mucho más silenciosa: la fuerza de un hombre no se mide por cuánto ruido hace, sino por lo poco que puede ser sacudido por lo que escapa a su control..."
                </p>
                <div class="excerpt-btn-wrapper">
                    <a href="libro.pdf" download="Mente_Sobre_Hombres_Completo.pdf" class="btn-primary">
                        <i class="fa-solid fa-download"></i> DESCARGAR LIBRO COMPLETO PARA LEER
                    </a>
                </div>
            </div>
        </div>
    </section>

    <section class="practices-section" id="practicas">
        <div class="container">
            <div class="section-header">
                <h2>Los 10 Capítulos Incluidos en el PDF</h2>
            </div>
            <div class="grid-practices">
                <div class="card">
                    <span class="card-num">CAPÍTULO 01</span>
                    <h3 class="card-title">El Reinicio de la Disciplina</h3>
                    <p class="card-desc">Por qué esperar a "estar motivado" te mantiene estancado y cómo actuar sin depender de tus emociones.</p>
                </div>
                <div class="card">
                    <span class="card-num">CAPÍTULO 02</span>
                    <h3 class="card-title">Independencia Psicológica</h3>
                    <p class="card-desc">Cómo romper la adicción a la validación externa y construir respeto propio inquebrantable.</p>
                </div>
                <div class="card">
                    <span class="card-num">CAPÍTULO 03</span>
                    <h3 class="card-title">Dinámicas de Relaciones</h3>
                    <p class="card-desc">Límites, respeto y por qué perseguir la atención de otros nunca funciona.</p>
                </div>
                <div class="card">
                    <span class="card-num">CAPÍTULO 04</span>
                    <h3 class="card-title">Economía del Enfoque</h3>
                    <p class="card-desc">Cómo proteger tu atención en un mundo diseñado para distraerte y debilitarte.</p>
                </div>
                <div class="card">
                    <span class="card-num">CAPÍTULO 05</span>
                    <h3 class="card-title">Resiliencia Silenciosa</h3>
                    <p class="card-desc">Afrontar la crisis, el fracaso y el aislamiento sin quebrarte ni victimizarte.</p>
                </div>
                <div class="card">
                    <span class="card-num">CAPÍTULO 06</span>
                    <h3 class="card-title">Estoicismo Financiero</h3>
                    <p class="card-desc">Entender el dinero como libertad y estabilidad, no como herramienta de estatus.</p>
                </div>
                <div class="card">
                    <span class="card-num">CAPÍTULO 07</span>
                    <h3 class="card-title">Dominio Emocional</h3>
                    <p class="card-desc">Navegar la ira, el estrés y la incertidumbre diaria con claridad y calma.</p>
                </div>
                <div class="card">
                    <span class="card-num">CAPÍTULO 08</span>
                    <h3 class="card-title">Confianza vs. Fachada</h3>
                    <p class="card-desc">Por qué el hombre que más grita suele ser el más débil, y cómo luce la verdadera seguridad.</p>
                </div>
                <div class="card">
                    <span class="card-num">CAPÍTULO 09</span>
                    <h3 class="card-title">El Círculo de Confianza</h3>
                    <p class="card-desc">Cómo construir conexiones masculinas reales y cortar lazos parasitarios a tiempo.</p>
                </div>
                <div class="card">
                    <span class="card-num">CAPÍTULO 10</span>
                    <h3 class="card-title">Propósito en el Caos</h3>
                    <p class="card-desc">Encontrar significado y dirección cuando todas las reglas sociales cambian.</p>
                </div>
            </div>
        </div>
    </section>

    <section class="download-box-section" id="descargar">
        <div class="container">
            <div class="download-container">
                <i class="fa-solid fa-file-pdf"></i>
                <h3>Obtén el Libro Completo Ahora</h3>
                <p>Haz clic abajo para descargar el archivo PDF directamente a tu dispositivo. Sin registros, sin pagos, sin complicaciones.</p>
                <a href="libro.pdf" download="Mente_Sobre_Hombres_Completo.pdf" class="btn-primary" style="font-size: 1.2rem; padding: 20px 45px;">
                    <i class="fa-solid fa-download"></i> DESCARGAR PDF (COMPLETO)
                </a>
            </div>
        </div>
    </section>

    <section class="faq-section">
        <div class="container">
            <div class="section-header">
                <h2>Preguntas Frecuentes</h2>
            </div>
            <div class="faq-grid">
                <div class="faq-item">
                    <div class="faq-q">¿La descarga es totalmente directa?</div>
                    <div class="faq-a">Sí. Al hacer clic en descargar, el archivo PDF se guardará directamente en tu carpeta de descargas de forma inmediata.</div>
                </div>
                <div class="faq-item">
                    <div class="faq-q">¿Qué contiene este archivo?</div>
                    <div class="faq-a">Contiene el libro completo de "Mente Sobre Hombres" con sus 10 capítulos íntegros, listos para leer en cualquier celular, tablet o computadora.</div>
                </div>
            </div>
        </div>
    </section>

    <footer>
        <div class="container">
            <p>&copy; 2026 Mente Sobre Hombres. Todos los derechos reservados.</p>
            <p>
                <a href="#libro">Inicio</a> | 
                <a href="#practicas">Los 10 Capítulos</a> | 
                <a href="#descargar">Descarga Directa</a>
            </p>
        </div>
    </footer>

</body>
</html>
