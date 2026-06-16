# website
web
<!DOCTYPE html>
<html lang="de">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <meta name="google" content="notranslate">
    <title>Document</title>
    <style>
        body {
            margin: 0;
            background-color: #d7dbe0;
            color: #322a2b;
            font-family: Helvetica, Arial, sans-serif;
        }

        .intro {
            max-width: 420px;
            margin: 1.5rem 2rem 2rem 2rem;
            margin-right: auto;
            padding: 1rem 1.25rem;
            background-color: #c7ccd3;
            border-radius: 0.5rem;
            box-shadow: 0 4px 10px rgba(0, 0, 0, 0.08);
            font-size: 0.9rem;
            line-height: 1.5;
            text-align: left;
        }

        .intro h2 {
            margin: 0 0 0.5rem;
            font-size: 0.95rem;
            letter-spacing: 0.04em;
            text-transform: uppercase;
        }

        @media (max-width: 720px) {
            .hero-row {
                flex-direction: column;
            }
            .hero-intro {
                flex: 0 0 auto;
                max-width: 100%;
            }
        }

        h1 {
            font-size: 2rem;
            margin: 0;
            color: #322a2b;
            padding-left: 0.25rem;
        }

        .site-header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding: 1.5rem 1.5rem 0.25rem 2rem;
            background-color: #ffffff;
            position: relative;
            z-index: 10;
        }

        .main-nav {
            display: flex;
            gap: 0.75rem;
            font-size: 1rem;
        }

        .main-nav a {
            text-decoration: none;
            color: #322a2b;
            padding: 0.5rem 1.35rem;
            border-radius: 999px;
            background-color: #d7dbe0;
            background-image: linear-gradient(rgba(50, 42, 43, 0.06), rgba(50, 42, 43, 0.06));
            transition: background-color 0.15s ease, color 0.15s ease;
        }

        .main-nav a:hover {
            background-color: #5b5382;
            color: #d7dbe0;
            background-image: none;
        }

        .hero-row {
            position: relative;
            display: flex;
            flex-wrap: wrap;
            align-items: stretch;
            min-height: calc(100vh - 4rem);
            background-color: #ffffff;
        }

        .hero-intro {
            flex: 0 0 320px;
            max-width: 420px;
            padding: 2rem 2rem 2rem 3rem;
            margin-top: -5cm;
            margin-left: 3cm;
            display: flex;
            flex-direction: column;
            justify-content: center;
            background-color: #ffffff;
            z-index: 1;
        }

        .hero-intro .lead {
            margin: 0;
            font-size: 2rem;
            line-height: 1.4;
            text-align: left;
        }

        .intro-outro {
            max-width: 960px;
            margin: 0 auto;
            padding: 2rem 2rem 0;
            font-size: 2rem;
            line-height: 1.4;
            text-align: left;
            color: #322a2b;
            flex-shrink: 0;
        }

        .coop-graphic {
            position: absolute;
            left: 50%;
            transform: translateX(-50%);
            top: 0;
            bottom: 0;
            width: 54%;
            max-width: 720px;
            margin: 0;
            padding: 0;
            min-height: 320px;
            display: flex;
            align-items: center;
            justify-content: center;
            pointer-events: none;
        }

        .coop-graphic-inner {
            margin: 0;
            position: relative;
            width: 100%;
            height: 100%;
            min-height: 280px;
            display: flex;
            justify-content: center;
            align-items: center;
        }

        .coop-graphic-hero-wrap {
            position: relative;
            width: 100%;
            height: 100%;
            max-width: 100%;
            margin: 0 auto;
            display: flex;
            align-items: center;
            justify-content: center;
        }

        .coop-graphic img {
            display: block;
            max-width: 100%;
            max-height: 100%;
            width: auto;
            height: auto;
            object-fit: contain;
        }

        /* Scroll-Grafik: drei Schritte, Reihenfolge andersherum, langsam mit Pausen */
        .principle-graphic {
            position: relative;
            height: 380vh;
            margin: 0;
            padding: 0;
            background-color: #ffffff;
        }

        .principle-graphic-pin {
            position: sticky;
            top: 4.5rem;
            display: flex;
            flex-direction: column;
            justify-content: flex-start;
            align-items: center;
            padding-top: 2rem;
            padding-bottom: 2rem;
            min-height: calc(100vh - 5rem);
        }

        .principle-graphic-inner {
            position: relative;
            overflow: hidden;
            width: 100%;
            max-width: 686px;
            margin: 0 auto;
        }

        .principle-graphic-inner .step-img {
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: auto;
            display: block;
            transition: opacity 2.2s ease;
        }

        .principle-graphic-inner .step-img:nth-child(1) {
            position: relative;
        }

        .principle-graphic.scroll-up .principle-graphic-inner {
            margin-bottom: 3rem;
        }
        .principle-graphic.scroll-up .intro-outro {
            margin-top: 2rem;
        }

        .map-title {
            display: inline-flex;
            align-items: center;
            gap: 0.5rem;
            font-size: 0.9rem;
            font-weight: 300;
            letter-spacing: 0.04em;
            margin-top: 2rem;
            margin-bottom: 0.5rem;
        }

        .map-title-wrapper {
            text-align: center;
        }

        .map-title-icon {
            width: 16px;
            height: 16px;
        }

        .map-wrapper {
            margin: 2rem 0;
        }

        .map-frame {
            position: relative;
        }

        .map-frame iframe {
            display: block;
            width: 100%;
            height: 360px;
            border: 0;
            box-shadow: 0 4px 10px rgba(0, 0, 0, 0.15);
        }

        .map-tint {
            position: absolute;
            inset: 0;
            pointer-events: none;
            background: linear-gradient(
                135deg,
                #d7dbe0 0%,
                #ccc5ba 30%,
                #78595f 60%,
                #5b5382 100%
            );
            opacity: 0.45;
        }
    </style>
</head>
<body>
    <header class="site-header">
        <h1>WAS SIND FOODCOOPS?</h1>
        <nav class="main-nav">
            <a href="#was-sind-foodcoops">Was sind Foodcoops</a>
            <a href="#foodcoop-beitreten">Foodcoop beitreten</a>
        </nav>
    </header>

    <section class="hero-row" aria-label="Start und Beschreibung">
        <div class="hero-intro" id="was-sind-foodcoops">
            <p class="lead">
                Foodcoops sind selbstorganisierte Zusammenschlüsse von Konsument:innen,
                die gemeinsam Lebensmittel direkt bei Produzent:innen oder Großhändlern einkaufen.
            </p>
        </div>
        <section class="coop-graphic" aria-label="Startbild Foodcoop">
            <div class="coop-graphic-inner">
                <div class="coop-graphic-hero-wrap">
                    <img
                        src="./assets/foodcoop-werte-mitte.png"
                        alt="Illustration: Unsere Werte und Ziele – Foodcoop."
                        fetchpriority="high"
                    />
                </div>
            </div>
        </section>
    </section>

    <section class="principle-graphic" aria-label="Prinzip einer Foodcoop">
        <div class="principle-graphic-pin">
            <div class="principle-graphic-inner" id="principle-inner">
                <img class="step-img" src="./assets/foodcoop-step1.png" alt="Schritt 1: Haushalte und Mitglieder." data-step="1" />
                <img class="step-img" src="./assets/foodcoop-step2.png" alt="Schritt 2: Sammelbestellung und Produzent:innen." data-step="2" />
                <img class="step-img" src="./assets/foodcoop-step3.png" alt="Schritt 3: Foodcoop-Lager und vollständiger Ablauf." data-step="3" />
            </div>
            <p class="intro-outro">
                Ziel ist eine faire, ökologische und oft kostengünstigere Versorgung mit guten Lebensmitteln
                jenseits des klassischen Supermarktes.
            </p>
        </div>
    </section>

    <div class="map-title-wrapper">
        <h2 class="map-title">
            <svg class="map-title-icon" viewBox="0 0 24 24" aria-hidden="true">
                <circle cx="10" cy="10" r="6" fill="none" stroke="currentColor" stroke-width="1.5" />
                <line x1="14" y1="14" x2="19" y2="19" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" />
            </svg>
            Finde die Foodcoop in deiner Nachbarschaft
        </h2>
    </div>

    <section class="map-wrapper" id="foodcoop-beitreten">
        <div class="map-frame">
            <iframe
                src="https://www.openstreetmap.org/export/embed.html?bbox=8.256%2C47.022%2C8.359%2C47.093&layer=mapnik&marker=47.050%2C8.310"
                loading="lazy"
                title="Karte von Luzern">
            </iframe>
            <div class="map-tint"></div>
        </div>
    </section>

    <script>
        if ('scrollRestoration' in history) history.scrollRestoration = 'manual';
        window.addEventListener('load', function () { window.scrollTo(0, 0); });
        (function () {
            var section = document.querySelector('.principle-graphic');
            var inner = document.getElementById('principle-inner');
            if (!section || !inner) return;
            var stepImages = inner.querySelectorAll('.step-img');
            var maxProgressReached = 0;
            var lastScrollY = window.scrollY || window.pageYOffset;
            var heightWhenDown = '380vh';
            var heightWhenUp = '130vh';
            function updateReveal() {
                var vh = window.innerHeight || document.documentElement.clientHeight;
                var scrollY = window.scrollY || window.pageYOffset;
                var scrollingUp = scrollY < lastScrollY;
                lastScrollY = scrollY;
                if (scrollingUp) {
                    section.style.height = heightWhenUp;
                    section.classList.add('scroll-up');
                } else {
                    section.style.height = heightWhenDown;
                    section.classList.remove('scroll-up');
                }
                var sectionTop = section.offsetTop;
                var sectionHeight = section.offsetHeight;
                if (scrollY < sectionTop - vh * 0.5) {
                    maxProgressReached = 0;
                }
                var scrollStart = sectionTop - vh * 0.08;
                var bufferEndVh = vh * 0.33;
                var scrollRange = Math.max(sectionHeight - bufferEndVh, sectionHeight * 0.6);
                var scrollEnd = sectionTop + scrollRange;
                var scrollProgress = (scrollY - scrollStart) / (scrollEnd - scrollStart);
                scrollProgress = Math.max(0, Math.min(1, scrollProgress));
                var progress;
                if (scrollProgress < 0.11) {
                    progress = (scrollProgress / 0.11) * 0.35;
                } else if (scrollProgress < 0.36) {
                    progress = 0.35 + (scrollProgress - 0.11) / 0.25 * (0.68 - 0.35);
                } else if (scrollProgress < 0.55) {
                    progress = 0.68 + (scrollProgress - 0.36) / 0.19 * (1 - 0.68);
                } else {
                    progress = 1;
                }
                progress = Math.max(0, Math.min(1, progress));
                maxProgressReached = Math.max(maxProgressReached, progress);
                var step = maxProgressReached < 0.35 ? 3 : maxProgressReached < 0.68 ? 2 : 1;
                stepImages.forEach(function (img) {
                    var s = parseInt(img.getAttribute('data-step'), 10);
                    img.style.opacity = s === step ? '1' : '0';
                    img.style.pointerEvents = s === step ? 'auto' : 'none';
                });
            }
            window.addEventListener('scroll', updateReveal, { passive: true });
            window.addEventListener('resize', updateReveal);
            window.addEventListener('load', updateReveal);
            updateReveal();
        })();
    </script>
</body>
</html>
