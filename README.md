<!DOCTYPE html>
<html lang="fr">

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>Campus Rennes - V22 ULTIME</title>
    <!-- Google Fonts: Poppins (Titres) & Inter (Corps) -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link
        href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600&family=Poppins:wght@600;700;800&display=swap"
        rel="stylesheet">

    <meta name="apple-mobile-web-app-capable" content="yes">
    <meta name="apple-mobile-web-app-status-bar-style" content="black-translucent">
    <link rel="apple-touch-icon"
        href="https://upload.wikimedia.org/wikipedia/commons/thumb/3/36/Rennes_1_University_logo.svg/1200px-Rennes_1_University_logo.svg.png">

    <!-- Leaflet CSS -->
    <link rel="stylesheet" href="https://unpkg.com/leaflet@1.9.4/dist/leaflet.css" />
    <script src="https://unpkg.com/leaflet@1.9.4/dist/leaflet.js"></script>

    <!-- FontAwesome -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">

    <style>
        :root {
            /* --- PALETTE "IMPACT" --- */
            --primary-green: #a8d05e;
            /* Écologique */
            --primary-pink: #ef9cd2;
            /* Social */
            --primary-blue: #8cbbf1;
            /* Économique */
            --accent-yellow: #ffcc00;
            /* Focus/Action */

            --bg-app: #f4f6f8;
            /* Gris très clair clean */
            --bg-header: #ffffff;
            --text-main: #1a1a1a;
            /* Noir doux */
            --text-light: #555555;

            --blue-accent: var(--primary-blue);
            /* Mapping pour compatibilité existante */
            --green-accent: var(--primary-green);
            --red-accent: #ff6b6b;
            /* Rouge pastel vif */
            --orange-accent: #ffcc00;
            /* Jaune/Orange pour warnings */

            --card-bg: #ffffff;
            --card-shadow: 0 4px 0 rgba(0, 0, 0, 0.1);
            /* Ombre "Flat" solide */
            --radius-main: 16px;
            --font-title: 'Poppins', sans-serif;
            --font-body: 'Inter', sans-serif;
        }

        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Poppins', sans-serif;
            -webkit-tap-highlight-color: transparent;
        }

        body {
            background-color: var(--bg-app);
            color: var(--text-dark);
            padding-bottom: var(--nav-height);
            overflow-x: hidden;
        }

        /* --- UI GENERALE --- */
        .h-flex {
            display: flex;
            align-items: center;
            justify-content: space-between;
        }

        .card {
            background: white;
            border-radius: 20px;
            padding: 20px;
            margin-bottom: 20px;
            box-shadow: var(--card-shadow);
            transition: transform 0.2s;
        }

        .card:active {
            transform: scale(0.98);
        }

        /* --- HEADER --- */
        /* HEADER IMPACT STYLE */
        header {
            background: var(--bg-header);
            color: var(--text-main);
            padding: 20px 25px;
            border-bottom: 2px solid #eee;
            /* Ligne de séparation propre */
            border-bottom-left-radius: 0;
            /* Reset radius */
            border-bottom-right-radius: 0;
            box-shadow: 0 4px 0 rgba(0, 0, 0, 0.05);
            /* Ombre plate */
            position: relative;
            z-index: 500;
        }

        .header-title-container {
            display: flex;
            align-items: center;
            gap: 15px;
        }

        .logo-univ-container {
            display: flex;
            align-items: center;
            gap: 10px;
        }

        .univ-icon-header {
            height: 35px;
            width: auto;
            object-fit: contain;
            filter: drop-shadow(0 2px 4px rgba(0, 0, 0, 0.1));
        }

        /* Hub Services Distinction */
        .hub-link {
            color: var(--primary-blue);
            font-weight: 700;
            background: white;
            padding: 4px 12px;
            border-radius: 20px;
            border: 2px solid var(--primary-blue);
            box-shadow: 0 4px 10px rgba(0, 0, 0, 0.1);
            transition: transform 0.2s;
            display: inline-block;
        }

        .hub-link:active {
            transform: scale(0.95);
        }

        h1 {
            font-size: 1.6rem;
            font-weight: 800;
            /* Impact */
            margin: 0;
            color: var(--text-main);
            font-family: var(--font-title);
            background: none;
            /* Reset gradient */
            -webkit-background-clip: unset;
            -webkit-text-fill-color: initial;
        }

        .subtitle {
            opacity: 0.8;
            font-size: 0.85rem;
            margin-bottom: 5px;
            color: var(--text-light);
            font-family: var(--font-body);
        }

        /* NOTIFICATIONS */
        .notif-btn {
            position: relative;
            cursor: pointer;
        }

        .notif-badge {
            position: absolute;
            top: -2px;
            right: -2px;
            width: 10px;
            height: 10px;
            background: var(--red-accent);
            border-radius: 50%;
            border: 2px solid white;
        }

        .notif-dropdown {
            position: absolute;
            top: 40px;
            right: -10px;
            width: 320px;
            background: white;
            color: var(--text-dark);
            border-radius: 15px;
            box-shadow: 0 10px 40px rgba(0, 0, 0, 0.3);
            padding: 15px;
            display: none;
            flex-direction: column;
            gap: 10px;
            z-index: 9999;
            border: 1px solid #eee;
            animation: fadeInDown 0.2s ease;
        }

        @keyframes fadeInDown {
            from {
                opacity: 0;
                transform: translateY(-10px);
            }

            to {
                opacity: 1;
                transform: translateY(0);
            }
        }

        .notif-item {
            display: flex;
            align-items: flex-start;
            gap: 10px;
            padding-bottom: 10px;
            border-bottom: 1px solid #eee;
        }

        .notif-item:last-child {
            border-bottom: none;
        }

        .notif-icon {
            width: 35px;
            height: 35px;
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            color: white;
            flex-shrink: 0;
            font-size: 0.9rem;
        }

        .notif-content h4 {
            font-size: 0.9rem;
            margin: 0;
            font-weight: 600;
        }

        .notif-content p {
            font-size: 0.8rem;
            color: #666;
            margin: 2px 0 0 0;
        }

        .notif-time {
            font-size: 0.7rem;
            color: #aaa;
            display: block;
            margin-top: 2px;
        }

        /* TABS CONTENT */
        .tab-content {
            display: none;
            padding: 25px;
            animation: slideUp 0.4s ease-out;
        }

        .tab-content.active {
            display: block;
        }

        @keyframes slideUp {
            from {
                opacity: 0;
                transform: translateY(20px);
            }

            to {
                opacity: 1;
                transform: translateY(0);
            }
        }

        /* --- ACCUEIL --- */
        .section-title-home {
            font-size: 1.1rem;
            color: var(--text-dark);
            margin-bottom: 15px;
            font-weight: 700;
        }

        .mt-section {
            margin-top: 30px;
        }

        .alerts-scroll {
            display: flex;
            gap: 15px;
            overflow-x: auto;
            padding-bottom: 5px;
            margin-right: -25px;
            padding-right: 25px;
            scrollbar-width: none;
            margin-bottom: 20px;
        }

        .alerts-scroll::-webkit-scrollbar {
            display: none;
        }

        .alert-card {
            min-width: 280px;
            padding: 15px;
            border-radius: 20px;
            color: white;
            display: flex;
            align-items: center;
            gap: 15px;
            box-shadow: var(--card-shadow);
            flex-shrink: 0;
        }

        .horizontal-scroll {
            display: flex;
            overflow-x: auto;
            gap: 15px;
            padding: 10px 20px 25px 20px;
            scrollbar-width: none;
        }

        .horizontal-scroll::-webkit-scrollbar {
            display: none;
        }

        .event-card {
            min-width: 260px;
            height: 180px;
            /* Un peu plus haut pour l'image */
            border-radius: var(--radius-main);
            position: relative;
            overflow: hidden;
            box-shadow: var(--card-shadow);
            border: none;
            /* Pas de bordure par défaut ici */
            background: #fff;
        }

        .event-card img {
            width: 100%;
            height: 100%;
            object-fit: cover;
            transition: transform 0.3s;
        }

        .event-card:hover img {
            transform: scale(1.05);
            /* Zoom doux */
        }

        .event-overlay {
            position: absolute;
            bottom: 0;
            left: 0;
            width: 100%;
            padding: 10px 15px;
            /* Padding réduit */
            background: rgba(255, 255, 255, 0.95);
            backdrop-filter: none;
            border-top: 3px solid var(--primary-pink);
            max-height: 70px;
            /* Hauteur limitée pour laisser voir l'image */
            display: flex;
            flex-direction: column;
            justify-content: center;
        }

        .tag {
            position: absolute;
            /* Tag flottant sur l'image */
            top: -30px;
            left: 15px;
            display: inline-block;
            padding: 4px 10px;
            border-radius: 20px;
            font-size: 0.7rem;
            font-weight: 700;
            text-transform: uppercase;
            color: white;
            box-shadow: 0 2px 4px rgba(0, 0, 0, 0.2);
        }

        .tag-culture {
            background: var(--primary-pink);
        }

        .tag-pro {
            background: var(--primary-blue);
        }

        .tag-eco {
            background: var(--primary-green);
        }

        .event-overlay h4 {
            margin: 0;
            font-size: 0.95rem;
            color: var(--text-main);
            font-family: var(--font-title);
            white-space: nowrap;
            overflow: hidden;
            text-overflow: ellipsis;
        }

        .event-overlay span {
            font-size: 0.75rem;
            color: var(--text-light);
            white-space: nowrap;
            overflow: hidden;
            text-overflow: ellipsis;
        }

        .tag-asso {
            background: #e1b12c;
        }

        /* OFFRES PARTENAIRES */
        .deal-item {
            display: flex;
            align-items: center;
            gap: 15px;
            background: white;
            padding: 15px;
            border-radius: 15px;
            margin-bottom: 15px;
            box-shadow: var(--card-shadow);
            cursor: pointer;
            position: relative;
        }

        .deal-icon {
            width: 50px;
            height: 50px;
            border-radius: 12px;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 1.5rem;
            flex-shrink: 0;
            overflow: hidden;
            background: #eee;
        }

        .deal-icon img {
            width: 100%;
            height: 100%;
            object-fit: cover;
        }

        .deal-info h4 {
            font-size: 1rem;
            margin-bottom: 2px;
        }

        .deal-info p {
            font-size: 0.8rem;
            color: var(--text-light);
        }

        .deal-price {
            font-weight: bold;
            color: var(--green-accent);
        }

        .partner-badge {
            position: absolute;
            top: -8px;
            right: 10px;
            color: white;
            font-size: 0.6rem;
            padding: 3px 8px;
            border-radius: 10px;
            text-transform: uppercase;
            font-weight: bold;
            box-shadow: 0 2px 5px rgba(0, 0, 0, 0.1);
        }

        .badge-platform {
            background: #006a66;
        }

        .badge-direct {
            background: var(--text-dark);
        }

        /* --- CARTE V23 --- */
        .leaflet-control-attribution {
            display: none !important;
        }

        #map-container {
            height: 100vh;
            width: 100%;
            position: relative;
            z-index: 1;
        }

        /* Bouton SOS Vivant */
        .map-sos-fixed {
            position: absolute;
            top: 100px;
            right: 15px;
            z-index: 1000;
        }

        .btn-sos-round {
            width: 60px;
            height: 60px;
            background: var(--red-accent);
            color: white;
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 1.8rem;
            box-shadow: 0 4px 20px rgba(255, 59, 48, 0.6);
            animation: heartbeat 1.5s infinite;
            cursor: pointer;
            border: 3px solid rgba(255, 255, 255, 0.5);
        }

        @keyframes heartbeat {
            0% {
                transform: scale(1);
                box-shadow: 0 0 0 0 rgba(255, 59, 48, 0.7);
            }

            70% {
                transform: scale(1.1);
                box-shadow: 0 0 0 15px rgba(255, 59, 48, 0);
            }

            100% {
                transform: scale(1);
                box-shadow: 0 0 0 0 rgba(255, 59, 48, 0);
            }
        }

        /* Filtres Chips */
        .map-filter-bar {
            position: absolute;
            bottom: 90px;
            left: 0;
            width: 100%;
            z-index: 1000;
            display: flex;
            gap: 10px;
            overflow-x: auto;
            padding: 10px 15px;
            scrollbar-width: none;
            background: linear-gradient(to top, rgba(255, 255, 255, 0.9) 0%, rgba(255, 255, 255, 0) 100%);
        }

        .map-filter-bar::-webkit-scrollbar {
            display: none;
        }

        .filter-chip {
            background: white;
            padding: 8px 16px;
            border-radius: 20px;
            font-size: 0.85rem;
            font-weight: 600;
            color: var(--text-dark);
            box-shadow: 0 4px 10px rgba(0, 0, 0, 0.15);
            /* Updated in .map-filter-bar section */
            white-space: nowrap;
            cursor: pointer;
            border: 1px solid transparent;
            transition: 0.2s;
            display: flex;
            align-items: center;
            gap: 6px;
        }

        .filter-chip.active {
            background: var(--text-dark);
            color: white;
        }

        .filter-chip[data-type="urgency"].active {
            background: var(--red-accent);
            border-color: var(--red-accent);
        }

        .filter-chip[data-type="covoit"].active {
            background: var(--blabla-blue);
            border-color: var(--blabla-blue);
        }

        .filter-chip[data-type="ecology"].active {
            background: var(--eco-green);
            border-color: var(--eco-green);
        }

        .filter-chip[data-type="culture"].active {
            background: var(--blue-accent);
            border-color: var(--blue-accent);
        }

        /* Pins Personnalisés */
        .custom-pin {
            background: none;
            border: none;
        }

        .pin-inner {
            width: 45px;
            height: 45px;
            background: white;
            border-radius: 50% 50% 50% 0;
            transform: rotate(-45deg);
            display: flex;
            align-items: center;
            justify-content: center;
            box-shadow: 0 3px 10px rgba(0, 0, 0, 0.3);
            margin: -22px 0 0 -22px;
            border: 2px solid white;
        }

        .pin-content-rotate {
            transform: rotate(45deg);
            display: flex;
            align-items: center;
            justify-content: center;
            width: 100%;
            height: 100%;
        }

        .pin-logo-img {
            width: 28px;
            height: 28px;
            object-fit: contain;
            border-radius: 50%;
        }

        .pin-red .pin-inner {
            background: var(--red-accent);
            color: white;
        }

        .pin-blue .pin-inner {
            background: var(--blue-accent);
            color: white;
        }

        .pin-green .pin-inner {
            background: var(--eco-green);
            color: white;
        }

        .pin-covoit .pin-inner {
            background: var(--blabla-blue);
            color: white;
        }

        /* Petits Pins (Tri/Compost) */
        .pin-small .pin-inner {
            width: 25px;
            height: 25px;
            margin: -12px 0 0 -12px;
        }

        .pin-small .pin-content-rotate i {
            font-size: 0.8rem;
        }

        /* --- HUB SERVICES --- */
        .services-grid {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 20px;
            padding: 25px;
        }

        .service-tile {
            padding: 25px;
            border-radius: 25px;
            background: var(--surface);
            color: var(--text-main);
            text-align: center;
            box-shadow: var(--card-shadow);
            cursor: pointer;
            position: relative;
            overflow: hidden;
            border: 1px solid var(--border);
            transition: transform 0.2s ease, box-shadow 0.2s ease;
        }

        .service-tile:hover {
            transform: translateY(-5px);
            box-shadow: 0 8px 20px rgba(0, 0, 0, 0.1);
        }

        .service-tile i {
            font-size: 2.5rem;
            margin-bottom: 15px;
            display: block;
            color: var(--blue-accent);
            /* Branded color for icons */
        }

        /* Gradient classes removed/overridden for standard card look */
        .tile-booking,
        .tile-tutorat,
        .tile-demarches,
        .tile-covoit {
            background: var(--surface);
        }

        /* --- MANGER --- */
        .izly-banner {
            background: white;
            border-radius: 20px;
            padding: 20px;
            text-align: center;
            box-shadow: var(--card-shadow);
            margin-bottom: 20px;
            position: relative;
            overflow: hidden;
        }

        .izly-header {
            display: flex;
            justify-content: center;
            align-items: center;
            margin-bottom: 15px;
            gap: 10px;
        }

        .crous-logo {
            height: 35px;
        }

        /* NOUVEAU DESIGN IZLY */
        .izly-card-live {
            background: white;
            border-radius: 20px;
            padding: 20px;
            box-shadow: var(--card-shadow);
            margin-bottom: 25px;
            position: relative;
            overflow: hidden;
            border: 1px solid rgba(0, 0, 0, 0.05);
        }

        .izly-top {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 20px;
        }

        .izly-logo-new {
            height: 40px;
            object-fit: contain;
        }

        .izly-balance {
            text-align: right;
        }

        .izly-balance span {
            display: block;
            font-size: 0.8rem;
            color: var(--text-light);
            text-transform: uppercase;
            letter-spacing: 1px;
        }

        .izly-balance strong {
            display: block;
            font-size: 1.8rem;
            background: linear-gradient(90deg, #d32f2f, #b71c1c);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
        }

        .izly-actions {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 15px;
        }

        .btn-izly-recharge {
            background: linear-gradient(90deg, #d32f2f, #b71c1c);
            color: white;
            border: none;
            padding: 12px;
            border-radius: 15px;
            font-weight: 600;
            cursor: pointer;
            box-shadow: 0 4px 10px rgba(211, 47, 47, 0.3);
            display: flex;
            align-items: center;
            justify-content: center;
            gap: 8px;
        }

        .btn-izly-qr {
            background: #f0f2f5;
            color: var(--text-dark);
            border: none;
            padding: 12px;
            border-radius: 15px;
            font-weight: 600;
            cursor: pointer;
            display: flex;
            align-items: center;
            justify-content: center;
            gap: 8px;
        }

        .ru-image {
            width: 100%;
            height: 140px;
            object-fit: cover;
        }

        .btn-izly {
            background: linear-gradient(90deg, #d32f2f, #b71c1c);
            color: white;
            padding: 12px 25px;
            border-radius: 30px;
            border: none;
            font-weight: bold;
            font-size: 1rem;
            cursor: pointer;
            display: flex;
            align-items: center;
            justify-content: center;
            gap: 10px;
            width: 100%;
            box-shadow: 0 4px 10px rgba(183, 28, 28, 0.3);
        }

        .ru-card {
            background: white;
            border-radius: 20px;
            overflow: hidden;
            margin-bottom: 15px;
            box-shadow: var(--card-shadow);
        }

        .ru-header {
            padding: 15px;
            border-bottom: 1px solid #f0f0f0;
            display: flex;
            justify-content: space-between;
            align-items: center;
        }

        .ru-body {
            padding: 15px;
        }

        .ru-menu {
            font-size: 0.9rem;
            color: #555;
            margin-bottom: 10px;
        }

        .affluence-bar {
            height: 6px;
            background: #eee;
            border-radius: 10px;
            margin: 8px 0;
            overflow: hidden;
        }

        .affluence-fill {
            height: 100%;
            border-radius: 10px;
            transition: width 0.5s;
        }

        .btn-check-in {
            background: #f0f2f5;
            color: var(--blue-accent);
            border: none;
            padding: 5px 10px;
            border-radius: 15px;
            font-size: 0.75rem;
            font-weight: 600;
            cursor: pointer;
        }

        .local-partner-item {
            display: flex;
            align-items: center;
            gap: 15px;
            padding: 15px;
            background: white;
            border-radius: 15px;
            margin-bottom: 10px;
            box-shadow: var(--card-shadow);
            border-left: 4px solid var(--orange-accent);
            cursor: pointer;
        }

        /* --- PROFIL (SHINY) --- */
        .student-card-container {
            perspective: 1000px;
            width: 100%;
            max-width: 350px;
            margin: 20px auto;
        }

        .student-card {
            width: 100%;
            height: 200px;
            background: linear-gradient(135deg, #007adf, #00ecbc);
            border-radius: 20px;
            padding: 20px;
            color: white;
            position: relative;
            overflow: hidden;
            box-shadow: 0 15px 35px rgba(0, 122, 223, 0.3);
            transition: transform 0.1s ease;
            transform-style: preserve-3d;
            animation: floatCard 6s ease-in-out infinite;
        }

        @keyframes floatCard {

            0%,
            100% {
                transform: translateY(0) rotateX(0);
            }

            50% {
                transform: translateY(-10px) rotateX(2deg);
            }
        }

        .student-card::before {
            content: '';
            position: absolute;
            top: -50%;
            left: -50%;
            width: 200%;
            height: 200%;
            background: linear-gradient(45deg, transparent, rgba(255, 255, 255, 0.3), transparent);
            transform: rotate(45deg);
            animation: shine 4s infinite linear;
            pointer-events: none;
        }

        @keyframes shine {
            0% {
                transform: translateX(-200%) rotate(45deg);
            }

            100% {
                transform: translateX(200%) rotate(45deg);
            }
        }

        .card-content {
            position: relative;
            z-index: 2;
            display: flex;
            justify-content: space-between;
            align-items: center;
            height: 100%;
        }

        .card-photo {
            width: 80px;
            height: 100px;
            background: #ddd;
            border-radius: 10px;
            border: 2px solid white;
            object-fit: cover;
        }

        .card-info {
            text-align: left;
            flex: 1;
            padding-left: 15px;
        }

        .card-info h3 {
            margin: 0;
            font-size: 1.2rem;
            text-shadow: 0 2px 4px rgba(0, 0, 0, 0.2);
        }

        .card-logo {
            position: absolute;
            bottom: 15px;
            right: 20px;
            width: 40px;
            opacity: 0.8;
            filter: brightness(0) invert(1);
        }

        .profil-menu {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 15px;
            padding: 10px;
        }

        .menu-btn {
            background: white;
            padding: 20px;
            border-radius: 15px;
            text-align: center;
            box-shadow: var(--card-shadow);
            cursor: pointer;
            transition: 0.2s;
        }

        .menu-btn i {
            font-size: 2rem;
            color: var(--text-dark);
            margin-bottom: 10px;
            display: block;
        }

        /* --- MODALES COMMUNES --- */
        .modal-overlay {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: rgba(0, 0, 0, 0.5);
            backdrop-filter: blur(5px);
            z-index: 5000;
            display: none;
            align-items: center;
            justify-content: center;
        }

        .modal-card {
            background: white;
            width: 90%;
            max-width: 450px;
            max-height: 85vh;
            border-radius: 25px;
            overflow: hidden;
            display: flex;
            flex-direction: column;
            box-shadow: 0 10px 30px rgba(0, 0, 0, 0.2);
            animation: popIn 0.3s cubic-bezier(0.175, 0.885, 0.32, 1.275);
            position: relative;
        }

        @keyframes popIn {
            from {
                transform: scale(0.8);
                opacity: 0;
            }

            to {
                transform: scale(1);
                opacity: 1;
            }
        }

        .modal-header {
            background: var(--bg-app);
            padding: 15px 20px;
            display: flex;
            justify-content: space-between;
            align-items: center;
            border-bottom: 1px solid #eee;
        }

        .close-btn {
            font-size: 1.5rem;
            color: #888;
            cursor: pointer;
        }

        .modal-body {
            padding: 15px;
            overflow-y: auto;
            flex: 1;
        }

        /* ELEMENTS MODALES */
        .cal-day-title {
            font-weight: bold;
            font-size: 1rem;
            color: var(--blue-accent);
            border-bottom: 1px solid #eee;
            padding-bottom: 5px;
            margin-bottom: 10px;
        }

        .cal-event {
            background: white;
            border-left: 4px solid var(--blue-accent);
            padding: 10px;
            margin-bottom: 8px;
            border-radius: 8px;
            box-shadow: 0 2px 5px rgba(0, 0, 0, 0.05);
            position: relative;
        }

        .cal-event.cancelled {
            border-left-color: var(--red-accent);
            background: #fff0f0;
            text-decoration: line-through;
            opacity: 0.8;
        }

        .cal-badge-cancel {
            position: absolute;
            right: 10px;
            top: 10px;
            background: var(--red-accent);
            color: white;
            font-size: 0.6rem;
            padding: 2px 6px;
            border-radius: 4px;
            text-decoration: none;
            font-weight: bold;
        }

        .cal-header-date {
            text-align: center;
            color: #888;
            font-size: 0.9rem;
            margin-bottom: 15px;
        }

        .cal-time {
            font-weight: bold;
            display: block;
            font-size: 0.9rem;
            margin-bottom: 2px;
        }

        .cal-title {
            font-size: 0.95rem;
            color: #333;
        }

        .cal-room {
            font-size: 0.8rem;
            color: #666;
            display: flex;
            align-items: center;
            gap: 5px;
            margin-top: 5px;
        }

        .email-item {
            background: white;
            padding: 15px;
            border-bottom: 1px solid #eee;
            cursor: pointer;
        }

        .email-from {
            font-weight: bold;
            font-size: 0.95rem;
        }

        .doc-folder {
            padding: 15px;
            border-bottom: 1px solid #eee;
            display: flex;
            align-items: center;
            gap: 15px;
            cursor: pointer;
        }

        .doc-icon {
            font-size: 1.5rem;
            color: #f39c12;
        }

        .doc-file {
            padding: 15px 15px 15px 50px;
            background: #f9f9f9;
            border-bottom: 1px solid #eee;
            display: flex;
            align-items: center;
            gap: 10px;
            font-size: 0.9rem;
            color: #555;
        }

        .offer-img-lg {
            width: 100%;
            height: 200px;
            object-fit: cover;
            border-radius: 15px;
            margin-bottom: 15px;
        }

        .offer-code-box {
            border: 2px dashed var(--blue-accent);
            background: #f0f8ff;
            padding: 15px;
            text-align: center;
            border-radius: 10px;
            margin: 20px 0;
            color: var(--blue-accent);
            font-weight: bold;
            font-family: monospace;
            font-size: 1.2rem;
        }

        .search-room-container {
            display: flex;
            gap: 10px;
            margin-bottom: 20px;
        }

        .search-room-input {
            flex: 1;
            padding: 10px 15px;
            border-radius: 20px;
            border: 1px solid #ddd;
            background: #f9f9f9;
        }

        .search-room-btn {
            background: var(--text-dark);
            color: white;
            border: none;
            width: 40px;
            height: 40px;
            border-radius: 50%;
            cursor: pointer;
        }

        .room-item {
            background: white;
            border: 1px solid #eee;
            border-radius: 12px;
            padding: 12px;
            margin-bottom: 10px;
            display: flex;
            justify-content: space-between;
            align-items: center;
        }

        .room-info strong {
            display: block;
            font-size: 1rem;
            color: var(--text-dark);
        }

        .room-info span {
            font-size: 0.8rem;
            color: var(--green-accent);
            font-weight: 600;
        }

        .btn-reserve {
            background: var(--text-dark);
            color: white;
            border: none;
            padding: 8px 15px;
            border-radius: 20px;
            font-weight: 600;
            cursor: pointer;
            transition: 0.3s;
        }

        .btn-reserve.booked {
            background: var(--green-accent);
            cursor: default;
        }

        .confirm-overlay {
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: white;
            z-index: 10;
            display: none;
            flex-direction: column;
            padding: 20px;
            animation: slideLeft 0.3s ease;
        }

        @keyframes slideLeft {
            from {
                transform: translateX(100%);
            }

            to {
                transform: translateX(0);
            }
        }

        .slot-label {
            padding: 15px;
            border: 2px solid #eee;
            border-radius: 15px;
            text-align: center;
            font-weight: 600;
            color: var(--text-light);
            cursor: pointer;
            transition: 0.2s;
        }

        .slot-radio {
            display: none;
        }

        .slot-radio:checked+.slot-label {
            border-color: var(--green-accent);
            background: #e0f2f1;
            color: var(--green-accent);
        }

        .covoit-tabs {
            display: flex;
            background: #eee;
            padding: 5px;
            border-radius: 30px;
            margin-bottom: 15px;
        }

        .covoit-tab-btn {
            flex: 1;
            text-align: center;
            padding: 8px;
            border-radius: 25px;
            cursor: pointer;
            font-size: 0.85rem;
            font-weight: 600;
            color: #666;
            transition: 0.2s;
        }

        .covoit-tab-btn.active {
            background: white;
            color: var(--text-dark);
            box-shadow: 0 2px 5px rgba(0, 0, 0, 0.1);
        }

        .co2-header {
            background: linear-gradient(135deg, #2ecc71, #27ae60);
            padding: 15px;
            border-radius: 15px;
            color: white;
            margin-bottom: 15px;
            display: flex;
            align-items: center;
            justify-content: space-between;
        }

        .badge-eco {
            background: rgba(255, 255, 255, 0.2);
            padding: 5px 10px;
            border-radius: 20px;
            font-size: 0.75rem;
            display: flex;
            align-items: center;
            gap: 5px;
        }

        .trip-card {
            background: white;
            border: 1px solid #eee;
            border-radius: 15px;
            padding: 15px;
            margin-bottom: 15px;
            display: flex;
            flex-direction: column;
            gap: 8px;
            position: relative;
        }

        .trip-tag {
            position: absolute;
            top: 10px;
            right: 10px;
            font-size: 0.65rem;
            padding: 2px 8px;
            border-radius: 8px;
            font-weight: bold;
            background: #f0f2f5;
            color: #555;
        }

        .trip-tag.same-res {
            background: #e3f2fd;
            color: var(--blue-accent);
        }

        .trip-tag.express {
            background: #fff3e0;
            color: var(--orange-accent);
        }

        .trip-route {
            font-weight: 700;
            color: var(--text-dark);
            display: flex;
            align-items: center;
            gap: 10px;
        }

        .trip-details {
            display: flex;
            justify-content: space-between;
            color: var(--text-light);
            font-size: 0.9rem;
        }

        .trip-driver {
            display: flex;
            align-items: center;
            gap: 10px;
            margin-top: 5px;
        }

        .driver-pic {
            width: 35px;
            height: 35px;
            border-radius: 50%;
            background: #ddd;
            object-fit: cover;
            border: 2px solid white;
            box-shadow: 0 2px 5px rgba(0, 0, 0, 0.1);
        }

        .btn-blabla {
            background: var(--blabla-blue);
            color: white;
            padding: 12px 20px;
            border-radius: 30px;
            text-decoration: none;
            font-weight: bold;
            display: block;
            text-align: center;
            margin-top: 10px;
        }

        .btn-covoit-campus {
            background: var(--green-accent);
            color: white;
            padding: 12px 20px;
            border-radius: 30px;
            text-decoration: none;
            font-weight: bold;
            display: block;
            text-align: center;
            margin-top: 10px;
        }

        .btn-covoit-contact {
            background: var(--blue-accent);
            color: white;
            border: none;
            padding: 8px 15px;
            border-radius: 20px;
            font-size: 0.8rem;
            cursor: pointer;
            display: block;
            width: 100%;
            margin-top: 10px;
        }

        .report-grid {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 15px;
            margin-bottom: 20px;
        }

        .report-btn {
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: center;
            gap: 10px;
            padding: 20px;
            background: #f9f9f9;
            border: 2px solid #eee;
            border-radius: 15px;
            cursor: pointer;
            transition: 0.2s;
        }

        .report-btn:active {
            background: #ffebee;
            border-color: var(--red-accent);
        }

        .report-btn i {
            font-size: 2rem;
            color: var(--text-dark);
        }

        .btn-call-emergency {
            background: var(--red-accent);
            color: white;
            width: 100%;
            padding: 15px;
            border-radius: 50px;
            font-size: 1.2rem;
            font-weight: bold;
            border: none;
            display: flex;
            align-items: center;
            justify-content: center;
            gap: 10px;
            cursor: pointer;
            box-shadow: 0 5px 15px rgba(255, 59, 48, 0.4);
            animation: pulse 2s infinite;
        }

        .qr-container {
            text-align: center;
            padding: 20px;
            background: linear-gradient(135deg, #00adef, #0078d4);
            color: white;
            border-radius: 20px;
            margin-top: 10px;
        }

        .qr-img {
            width: 200px;
            height: 200px;
            background: white;
            padding: 10px;
            border-radius: 15px;
            margin: 15px auto;
        }

        .range-slider-container {
            text-align: center;
            padding: 20px 0;
        }

        input[type=range] {
            width: 100%;
            accent-color: var(--blue-accent);
            height: 8px;
            border-radius: 5px;
            background: #ddd;
            outline: none;
        }

        .range-labels {
            display: flex;
            justify-content: space-between;
            font-size: 0.8rem;
            color: #888;
            margin-top: 5px;
        }

        .btn-new-demarche {
            width: 100%;
            padding: 15px;
            background: var(--blue-accent);
            color: white;
            border: none;
            border-radius: 15px;
            font-weight: bold;
            font-size: 1rem;
            cursor: pointer;
            margin-top: 10px;
            display: flex;
            align-items: center;
            justify-content: center;
            gap: 10px;
        }

        .navbar {
            position: fixed;
            bottom: 0;
            width: 100%;
            height: var(--nav-height);
            background: white;
            display: flex;
            justify-content: space-around;
            align-items: center;
            box-shadow: 0 -5px 20px rgba(0, 0, 0, 0.05);
            z-index: 2000;
            border-top-left-radius: 25px;
            border-top-right-radius: 25px;
        }

        .nav-item {
            text-align: center;
            color: #bdc3c7;
            cursor: pointer;
            transition: 0.3s;
            position: relative;
        }

        .nav-item i {
            font-size: 1.5rem;
            margin-bottom: 5px;
            display: block;
        }

        .nav-item span {
            font-size: 0.75rem;
            font-weight: 600;
        }

        .nav-item.active {
            color: var(--blue-accent);
            transform: translateY(-2px);
        }

        .nav-item-main {
            background: var(--primary-grad, linear-gradient(135deg, #00C6FF, #0072FF));
            color: white;
            width: 60px;
            height: 60px;
            border-radius: 50%;
            display: flex;
            justify-content: center;
            align-items: center;
            margin-top: -30px;
            box-shadow: 0 5px 15px rgba(0, 114, 255, 0.4);
        }

        .nav-item-main i {
            font-size: 1.8rem;
            margin: 0;
        }

        /* --- HOLOGRAPHIC HOVER EFFECT --- */
        @property --holo-angle {
            syntax: '<angle>';
            initial-value: 0deg;
            inherits: false;
        }

        @keyframes holoSpin {
            0% {
                --holo-angle: 0deg;
            }

            100% {
                --holo-angle: 360deg;
            }
        }

        /* Target cards in Home Tab */
        #tab-home .card,
        #tab-home .alert-card,
        #tab-home .deal-item {
            position: relative;
            /* Ensure z-index allows ::after to sit on top */
            transform-style: preserve-3d;
        }

        /* Ensure .event-card doesn't clip the outer glow if we were using box-shadow,
           but for inner border mask, overflow:hidden is fine. */

        #tab-home .card:hover::after,
        #tab-home .alert-card:hover::after,
        #tab-home .deal-item:hover::after {
            content: '';
            position: absolute;
            inset: -2px;
            /* Slightly larger to cover border radius smoothly */
            border-radius: inherit;
            padding: 2px;
            /* Thickness of the LED border */
            background: conic-gradient(from var(--holo-angle),
                    transparent 60%,
                    var(--blue-accent) 85%,
                    var(--green-accent) 93%,
                    white 98%,
                    transparent 100%);
            -webkit-mask:
                linear-gradient(#fff 0 0) content-box,
                linear-gradient(#fff 0 0);
            mask:
                linear-gradient(#fff 0 0) content-box,
                linear-gradient(#fff 0 0);
            -webkit-mask-composite: xor;
            mask-composite: exclude;
            pointer-events: none;
            z-index: 100;
            animation: holoSpin 3s linear infinite;
            filter: drop-shadow(0 0 5px var(--blue-accent));
            /* Add some glow */
        }

        /* --- HOLOGRAPHIC CARD DESIGN --- */
        /* --- CARTE ÉTUDIANTE IMPACT --- */
        .holo-card-container {
            display: flex;
            justify-content: center;
            align-items: center;
            padding: 10px 0;
            perspective: 1000px;
            margin-top: 10px;
        }

        .profile-subtitle {
            text-align: center;
            color: var(--text-light);
            font-weight: 700;
            margin-top: 25px;
            font-size: 1rem;
            text-transform: uppercase;
            letter-spacing: 1px;
            font-family: var(--font-title);
        }

        /* ACTIONS GRID (Profil) */
        .profile-actions-grid {
            padding: 20px;
            display: flex;
            flex-direction: column;
            gap: 15px;
            max-width: 500px;
            margin: 0 auto;
        }

        .action-tile {
            background: white;
            border-radius: var(--radius-main);
            padding: 20px;
            display: flex;
            align-items: center;
            box-shadow: 0 4px 0 rgba(0, 0, 0, 0.05);
            border: 1px solid #eee;
            cursor: pointer;
            transition: transform 0.2s, box-shadow 0.2s;
        }

        .action-tile:hover {
            transform: translateY(-2px);
            box-shadow: 0 6px 0 rgba(0, 0, 0, 0.1);
        }

        .action-tile:active {
            transform: scale(0.98);
            box-shadow: 0 2px 0 rgba(0, 0, 0, 0.05);
        }

        .tile-icon {
            width: 50px;
            height: 50px;
            border-radius: 10px;
            display: flex;
            justify-content: center;
            align-items: center;
            margin-right: 15px;
            font-size: 1.5rem;
            border: 2px solid rgba(0, 0, 0, 0.05);
            /* Contour subtil */
        }

        /* COULEURS TUILES IMPACT */
        .moodle-tile .tile-icon {
            background: #fff;
            color: var(--accent-yellow);
            border-color: var(--accent-yellow);
            font-size: 24px;
            /* Fix size */
        }

        .disconnect-tile .tile-icon {
            background: #fff;
            color: var(--red-accent);
            border-color: var(--red-accent);
        }

        .tile-text h3 {
            margin: 0;
            font-size: 1.1rem;
            font-weight: 700;
            color: var(--text-main);
            font-family: var(--font-title);
        }

        /* --- CARTE STYLE "BADGE" (Ex-Holo) --- */
        .holo-card {
            width: 320px;
            height: 200px;
            background: white;
            /* Fond blanc propre */
            border-radius: 20px;
            /* Bordure style sticker ou badge */
            border: 3px solid var(--text-main);
            box-shadow: 8px 8px 0 var(--primary-blue);
            /* Ombre Plate Décalée "Pop" */
            position: relative;
            overflow: hidden;
            padding: 20px;
            color: var(--text-main);
            transform-style: preserve-3d;
            transition: transform 0.3s;
        }

        .holo-card:hover {
            transform: translate(-4px, -4px);
            /* Petit mouvement "bouton" */
            box-shadow: 12px 12px 0 var(--primary-blue);
            animation: none;
            /* Pas de wobble */
        }

        /* Supprimer les effets holo/shine */
        .holo-card::after,
        .holo-glow,
        .holo-card:hover::after {
            display: none;
        }

        /* Bandeau déco sur la carte */
        .holo-card::before {
            content: '';
            position: absolute;
            top: 0;
            right: 0;
            width: 120px;
            height: 120px;
            background: var(--primary-green);
            border-radius: 50%;
            transform: translate(30%, -30%);
            z-index: 0;
        }

        .card-top {
            position: relative;
            /* z-index fix */
            z-index: 1;
            display: flex;
            justify-content: space-between;
            align-items: flex-start;
            margin-bottom: 20px;
        }

        .univ-logo {
            height: 40px;
            filter: none;
            /* Logo original */
        }

        .student-photo-holo {
            width: 55px;
            height: 55px;
            border-radius: 50%;
            /* Photo ronde */
            border: 3px solid var(--text-main);
            /* Contour noir */
            object-fit: cover;
            box-shadow: 4px 4px 0 rgba(0, 0, 0, 0.1);
        }

        .card-details {
            position: relative;
            z-index: 1;
            text-shadow: none;
        }

        .student-name {
            font-size: 1.2rem;
            margin: 0 0 10px 0;
            font-weight: 800;
            letter-spacing: 0;
            background: none;
            -webkit-background-clip: unset;
            -webkit-text-fill-color: var(--text-main);
            color: var(--text-main);
            font-family: var(--font-title);
            text-transform: uppercase;
        }

        .student-info-row {
            display: flex;
            justify-content: space-between;
            font-size: 0.85rem;
            margin-bottom: 6px;
            border-bottom: 2px solid #f0f0f0;
            /* Ligne plus épaisse */
            padding-bottom: 4px;
        }

        .student-info-row span {
            color: var(--text-light);
            font-weight: 600;
        }

        .student-info-row strong {
            color: var(--text-main);
            font-weight: 700;
        }

        /* --- SLIDER AFFLUENCE --- */
        .slider {
            -webkit-appearance: none;
            width: 100%;
            height: 10px;
            border-radius: 5px;
            background: #d3d3d3;
            outline: none;
            opacity: 0.7;
            transition: .2s;
            margin: 15px 0;
        }

        .slider:hover {
            opacity: 1;
        }

        .slider::-webkit-slider-thumb {
            -webkit-appearance: none;
            appearance: none;
            width: 25px;
            height: 25px;
            border-radius: 50%;
            background: var(--blue-accent);
            cursor: pointer;
            box-shadow: 0 0 10px rgba(0, 122, 223, 0.5);
        }

        .slider::-moz-range-thumb {
            width: 25px;
            height: 25px;
            border-radius: 50%;
            background: var(--blue-accent);
            cursor: pointer;
        }

        /* --- MAP FIX --- */
        #map-container {
            width: 100%;
            height: 100dvh;
            /* Force dynamic viewport height */
            z-index: 1;
            background: #eee;
            /* Fallback color */
        }

        #tab-map {
            display: none;
            flex-direction: column;
            height: calc(100vh - var(--nav-height));
        }

        #tab-map.active {
            display: flex;
        }

        /* Food Container */
        .ru-container {
            display: flex;
            overflow-x: auto;
            gap: 15px;
            padding: 10px 20px 25px 20px;
            scrollbar-width: none;
        }

        .ru-card-compact {
            min-width: 280px;
            background: white;
            border-radius: var(--radius-main);
            overflow: hidden;
            box-shadow: var(--card-shadow);
            border: 1px solid #eee;
            position: relative;
            flex-shrink: 0;
        }

        .ru-header-img {
            height: 120px;
            width: 100%;
            object-fit: cover;
        }

        .ru-info-compact {
            padding: 15px;
        }

        .ru-info-compact h3 {
            margin: 0 0 5px 0;
            font-size: 1.1rem;
            font-weight: 700;
            color: var(--text-main);
        }

        .affluence-badge {
            display: inline-block;
            background: #e0f2f1;
            color: var(--primary-green);
            padding: 2px 8px;
            border-radius: 12px;
            font-size: 0.75rem;
            font-weight: 600;
            margin-top: 5px;
        }

        /* --- RESTORED IZLY CARD --- */
        .izly-card-live {
            background: linear-gradient(135deg, #fce4ec, #fff);
            border: 1px solid #f8bbd0;
            border-radius: var(--radius-main);
            padding: 20px;
            margin: 20px 20px 10px 20px;
            box-shadow: 0 10px 25px rgba(233, 30, 99, 0.1);
            position: relative;
        }

        .izly-top {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 20px;
        }

        .izly-logo-new {
            height: 35px;
            /* object-fit: contain; supprimé pour éviter alt invisible */
        }

        .izly-balance {
            text-align: right;
        }

        .izly-balance span {
            display: block;
            font-size: 0.8rem;
            color: #ad1457;
            text-transform: uppercase;
            letter-spacing: 1px;
        }

        .izly-balance strong {
            font-size: 1.8rem;
            color: #880e4f;
            line-height: 1;
        }

        .izly-actions {
            display: flex;
            gap: 10px;
        }

        .btn-izly-recharge {
            flex: 2;
            padding: 12px;
            background: #e91e63;
            color: white;
            border: none;
            border-radius: 12px;
            font-weight: bold;
            font-size: 1rem;
            cursor: pointer;
            box-shadow: 0 4px 10px rgba(233, 30, 99, 0.3);
            display: flex;
            align-items: center;
            justify-content: center;
            gap: 8px;
        }

        .btn-izly-qr {
            flex: 1;
            padding: 12px;
            background: white;
            color: #e91e63;
            border: 2px solid #e91e63;
            border-radius: 12px;
            font-weight: bold;
            cursor: pointer;
            display: flex;
            align-items: center;
            justify-content: center;
            gap: 8px;
        }

        /* --- DETAILED RU CARDS (Horizontal) --- */
        .ru-card-detailed {
            min-width: 320px;
            /* Largeur suffisante pour tout afficher */
            background: white;
            border-radius: var(--radius-main);
            overflow: hidden;
            box-shadow: var(--card-shadow);
            border: 1px solid #eee;
            position: relative;
            flex-shrink: 0;
            display: flex;
            flex-direction: column;
        }

        .ru-img-header {
            height: 140px;
            width: 100%;
            object-fit: cover;
            min-height: 140px;
            /* Sécurité affichage */
            background-color: #eee;
            /* Fallback visuel */
            display: block;
        }

        .ru-img-container-css {
            height: 140px;
            width: 100%;
            display: flex;
            align-items: center;
            justify-content: center;
            color: white;
            font-size: 3rem;
        }

        /* Map Filter Bar Fix (Horizontal Single Line Compact) */
        .map-filter-bar {
            position: fixed;
            bottom: 110px;
            /* High enough to avoid tabs */
            left: 50%;
            transform: translateX(-50%);
            z-index: 9999;

            display: flex;
            flex-direction: row;
            flex-wrap: nowrap;
            /* Single Line Only */
            justify-content: center;
            align-items: center;
            gap: 6px;
            /* Compact gap */
            padding: 5px 2px;

            background: transparent;
            box-shadow: none;
            border-radius: 0;

            width: 100%;
            /* Full width availability */
            max-width: 100%;
            overflow-x: auto;
            /* Fallback scroll if strictly needed on tiny screens */
            white-space: nowrap;
        }

        .map-filter-bar::-webkit-scrollbar {
            display: none;
        }

        .filter-chip {
            background: white;
            padding: 6px 10px;
            /* Compact padding */
            border-radius: 20px;
            box-shadow: 0 4px 8px rgba(0, 0, 0, 0.12);
            display: flex;
            align-items: center;
            gap: 5px;
            cursor: pointer;
            transition: transform 0.2s, background 0.2s;
            flex-shrink: 0;
            /* Do not squash */
            border: 1px solid rgba(0, 0, 0, 0.05);
            font-size: 0.8rem;
            /* Compact font */
            white-space: nowrap;
        }

        /* Default Active (Tout) */
        .filter-chip.active {
            background: var(--text-dark);
            color: white;
            transform: scale(1.05);
        }

        /* Specific Active Colors */
        .filter-chip[data-type="urgency"].active {
            background: var(--red-accent);
            color: white;
        }

        .filter-chip[data-type="ecology"].active {
            background: var(--primary-green);
            /* Green */
            color: white;
        }

        .filter-chip[data-type="covoit"].active {
            background: var(--blue-accent);
            color: white;
        }

        .filter-chip[data-type="event"].active {
            background: var(--accent-yellow);
            color: black;
            /* Contrast for yellow */
        }

        .ru-info-detailed {
            padding: 15px;
            flex-grow: 1;
            display: flex;
            flex-direction: column;
        }

        .ru-header-row {
            display: flex;
            justify-content: space-between;
            align-items: flex-start;
            margin-bottom: 10px;
        }

        .ru-header-row h3 {
            margin: 0;
            font-size: 1.15rem;
            color: var(--text-main);
        }

        .ru-status {
            font-size: 0.8rem;
            font-weight: 700;
            color: var(--primary-green);
        }

        .ru-status.closed {
            color: var(--red-accent);
        }

        .ru-addr {
            font-size: 0.8rem;
            color: #666;
            margin: 2px 0 0 0;
        }

        .ru-menu-block {
            background: #f8f9fa;
            border-radius: 8px;
            padding: 8px 12px;
            margin: 10px 0;
            font-size: 0.9rem;
            color: #444;
        }

        .ru-footer-row {
            margin-top: auto;
            display: flex;
            align-items: center;
            justify-content: space-between;
            gap: 10px;
        }

        .affluence-bar-mini {
            flex-grow: 1;
            height: 6px;
            background: #eee;
            border-radius: 3px;
            overflow: hidden;
        }

        .aff-fill {
            height: 100%;
        }

        .btn-check-in-sm {
            padding: 6px 12px;
            background: var(--blue-accent);
            color: white;
            border: none;
            border-radius: 20px;
            font-size: 0.8rem;
            cursor: pointer;
            font-weight: 600;
        }

        /* --- BOOKING SLIDER --- */
        .modal-body.slider-container {
            overflow: hidden;
            /* Masque les étapes hors vue */
            padding: 0;
            /* Reset padding pour que le slider touche les bords */
            position: relative;
        }

        .booking-slider {
            display: flex;
            width: 300%;
            /* 3 étapes */
            transition: transform 0.4s cubic-bezier(0.25, 1, 0.5, 1);
        }

        .booking-step {
            width: 33.333%;
            padding: 20px;
            flex-shrink: 0;
            display: flex;
            flex-direction: column;
        }

        .step-header {
            display: flex;
            align-items: center;
            margin-bottom: 20px;
            gap: 15px;
        }

        .step-back-btn {
            font-size: 1.2rem;
            cursor: pointer;
            color: var(--text-dark);
            background: none;
            border: none;
        }

        .step-title {
            margin: 0;
            font-size: 1.1rem;
            font-weight: 700;
        }
    </style>
</head>

<body>

    <header id="main-header">
        <div class="h-flex">
            <!-- TITRE (Gauche) -->
            <div>
                <div id="home-header-elements">
                    <p class="subtitle">Bonjour Alex !</p>
                    <div class="header-title-container">
                        <h1 style="font-size: 1.5rem;">Osmose</h1>
                    </div>
                </div>
                <!-- Titre simple pour autres onglets -->
                <h1 id="simple-header-title" style="display: none;">Osmose</h1>
            </div>

            <!-- LOGOS & NOTIF (Droite) -->
            <div style="display: flex; align-items: center; gap: 15px;">
                <div class="logo-univ-container" style="display: flex; gap: 10px;">
                    <img src="https://upload.wikimedia.org/wikipedia/commons/b/bd/Logotype_Universit%C3%A9_de_Rennes.svg"
                        class="univ-icon-header" alt="Rennes 1" style="height: 35px;">
                </div>

                <div class="notif-btn" onclick="toggleNotif()">
                    <i class="fa-regular fa-bell" style="font-size: 1.4rem;"></i>
                    <div class="notif-badge"></div>
                    <div class="notif-dropdown" id="notif-dropdown">
                        <div class="notif-item">
                            <div class="notif-icon" style="background: var(--red-accent);"><i
                                    class="fa-solid fa-triangle-exclamation"></i></div>
                            <div class="notif-content">
                                <h4>Alerte Sécurité</h4>
                                <p>Exercice évacuation Bat. B</p><span class="notif-time">Il y a 2h</span>
                            </div>
                        </div>
                        <div class="notif-item">
                            <div class="notif-icon" style="background: var(--orange-accent);"><i
                                    class="fa-solid fa-ban"></i></div>
                            <div class="notif-content">
                                <h4>Cours Annulé</h4>
                                <p>Internationalisation des territoires</p><span class="notif-time">Hier</span>
                            </div>
                        </div>
                        <div class="notif-item">
                            <div class="notif-icon" style="background: var(--blue-accent);"><i
                                    class="fa-solid fa-music"></i></div>
                            <div class="notif-content">
                                <h4>Concert Campus</h4>
                                <p>Ce soir 20h - Gratuit</p><span class="notif-time">Hier</span>
                            </div>
                        </div>
                        <div class="notif-item">
                            <div class="notif-icon" style="background: var(--green-accent);"><i
                                    class="fa-solid fa-recycle"></i></div>
                            <div class="notif-content">
                                <h4>Atelier Recyclage</h4>
                                <p>Nouveau point de tri Hall L</p><span class="notif-time">Il y a 2 jours</span>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
    </header>

    <div id="tab-home" class="tab-content active">
        <h2 class="section-title-home" style="margin-top: 0;">Info Trafic & Sécurité</h2>
        <div class="alerts-scroll">
            <div class="alert-card" style="background: var(--red-accent);"><i class="fa-solid fa-bus"
                    style="font-size: 1.8rem;"></i>
                <div><strong>Alerte Métro B</strong><br><span style="font-size: 0.8rem; opacity: 0.9;">Perturbations
                        Gare</span></div>
            </div>
            <div class="alert-card"
                style="background: white; border: 2px solid var(--red-accent); color: var(--red-accent);"><i
                    class="fa-solid fa-ban" style="font-size: 1.8rem;"></i>
                <div><strong>Cours Annulé</strong><br><span
                        style="font-size: 0.8rem; color: #333;">Internationalisation...</span></div>
            </div>
        </div>

        <h2 class="section-title-home">Calendrier</h2>
        <div class="card" onclick="openCalendarModal()"
            style="cursor: pointer; border-left: 5px solid var(--blue-accent);">
            <div style="display: flex; align-items: center; justify-content: space-between;">
                <div>
                    <div
                        style="background: rgba(0,122,223,0.1); color: var(--blue-accent); padding: 5px 10px; border-radius: 8px; font-weight: bold; display: inline-block; margin-bottom: 5px;">
                        08h30 - 10h30</div>
                    <h3>Actualité et enjeux...</h3><span style="color: #666;"><i class="fa-solid fa-location-dot"></i>
                        Amphi A</span>
                </div><i class="fa-regular fa-calendar-days" style="font-size: 1.5rem; color: var(--blue-accent);"></i>
            </div>
        </div>

        <div class="h-flex mt-section" style="margin-bottom: 15px;">
            <h2 class="section-title-home" style="margin: 0;">Vie de Campus & Pro</h2>
            <span class="hub-link" onclick="openEventsModal()">Hub Services <i
                    class="fa-solid fa-arrow-right"></i></span>
        </div>
        <div class="horizontal-scroll">
            <div class="card event-card" onclick="filterMap('ecology', this)"><img
                    src="https://assets.softr-files.com/applications/7a92c54f-3cb4-4190-a8ce-635d6fa390f4/assets/6887f40a-dd80-4cd4-83ae-6a0b7dd0d710.png"
                    class="event-img">
                <div class="event-overlay"><span class="tag tag-culture"
                        style="background:var(--green-accent);">Écologie</span>
                    <h4>Les Cols Verts</h4><span style="font-size: 0.8rem;">Mardi & Jeudi - Jardin Partagé</span>
                </div>
            </div>
            <div class="card event-card" onclick="filterMap('ecology', this)"><img
                    src="https://images.unsplash.com/photo-1532996122724-e3c354a0b15b?ixlib=rb-4.0.3&auto=format&fit=crop&w=400&q=80"
                    class="event-img">
                <div class="event-overlay"><span class="tag tag-culture"
                        style="background:var(--green-accent);">Solidaire</span>
                    <h4>La Belle Déchette</h4><span style="font-size: 0.8rem;">Mercredi au Samedi - Hall B</span>
                </div>
            </div>
            <div class="card event-card"><img
                    src="https://images.unsplash.com/photo-1576267423445-b2e0074d68a4?ixlib=rb-4.0.3&auto=format&fit=crop&w=800&q=80"
                    class="event-img">
                <div class="event-overlay"><span class="tag tag-pro">Pro</span>
                    <h4>Job Dating</h4><span style="font-size: 0.8rem;">Mercredi 14h - Gymnase</span>
                </div>
            </div>
            <div class="card event-card"><img
                    src="https://www.usherbrooke.ca/gnec/img/3/6/1957914036-866538517_capture_d_e_cran_le_2022_08_25_a_14.51.12.png"
                    class="event-img">
                <div class="event-overlay"><span class="tag tag-culture" style="background:#2ecc71;">Écologie</span>
                    <h4>Marché à la fac</h4><span style="font-size: 0.8rem;">Jeudi - Toute la journée - Hall</span>
                </div>
            </div>
            <div class="card event-card"><img
                    src="https://leparisienmatin.fr/wp-content/uploads/2025/07/1200x680_img_3364.jpg" class="event-img">
                <div class="event-overlay"><span class="tag tag-culture">Solidaire</span>
                    <h4>Collecte Emmaüs</h4><span style="font-size: 0.8rem;">Hall B - Toute la semaine</span>
                </div>
            </div>
        </div>

        <h2 class="section-title-home mt-section">Offres Partenaires Locaux</h2>
        <div class="deal-item"
            onclick="openOfferDetail('Panier Surprise', 'Boulangerie Bécam', '3.99€', 'Récupérez un panier de viennoiseries. Offre via plateforme.', 'VIA APP TooGoodToGo', '', '', '', 'https://external-content.duckduckgo.com/iu/?u=https%3A%2F%2Fac-franchise.com%2Fvisuals%2F2023%2F12%2F11%2F4348%2Flogotype-657709d445b05.png&f=1&nofb=1&ipt=cbca9d70e82ab4ffe0a4abc3dd836d5a3acb819b4eb3cf60f1d28788dd84dcb1')">
            <span class="partner-badge badge-platform">Via TooGoodToGo</span>
            <div class="deal-icon"><img
                    src="https://external-content.duckduckgo.com/iu/?u=https%3A%2F%2Fac-franchise.com%2Fvisuals%2F2023%2F12%2F11%2F4348%2Flogotype-657709d445b05.png&f=1&nofb=1&ipt=cbca9d70e82ab4ffe0a4abc3dd836d5a3acb819b4eb3cf60f1d28788dd84dcb1">
            </div>
            <div class="deal-info" style="flex: 1;">
                <h4>Panier Surprise</h4>
                <p>Bécam (Via TGTG)</p>
            </div>
            <div class="deal-price">3.99€</div>
        </div>
        <div class="deal-item"
            onclick="openOfferDetail('Offre Duo', 'Cinéma Arvor', '1=2', 'Venez à 2 étudiants : 1 place achetée = 1 place offerte. Valable lundi-jeudi.', 'DUOCAMPUS', '', '', '', 'https://www.cinema-arvor.fr/image/logo.png')">
            <span class="partner-badge badge-direct">Direct Commerçant</span>
            <div class="deal-icon"><img src="https://www.cinema-arvor.fr/image/logo.png"></div>
            <div class="deal-info" style="flex: 1;">
                <h4>Offre Duo Ciné</h4>
                <p>1 place achetée = 1 offerte</p>
            </div>
            <div class="deal-price">Promo</div>
        </div>
        <div class="deal-item" onclick="window.open('https://www.basic-fit.com/fr-fr/offres-etudiant', '_blank')">
            <span class="partner-badge badge-direct">Site Partenaire</span>
            <div class="deal-icon"><img
                    src="https://external-content.duckduckgo.com/iu/?u=https%3A%2F%2Ftse3.mm.bing.net%2Fth%2Fid%2FOIP.UvEnHurSuKhuTWTuIlyFVQHaHa%3Fpid%3DApi&f=1&ipt=2edbf102c92b1e61a0ab47d3ae78826d7d50ebdf167f5e2131d41df17804415f">
            </div>
            <div class="deal-info" style="flex: 1;">
                <h4>Offre Étudiante</h4>
                <p>Basic Fit</p>
            </div>
            <div class="deal-price"><i class="fa-solid fa-arrow-up-right-from-square"></i></div>
        </div>
    </div>

    <div id="tab-map" class="tab-content" style="padding: 0; height: 100%; position: relative;">
        <div id="map-container"></div>
        <div class="map-sos-fixed" onclick="openReportModal()">
            <div class="btn-sos-round"><i class="fa-solid fa-bullhorn"></i></div>
        </div>
        <!-- Bar fixed inside relative tab -->
        <div class="map-filter-bar">
            <div class="filter-chip active" onclick="filterMap('all', this)"><span>Tout</span></div>
            <div class="filter-chip" data-type="ecology" onclick="filterMap('ecology', this)"><i
                    class="fa-solid fa-recycle"></i> <span>Recyclage/Seconde Vie</span></div>
            <div class="filter-chip" data-type="covoit" onclick="filterMap('covoit', this)"><i
                    class="fa-solid fa-car"></i> <span>Covoit'</span></div>
            <div class="filter-chip" data-type="urgency" onclick="filterMap('urgency', this)"><i
                    class="fa-solid fa-truck-medical"></i> <span>Urgences</span></div>
            <div class="filter-chip" data-type="event" onclick="filterMap('event', this)"><i
                    class="fa-solid fa-calendar-day"></i> <span>Évènements</span></div>
        </div>
    </div>

    <div id="tab-services" class="tab-content" style="padding: 0;">
        <div class="services-grid">
            <div class="service-tile tile-booking" onclick="openBookingModal()"><i
                    class="fa-regular fa-calendar-check"></i>
                <h4>Booking BU<br>(Réserver)</h4>
            </div>
            <div class="service-tile tile-tutorat" onclick="openTutoratModal()"><i
                    class="fa-solid fa-user-graduate"></i>
                <h4>Tutorat &<br>Entraide</h4>
            </div>
            <div class="service-tile tile-demarches" onclick="openDemarchesModal()"><i
                    class="fa-solid fa-folder-open"></i>
                <h4>Mes Démarches<br>(Suivi)</h4>
            </div>
            <div class="service-tile tile-covoit" onclick="openCovoitModal()"><i class="fa-solid fa-car-side"></i>
                <h4>Covoiturage<br>(Hub)</h4>
            </div>
        </div>

    </div>

    <div id="tab-food" class="tab-content">
        <!-- 1. IZLY CARD (Restored & Top) -->
        <div class="izly-card-live">
            <div class="izly-top">
                <!-- Remplacement Image par Icone+Texte fiable -->
                <div style="display: flex; align-items: center; gap: 10px;">
                    <i class="fa-solid fa-graduation-cap" style="font-size: 2rem; color: #d81b60;"></i>
                    <h3 style="margin:0; font-family:'Poppins',sans-serif; color:#d81b60;">IZLY</h3>
                </div>
                <div class="izly-balance">
                    <span>Solde actuel</span>
                    <strong>12,50 €</strong>
                </div>
            </div>
            <div class="izly-actions">
                <button class="btn-izly-recharge" onclick="window.location.href='https://mon-espace.izly.fr'"><i
                        class="fa-solid fa-plus"></i> Recharger</button>
                <button class="btn-izly-qr" onclick="openIzlyModal()"><i class="fa-solid fa-qrcode"></i> QR
                    Code</button>
            </div>
        </div>

        <h2 class="section-title-home" style="margin-left:20px;">Restaurants U</h2>

        <!-- 2. DETAILED RUs (Horizontal Scroll but Full Info) -->
        <div class="ru-container">

            <!-- RU L'Astrolabe -->
            <div class="ru-card-detailed">
                <img src="https://images.unsplash.com/photo-1621996346565-e3dbc646d9a9?auto=format&fit=crop&w=800&q=80"
                    alt="RU Astrolabe" class="ru-img-header" style="display:block;">
                <div class="ru-info-detailed">
                    <div class="ru-header-row">
                        <div>
                            <h3>L'Astrolabe</h3>
                            <p class="ru-addr"><i class="fa-solid fa-location-dot"></i> Campus Bobigny</p>
                        </div>
                        <span class="ru-status">OUVERT</span>
                    </div>

                    <div class="ru-menu-block">
                        <strong><i class="fa-solid fa-utensils"></i> Menu :</strong><br>
                        • Pâtes Fraîches / Grillades<br>
                        • Option Végé : Risotto
                    </div>

                    <div class="ru-footer-row">
                        <div style="flex:1;">
                            <span style="font-size:0.75rem; color:#666;">Affluence : Fluide</span>
                            <div class="affluence-bar-mini">
                                <div class="aff-fill" style="width: 25%; background: var(--primary-green);"></div>
                            </div>
                        </div>
                        <button class="btn-check-in-sm" onclick="openAffluenceModal('L\'Astrolabe')"><i
                                class="fa-solid fa-location-dot"></i> J'y suis</button>
                    </div>
                </div>
            </div>

            <!-- RU Métronome -->
            <div class="ru-card-detailed">
                <img src="https://images.unsplash.com/photo-1600891964092-4316c288032e?auto=format&fit=crop&w=800&q=80"
                    alt="RU Le Métronome" class="ru-img-header" style="display:block;">
                <div class="ru-info-detailed">
                    <div class="ru-header-row">
                        <div>
                            <h3>Le Métronome</h3>
                            <p class="ru-addr"><i class="fa-solid fa-location-dot"></i> Villejean</p>
                        </div>
                        <span class="ru-status">OUVERT</span>
                    </div>

                    <div class="ru-menu-block">
                        <strong><i class="fa-solid fa-utensils"></i> Menu :</strong><br>
                        • Steak Frites / Pâtes Bolo<br>
                        • Chili Sin Carne
                    </div>

                    <div class="ru-footer-row">
                        <div style="flex:1;">
                            <span style="font-size:0.75rem; color:#666;">Affluence : Moyenne</span>
                            <div class="affluence-bar-mini">
                                <div class="aff-fill" style="width: 60%; background: var(--orange-accent);"></div>
                            </div>
                        </div>
                        <button class="btn-check-in-sm" onclick="openAffluenceModal('Le Métronome')"><i
                                class="fa-solid fa-location-dot"></i> J'y suis</button>
                    </div>
                </div>
            </div>

            <!-- RU L'Etoile (Fermé) -->
            <div class="ru-card-detailed">
                <img src="https://images.unsplash.com/photo-1555396273-367ea4eb4db5?auto=format&fit=crop&w=800&q=80"
                    alt="Crous Market" class="ru-img-header" style="display:block;">
                <div class="ru-info-detailed">
                    <div class="ru-header-row">
                        <div>
                            <h3>L'Étoile</h3>
                            <p class="ru-addr"><i class="fa-solid fa-location-dot"></i> Beaulieu</p>
                        </div>
                        <span class="ru-status closed">FERMÉ</span>
                    </div>

                    <p style="font-size:0.9rem; color:#666; margin:15px 0;">Fermé ce soir.</p>

                    <div class="ru-footer-row">
                        <small>Ouvre demain midi</small>
                    </div>
                </div>
            </div>

        </div>

        <h2 class="section-title-home mt-section">Offres Partenaires Locaux</h2>
        <!-- RESTAURATION ANCIENNES OFFRES (Marché + Reductions) -->
        <div class="deal-item"
            onclick="openOfferDetail('Marché des Lices', 'Place des Lices', 'Gratuit', 'Le 2ème plus grand marché de France. Tous les samedis matins. Liste des autres marchés : Sainte-Thérèse (Mer), Bio Mail (Mer)...', 'SAMEDI', '', '', '', '')">
            <span class="partner-badge badge-direct" style="background: var(--text-main);">Incontournable</span>
            <div class="deal-icon"
                style="background:#fff3e0; display:flex; align-items:center; justify-content:center;">
                <i class="fa-solid fa-basket-shopping" style="color: var(--orange-accent); font-size:1.5rem;"></i>
            </div>
            <div class="deal-info" style="flex: 1;">
                <h4>Marché des Lices</h4>
                <p>Samedi Matin & Autres</p>
            </div>
            <div class="deal-price"><i class="fa-solid fa-arrow-right"></i></div>
        </div>

        <div class="deal-item"
            onclick="openOfferDetail('Réduction Crêperie', 'Crêperie Sainte Anne', '-15%', 'Sur présentation de la carte étudiante. Valable le midi en semaine.', 'CARTE ETU', '', '', '', '')">
            <span class="partner-badge badge-direct">Partenaire</span>
            <div class="deal-icon"
                style="background:#fce4ec; display:flex; align-items:center; justify-content:center;">
                <i class="fa-solid fa-stroopwafel" style="color: var(--primary-pink); font-size:1.5rem;"></i>
            </div>
            <div class="deal-info" style="flex: 1;">
                <h4>Crêperie Ste Anne</h4>
                <p>-15% Midi Semaine</p>
            </div>
            <div class="deal-price">-15%</div>
        </div>

        <div class="deal-item"
            onclick="openOfferDetail('Réduction Friterie', 'Friterie Chez Jules', '-15%', 'Sur tout le menu étudiant. Présenter la carte.', 'CARTE ETU', '', '', '', '')">
            <span class="partner-badge badge-direct">Partenaire</span>
            <div class="deal-icon"
                style="background:#fff9c4; display:flex; align-items:center; justify-content:center;">
                <i class="fa-solid fa-burger" style="color: #fbc02d; font-size:1.5rem;"></i>
            </div>
            <div class="deal-info" style="flex: 1;">
                <h4>Friterie Chez Jules</h4>
                <p>-15% Menu Étudiant</p>
            </div>
            <div class="deal-price">-15%</div>
        </div>
    </div>

    <div id="tab-profil" class="tab-content" style="background: #f8f9fa;">
        <h2 class="profile-subtitle">Carte étudiante dématérialisée</h2>

        <div class="holo-card-container">
            <div class="holo-card">
                <!-- Holo Content reste identique -->
                <div class="holo-glow"></div>
                <div class="card-top">
                    <img src="https://is1-ssl.mzstatic.com/image/thumb/Purple211/v4/33/03/d3/3303d31d-e5be-0416-0203-aaed4c92de4d/AppIcon-0-0-1x_U007emarketing-0-8-0-85-220.png/400x400ia-75.webp"
                        class="univ-logo">
                    <img src="https://randomuser.me/api/portraits/men/32.jpg" class="student-photo-holo">
                </div>
                <div class="card-details">
                    <h2 class="student-name">Alex DUPONT</h2>
                    <div class="student-info-row">
                        <span>N° Étudiant</span>
                        <strong>22894012</strong>
                    </div>
                    <div class="student-info-row">
                        <span>Né(e) le</span>
                        <strong>14/05/2003</strong>
                    </div>
                    <div class="student-info-row">
                        <span>Année</span>
                        <strong>2024 - 2025</strong>
                    </div>
                </div>
            </div>
        </div>

        <div class="profile-actions-grid">
            <div class="action-tile moodle-tile" onclick="openDocsModal()">
                <div class="tile-icon">
                    <i class="fa-solid fa-graduation-cap"></i>
                </div>
                <div class="tile-text">
                    <h3>Mes Cours</h3>
                    <p>Accès Moodle Rennes 1</p>
                </div>
                <!-- Flèche supprimée -->
            </div>

            <div class="action-tile disconnect-tile" onclick="alert('Déconnexion...')">
                <div class="tile-icon"><i class="fa-solid fa-power-off"></i></div>
                <div class="tile-text">
                    <h3>Déconnexion</h3>
                    <p>Fermer la session</p>
                </div>
            </div>
        </div>
    </div>

    <nav class="navbar">
        <div class="nav-item active" onclick="switchTab('home', this)"><i
                class="fa-solid fa-house"></i><span>Accueil</span></div>
        <div class="nav-item" onclick="switchTab('map', this)"><i
                class="fa-solid fa-map-location-dot"></i><span>Carte</span></div>
        <div class="nav-item" onclick="switchTab('services', this)">
            <div class="nav-item-main"><i class="fa-solid fa-layer-group"></i></div><span
                style="margin-top:35px;display:block;">Services</span>
        </div>
        <div class="nav-item" onclick="switchTab('food', this)"><i class="fa-solid fa-utensils"></i><span>Manger</span>
        </div>
        <div class="nav-item" onclick="switchTab('profil', this)"><i class="fa-regular fa-user"></i><span>Profil</span>
        </div>
    </nav>

    <div id="calendar-modal" class="modal-overlay">
        <div class="modal-card" style="height:85vh;">
            <div class="modal-header">
                <h3>Emploi du temps</h3>
                <div class="close-btn" onclick="closeModal('calendar-modal')">&times;</div>
            </div>
            <div class="modal-body" style="background:#fcfcfc;">
                <div class="cal-header-date">Semaine du 24 Nov 2025</div>
                <div class="cal-day-block">
                    <div class="cal-day-title">Lundi 24</div>
                    <div class="cal-event"><span class="cal-time">08:30 - 10:30</span><span class="cal-title">Actualité
                            et enjeux internationaux</span></div>
                    <div class="cal-event"><span class="cal-time">14:00 - 16:00</span><span class="cal-title">Théorie et
                            sociologie du genre</span></div>
                </div>
                <div class="cal-day-block">
                    <div class="cal-day-title">Mardi 25</div>
                    <div class="cal-event"><span class="cal-time">10:00 - 12:00</span><span class="cal-title">Échanges
                            économiques internationaux</span></div>
                    <div class="cal-event cancelled"><span class="cal-badge-cancel">ANNULÉ</span><span
                            class="cal-time">14:00 - 16:00</span><span class="cal-title">Internationalisation des
                            territoires</span></div>
                </div>
                <div class="cal-day-block">
                    <div class="cal-day-title">Mercredi 26</div>
                    <div class="cal-event"><span class="cal-time">09:00 - 11:00</span><span
                            class="cal-title">Cybersecurity Issues</span></div>
                </div>
                <div class="cal-day-block">
                    <div class="cal-day-title">Jeudi 27</div>
                    <div class="cal-event"><span class="cal-time">14:00 - 16:00</span><span class="cal-title">TD
                            Anglais</span></div>
                </div>
            </div>
        </div>
    </div>

    <div id="offer-modal" class="modal-overlay">
        <div class="modal-card">
            <div class="modal-header">
                <h3>Détails Offre</h3>
                <div class="close-btn" onclick="closeModal('offer-modal')">&times;</div>
            </div>
            <div class="modal-body"><img src="" class="offer-img-lg" id="offer-img-src">
                <h2 id="offer-title-txt" style="margin-bottom:5px;">Titre</h2>
                <h4 id="offer-partner-txt" style="color:#666;font-weight:normal;margin-bottom:15px;">Partenaire</h4>
                <p id="offer-desc-txt" style="color:#444;line-height:1.5;">Desc</p>
                <div class="offer-code-box" id="offer-code-txt">CODE</div><button class="btn-new-demarche"
                    onclick="alert('Code copié !')">Copier le code</button>
            </div>
        </div>
    </div>

    <div id="events-modal" class="modal-overlay">
        <div class="modal-card" style="height:80vh;">
            <div class="modal-header">
                <h3>Agenda Complet</h3>
                <div class="close-btn" onclick="closeModal('events-modal')">&times;</div>
            </div>
            <div class="modal-body">
                <div class="deal-item">
                    <div>
                        <h4>Job Dating</h4>
                        <p>Mer. 14h - Gymnase</p>
                    </div>
                </div>
                <div class="deal-item">
                    <div>
                        <h4>Fresque Climat</h4>
                        <p>Mar. 17h - Biblio</p>
                    </div>
                </div>
                <div class="deal-item">
                    <div>
                        <h4>Collecte Emmaüs</h4>
                        <p>Hall B - Toute la semaine</p>
                    </div>
                </div>
            </div>
        </div>
    </div>

    <div id="covoit-modal" class="modal-overlay">
        <div class="modal-card" style="height:85vh;">
            <div class="modal-header">
                <h3>Mobilité</h3>
                <div class="close-btn" onclick="closeModal('covoit-modal')">&times;</div>
            </div>
            <div class="modal-body">
                <div class="co2-header">
                    <div class="co2-stats"><span>Mon Impact</span><strong>12 kg CO2</strong></div>
                    <div class="badge-eco"><i class="fa-solid fa-medal"></i> Éco-Conducteur</div>
                </div>
                <div class="covoit-tabs">
                    <div class="covoit-tab-btn active" onclick="switchCovoitTab('campus')" id="tab-btn-campus">Campus &
                        Quotidien</div>
                    <div class="covoit-tab-btn" onclick="switchCovoitTab('blabla')" id="tab-btn-blabla">Longue Distance
                    </div>
                </div>
                <div id="covoit-campus-view">
                    <p style="color:#666;font-size:0.85rem;margin-bottom:15px;"><i class="fa-solid fa-circle-info"></i>
                        Trajets étudiants vérifiés.</p>
                    <div class="trip-card"><span class="trip-tag same-res">Même Résidence</span>
                        <div class="trip-route"><i class="fa-solid fa-rotate-right"
                                style="color:var(--green-accent);"></i> Retour Vendredi 17h</div>
                        <div class="trip-details"><span>Rennes <i class="fa-solid fa-arrow-right"></i>
                                Vannes</span><span class="trip-price">5 €</span></div>
                        <div class="trip-driver"><img src="https://randomuser.me/api/portraits/women/65.jpg"
                                class="driver-pic"><span>Chloé (L2 Droit)</span></div><button class="btn-covoit-contact"
                            onclick="openEmailModal()">Contacter Chloé</button>
                    </div>
                    <div class="trip-card"><span class="trip-tag express">Express</span>
                        <div class="trip-route">Villejean <i class="fa-solid fa-arrow-right"></i> Beaulieu</div>
                        <div class="trip-details"><span>Départ : 14h15</span><span class="trip-price">Gratuit</span>
                        </div>
                        <div class="trip-driver"><img src="https://randomuser.me/api/portraits/men/22.jpg"
                                class="driver-pic"><span>Maxime (M1 Info)</span></div><button class="btn-covoit-contact"
                            onclick="openEmailModal()">Contacter Maxime</button>
                    </div>
                    <div class="trip-card">
                        <div class="trip-route">Cesson <i class="fa-solid fa-arrow-right"></i> Rennes 1</div>
                        <div class="trip-details"><span>Demain 08h00</span><span class="trip-price">2 €</span></div>
                        <div class="trip-driver"><img src="https://randomuser.me/api/portraits/women/12.jpg"
                                class="driver-pic"><span>Sarah</span></div><button class="btn-covoit-contact"
                            onclick="openEmailModal()">Contacter Sarah</button>
                    </div>
                </div>
                <div id="covoit-blabla-view" style="display:none;">
                    <div style="text-align:center;margin-bottom:10px;">
                        <!-- Inline Blablacar SVG Stable -->
                        <svg viewBox="0 0 100 100" style="height:35px; width:auto;" fill="none"
                            xmlns="http://www.w3.org/2000/svg">
                            <path
                                d="M50 0C22.4 0 0 22.4 0 50s22.4 50 50 50 50-22.4 50-50S77.6 0 50 0zm0 90C27.9 90 10 72.1 10 50S27.9 10 50 10s40 17.9 40 40-17.9 40-40 40z"
                                fill="#00AA55" />
                            <path
                                d="M35 55c-2.8 0-5-2.2-5-5s2.2-5 5-5 5 2.2 5 5-2.2 5-5 5zm30 0c-2.8 0-5-2.2-5-5s2.2-5 5-5 5 2.2 5 5-2.2 5-5 5z"
                                fill="#00AA55" />
                            <foreignObject width="100%" height="100%">
                                <div xmlns="http://www.w3.org/1999/xhtml"
                                    style="color:#00AA55; font-family:sans-serif; font-weight:bold; font-size:18px; display:flex; justify-content:center; align-items:center; height:100%;">
                                    BlaBlaCar</div>
                            </foreignObject>
                        </svg>
                    </div>
                    <div class="trip-card">
                        <div class="trip-route">Rennes <i class="fa-solid fa-arrow-right"></i> Paris</div>
                        <div class="trip-details"><span>08h00 • 25 €</span></div>
                        <div class="trip-driver"><img
                                src="https://images.unsplash.com/photo-1500648767791-00dcc994a43e?ixlib=rb-4.0.3&auto=format&fit=crop&w=100&q=80"
                                class="driver-pic"><span>Thomas</span></div>
                    </div>
                </div>
            </div>
        </div>
    </div>

    <div id="email-modal" class="modal-overlay">
        <div class="modal-card">
            <div class="modal-header">
                <h3>Messagerie</h3>
                <div class="close-btn" onclick="closeModal('email-modal')">&times;</div>
            </div>
            <div class="modal-body" style="padding:0;">
                <div class="email-item">
                    <div class="email-from">Maxime (Covoit)</div>
                    <div class="email-sub">Trajet Villejean</div>
                    <div class="email-prev">Salut, je pars à 14h pile...</div>
                </div>
                <div class="email-item">
                    <div class="email-from">Scolarité</div>
                    <div class="email-sub">Inscriptions</div>
                    <div class="email-prev">Rappel pour le semestre 2...</div>
                </div>
            </div>
        </div>
    </div>

    <div id="docs-modal" class="modal-overlay">
        <div class="modal-card">
            <div class="modal-header">
                <h3>Mes Cours</h3>
                <div class="close-btn" onclick="closeModal('docs-modal')">&times;</div>
            </div>
            <div class="modal-body" style="padding:0;">
                <div class="doc-folder">
                    <i class="fa-solid fa-folder doc-icon"></i>
                    <strong>Internationalisation des territoires locaux</strong>
                </div>
                <div class="doc-file"><i class="fa-solid fa-file-pdf"></i> CM_Intro.pdf</div>

                <div class="doc-folder" style="margin-top:15px;">
                    <i class="fa-solid fa-folder doc-icon"></i>
                    <strong>Échanges économiques internationaux</strong>
                </div>

                <div class="doc-folder" style="margin-top:15px;">
                    <i class="fa-solid fa-folder doc-icon"></i>
                    <strong>Transition écologique et démocratie</strong>
                </div>

                <div class="doc-folder" style="margin-top:15px;">
                    <i class="fa-solid fa-folder doc-icon"></i>
                    <strong>Anglais</strong>
                </div>
            </div>
        </div>
    </div>

    <div id="booking-modal" class="modal-overlay">
        <div class="modal-card">
            <div class="modal-header">
                <h3>Réserver BU</h3>
                <div class="close-btn" onclick="closeModal('booking-modal')">&times;</div>
            </div>
            <!-- Slider Container -->
            <div class="modal-body slider-container">
                <div class="booking-slider" id="booking-slider-track">

                    <!-- STEP 1: SELECT ROOM -->
                    <div class="booking-step" id="step-1">
                        <div class="search-room-container"><input type="text" class="search-room-input"
                                placeholder="Chercher salle..."><button class="search-room-btn"><i
                                    class="fa-solid fa-magnifying-glass"></i></button></div>
                        <div class="building-section">
                            <div class="building-title">Bâtiment A</div>
                            <div class="room-item" onclick="selectRoom('Salle 216')" style="cursor:pointer;">
                                <div class="room-info"><strong>Salle 216</strong><span>14h - 17h</span></div>
                                <button class="btn-reserve">Réserver</button>
                            </div>
                            <div class="room-item" onclick="selectRoom('Box Groupe 4')" style="cursor:pointer;">
                                <div class="room-info"><strong>Box Groupe 4</strong><span>15h - 18h</span></div>
                                <button class="btn-reserve">Réserver</button>
                            </div>
                            <div class="room-item" onclick="selectRoom('Salle 315')" style="cursor:pointer;">
                                <div class="room-info"><strong>Salle 315</strong><span>Dispo</span></div>
                                <button class="btn-reserve">Réserver</button>
                            </div>
                            <div class="room-item" onclick="selectRoom('Amphi 3')" style="cursor:pointer;">
                                <div class="room-info"><strong>Amphi 3</strong><span>Dispo</span></div>
                                <button class="btn-reserve">Réserver</button>
                            </div>
                        </div>
                    </div>

                    <!-- STEP 2: SELECT TIME -->
                    <div class="booking-step" id="step-2">
                        <div class="step-header">
                            <button class="step-back-btn" onclick="slideTo(0)"><i
                                    class="fa-solid fa-arrow-left"></i></button>
                            <h4 class="step-title">Créneau : <span id="selected-room-name"
                                    style="color:var(--blue-accent);"></span></h4>
                        </div>

                        <label style="display:block; font-size:0.9rem; color:#666; margin-bottom:5px;">Semaine :</label>
                        <select id="booking-week" class="search-room-input"
                            style="width:100%; margin-bottom:15px; border:1px solid #ddd;">
                            <option value="Semaine en cours">Semaine en cours</option>
                            <option value="Semaine prochaine">Semaine prochaine</option>
                            <option value="Dans 2 semaines">Dans 2 semaines</option>
                        </select>

                        <label style="display:block; font-size:0.9rem; color:#666; margin-bottom:5px;">Jour :</label>
                        <select id="booking-day" class="search-room-input"
                            style="width:100%; margin-bottom:15px; border:1px solid #ddd;">
                            <option value="Aujourd'hui">Aujourd'hui</option>
                            <option value="Demain">Demain</option>
                            <option value="Lundi Prochain">Lundi Prochain</option>
                        </select>

                        <label style="display:block; font-size:0.9rem; color:#666; margin-bottom:5px;">Créneau :</label>
                        <div
                            style="display:flex;flex-direction:column;gap:10px; max-height:200px; overflow-y:auto; flex:1;">
                            <label class="slot-label"><input type="radio" name="slot" value="08h-10h"
                                    class="slot-radio"> 08h-10h</label>
                            <label class="slot-label"><input type="radio" name="slot" value="10h-12h"
                                    class="slot-radio"> 10h-12h</label>
                            <label class="slot-label"><input type="radio" name="slot" value="14h-16h" class="slot-radio"
                                    checked> 14h-16h</label>
                            <label class="slot-label"><input type="radio" name="slot" value="16h-18h"
                                    class="slot-radio"> 16h-18h</label>
                            <label class="slot-label"><input type="radio" name="slot" value="18h-20h"
                                    class="slot-radio"> 18h-20h</label>
                        </div>

                        <button class="btn-new-demarche" style="margin-top:auto;"
                            onclick="goToConfirmation()">Continuer</button>
                    </div>

                    <!-- STEP 3: CONFIRMATION -->
                    <div class="booking-step" id="step-3">
                        <div class="step-header">
                            <button class="step-back-btn" onclick="slideTo(1)"><i
                                    class="fa-solid fa-arrow-left"></i></button>
                            <h4 class="step-title">Récapitulatif</h4>
                        </div>

                        <div
                            style="background:#f9f9f9; padding:20px; border-radius:15px; text-align:center; flex:1; display:flex; flex-direction:column; justify-content:center;">
                            <i class="fa-solid fa-calendar-check"
                                style="font-size:3rem; color:var(--blue-accent); margin-bottom:20px;"></i>
                            <h3 style="color:var(--text-main); margin-bottom:10px;" id="conf-room">Salle ???</h3>
                            <p style="color:var(--text-light); margin-bottom:5px;" id="conf-date">Date...</p>
                            <p style="color:var(--text-main); font-weight:bold; font-size:1.2rem;" id="conf-time">
                                Heure...</p>
                        </div>

                        <button class="btn-new-demarche" style="margin-top:20px;" onclick="finalizeBooking()">Confirmer
                            la réservation</button>
                    </div>

                </div>
            </div>
        </div>
    </div>

    <div id="report-modal" class="modal-overlay">
        <div class="modal-card">
            <div class="modal-header">
                <h3>Signalement</h3>
                <div class="close-btn" onclick="closeModal('report-modal')">&times;</div>
            </div>
            <div class="modal-body">
                <p style="text-align:center;color:#666;margin-bottom:20px;">Quel type d'incident ?</p>
                <div class="report-grid">
                    <div class="report-btn" onclick="submitReport('Malaise')">
                        <i class="fa-solid fa-heart-pulse text-red"></i><span>Malaise</span>
                    </div>
                    <div class="report-btn" onclick="submitReport('Incident')">
                        <i class="fa-solid fa-triangle-exclamation text-orange"></i><span>Incident</span>
                    </div>
                    <div class="report-btn" onclick="submitReport('Technique')">
                        <i class="fa-solid fa-wrench text-dark"></i><span>Technique</span>
                    </div>
                    <div class="report-btn" onclick="submitReport('Accessibilité')">
                        <i class="fa-solid fa-wheelchair text-blue"></i><span>Accès</span>
                    </div>
                </div>
                <button class="btn-call-emergency" onclick="window.location.href='tel:112'">
                    <i class="fa-solid fa-phone"></i> APPELER 112 / 17
                </button>
            </div>
        </div>
    </div>
    <div id="izly-modal" class="modal-overlay">
        <div class="modal-card">
            <div class="modal-header">
                <h3>IZLY</h3>
                <div class="close-btn" onclick="closeModal('izly-modal')">&times;</div>
            </div>
            <div class="modal-body">
                <div class="qr-container"><img src="https://api.qrserver.com/v1/create-qr-code/?size=200x200&data=IZLY"
                        class="qr-img"></div>
            </div>
        </div>
    </div>
    <div id="affluence-modal" class="modal-overlay">
        <div class="modal-card">
            <div class="modal-header">
                <h3>Affluence</h3>
                <div class="close-btn" onclick="closeModal('affluence-modal')">&times;</div>
            </div>
            <div class="modal-body">
                <h4 style="text-align:center;margin-bottom:20px;">Estimer l'affluence actuelle</h4>
                <div class="range-slider-container">
                    <span id="affluence-value"
                        style="font-size:2rem;font-weight:bold;color:var(--blue-accent);">5</span><span
                        style="color:#888;font-size:1.2rem;"> / 10</span>
                    <input type="range" min="1" max="10" value="5" class="slider" id="affluence-range"
                        oninput="document.getElementById('affluence-value').innerText = this.value">
                    <div class="range-labels">
                        <span><i class="fa-solid fa-user"></i> Vide</span>
                        <span><i class="fa-solid fa-users-rays"></i> Plein</span>
                    </div>
                </div>
                <button class="btn-new-demarche" onclick="submitAffluence()">Valider cette affluence</button>
            </div>
        </div>
    </div>
    <div id="demarches-modal" class="modal-overlay">
        <div class="modal-card">
            <div class="modal-header">
                <h3>Démarches</h3>
                <div class="close-btn" onclick="closeModal('demarches-modal')">&times;</div>
            </div>
            <div class="modal-body">
                <div class="demarche-item">
                    <div class="demarche-icon"><i class="fa-solid fa-file-pdf"></i></div>
                    <div style="flex:1;">
                        <h4>Convention</h4><span class="status-badge status-ready">Prêt</span>
                    </div><i class="fa-solid fa-download" style="color:var(--blue-accent);"></i>
                </div>
                <div class="demarche-item">
                    <div class="demarche-icon"><i class="fa-solid fa-graduation-cap"></i></div>
                    <div style="flex:1;">
                        <h4>Bourse</h4><span class="status-badge status-process">En cours</span>
                    </div>
                </div><button class="btn-new-demarche" onclick="alert('Nouvelle demande...')">Nouvelle demande</button>
            </div>
        </div>
    </div>
    <div id="tutorat-modal" class="modal-overlay">
        <div class="modal-card">
            <div class="modal-header">
                <h3>Tutorat</h3>
                <div class="close-btn" onclick="closeModal('tutorat-modal')">&times;</div>
            </div>
            <div class="modal-body">
                <div class="tutor-card">
                    <div class="tutor-icon icon-lang"><i class="fa-solid fa-language"></i></div>
                    <div class="tutor-content">
                        <h4>Cours de français</h4>
                        <p>Étudiant étranger (B1).</p><span class="tag">Langue</span>
                    </div>
                </div>
                <div class="tutor-card">
                    <div class="tutor-icon icon-handi"><i class="fa-solid fa-hands-helping"></i></div>
                    <div class="tutor-content">
                        <h4>Secrétaire Examens</h4>
                        <p>Tiers temps requis.</p><span class="tag">Solidarité</span>
                    </div>
                </div>
                <div class="tutor-card">
                    <div class="tutor-icon icon-law"><i class="fa-solid fa-scale-balanced"></i></div>
                    <div class="tutor-content">
                        <h4>Aide Droit Civil</h4>
                        <p>Pour L1 en difficulté.</p><span class="tag">Mentorat</span>
                    </div>
                </div>
            </div>
        </div>
    </div>

    <script>
        var map; var mapInitialized = false;
        var layers = { urgency: new L.LayerGroup(), ecology: new L.LayerGroup(), covoit: new L.LayerGroup(), food: new L.LayerGroup(), event: new L.LayerGroup() };

        function toggleNotif() { const d = document.getElementById('notif-dropdown'); d.style.display = (d.style.display === 'flex') ? 'none' : 'flex'; }

        function initMap() {
            if (mapInitialized) return;
            // INIT DIRECTE SUR JEAN MACÉ (Plus de zoom/flyTo)
            map = L.map('map-container', { zoomControl: false }).setView([48.1147, -1.6685], 15);
            L.tileLayer('https://{s}.basemaps.cartocdn.com/rastertiles/voyager/{z}/{x}/{y}{r}.png', { attribution: '', maxZoom: 19 }).addTo(map);

            function createPin(color, iconClass) {
                const colorMap = {
                    'green': '#A8E6CF', // Pastel Green
                    'red': '#FF8B94',   // Pastel Red
                    'blue': '#BAE1FF',  // Pastel Blue
                    'yellow': '#FFEE93', // Pastel Yellow
                    'orange': '#FFD3B6', // Pastel Orange
                    'pink': '#e0bbe4',   // Pastel Purple
                    'purple': '#e0bbe4'
                };
                const bg = colorMap[color] || color; // Fallback
                return L.divIcon({
                    className: 'custom-pin pin-' + color,
                    html: `<div class="pin-inner" style="background: ${bg};"><div class="pin-content-rotate"><i class="${iconClass}"></i></div></div>`,
                    iconSize: [45, 45],
                    iconAnchor: [22, 45],
                    popupAnchor: [0, -50]
                });
            }
            // Standardize Small Pins (Reverted to standard size alias)
            function createSmallPin(color, iconClass) {
                return createPin(color, iconClass);
            }

            // Infrastructure Pins (30x30) - Specifically for purely functional/infra items
            function createInfraPin(color, iconClass) {
                const colorMap = {
                    'green': '#A8E6CF',
                    'red': '#FF8B94',
                    'blue': '#BAE1FF',
                    'yellow': '#FFEE93',
                    'orange': '#FFD3B6',
                    'purple': '#e0bbe4'
                };
                const bg = colorMap[color] || color;
                return L.divIcon({
                    className: 'custom-pin pin-' + color,
                    html: `<div class="pin-inner" style="background: ${bg}; width:30px; height:30px;"><div class="pin-content-rotate" style="width:30px; height:30px; line-height:30px;"><i class="${iconClass}" style="font-size:0.8rem;"></i></div></div>`,
                    iconSize: [30, 30],
                    iconAnchor: [15, 30],
                    popupAnchor: [0, -35]
                });
            }

            const ecoIcon = createSmallPin('green', 'fa-solid fa-leaf');
            const foodIcon = createSmallPin('orange', 'fa-solid fa-utensils');
            const eventIcon = createSmallPin('yellow', 'fa-regular fa-calendar');
            const actionIcon = createSmallPin('blue', 'fa-solid fa-hand-holding-heart');
            const urgenceIcon = createSmallPin('red', 'fa-solid fa-triangle-exclamation');
            const covoitIcon = createSmallPin('blue', 'fa-solid fa-car');

            // --- PINS RECYCLAGE & SOLIDAIRE (Icônes stables) ---
            // Emmaüs (Remplacé par icône verte Boutique)
            L.marker([48.1220, -1.698], { icon: ecoIcon })
                .bindPopup("<b>Emmaüs</b><br>Collecte Vêtements & Objets.<br><i>Partenaire Solidaire</i>").addTo(layers.ecology);

            // Croix Rouge (Modifié : Vert Eco, Petit Pin)
            L.marker([48.1160, -1.705], { icon: ecoIcon })
                .bindPopup("<b>Croix Rouge</b><br>Vesti-Boutique Solidaire.").addTo(layers.ecology);

            L.marker([48.1140, -1.700], { icon: ecoIcon }).bindPopup("<b>Ressourcerie</b><br>Objets occasion & Déco.").addTo(layers.ecology);
            L.marker([48.1180, -1.702], { icon: ecoIcon }).bindPopup("<b>Atelier Vélo</b><br>Réparation participative.").addTo(layers.ecology);

            // --- NOUVEAUX PARTENAIRES ECO ---
            L.marker([48.1155, -1.690], { icon: ecoIcon })
                .bindPopup("<b>Les Cols Verts</b><br>Atelier agriculture urbaine.<br><i>Mardi & Jeudi</i>").addTo(layers.ecology);

            L.marker([48.1235, -1.685], { icon: ecoIcon })
                .bindPopup("<b>La Belle Déchette</b><br>Ressourcerie & Boutique Solidaire.<br><i>Ouvert Mer-Sam</i>").addTo(layers.ecology);

            // Petits points Tri / Compost
            L.marker([48.1200, -1.704], { icon: createSmallPin('green', 'fa-solid fa-trash-can-arrow-up') }).bindPopup("<b>Tri Verre/Papier</b>").addTo(layers.ecology);
            L.marker([48.1210, -1.703], { icon: createSmallPin('green', 'fa-solid fa-trash-can-arrow-up') }).bindPopup("<b>Tri Plastique</b>").addTo(layers.ecology);
            L.marker([48.1190, -1.698], { icon: createSmallPin('green', 'fa-solid fa-leaf') }).bindPopup("<b>Composteur</b>").addTo(layers.ecology);
            L.marker([48.1185, -1.705], { icon: createSmallPin('green', 'fa-solid fa-leaf') }).bindPopup("<b>Composteur</b>").addTo(layers.ecology);

            // --- PINS COVOITURAGE (Détails trajets) ---
            L.marker([48.1190, -1.701], { icon: covoitIcon })
                .bindPopup("<b>Villejean <i class='fa-solid fa-arrow-right'></i> Beaulieu</b><br>Départ : 14h00<br>Conducteur : Maxime<br><button class='btn-covoit-contact' onclick='openEmailModal()'>Contacter</button>")
                .addTo(layers.covoit);

            L.marker([48.1130, -1.660], { icon: covoitIcon })
                .bindPopup("<b>Cesson <i class='fa-solid fa-arrow-right'></i> Rennes 1</b><br>Demain 08h00<br>Conductrice : Sarah<br><button class='btn-covoit-contact' onclick='openEmailModal()'>Contacter</button>")
                .addTo(layers.covoit);

            // --- PINS ÉVÈNEMENTS (Détaillés) ---
            // Concert
            L.marker([48.1185, -1.703], { icon: eventIcon })
                .bindPopup("<b>Concert Rock au Diapason</b><br>Artiste : <i>The Wombats</i><br>Horaire : 20h30").addTo(layers.event);

            // Job Dating
            L.marker([48.1210, -1.700], { icon: eventIcon })
                .bindPopup("<b>Job Dating Administration</b><br>Présents : DGFIP, Admin Centrale, INSP.<br>Horaire : 14h - 18h").addTo(layers.event);

            // Conférence
            L.marker([48.1192, -1.699], { icon: eventIcon })
                .bindPopup("<b>Conférence : Territoires & Numérique</b><br>Par Claire Visier et Sandrine Turgis.<br>Horaire : 18h00").addTo(layers.event);

            // --- URGENCES ---
            L.marker([48.1195, -1.702], { icon: createPin('red', 'fa-solid fa-wheelchair') }).bindPopup("<b>Panne Ascenseur</b>").addTo(layers.urgency);

            // --- PINGS JEAN MACÉ (NOUVELLES COORDONNÉES) ---
            var jmLat = 48.11799385891592;
            var jmLng = -1.6699526792875967;


            layers.event.addLayer(L.marker([jmLat + 0.0001, jmLng + 0.0002], { icon: eventIcon }).bindPopup("<b>Conférence Science Po</b><br>La sécurité et la démocratie locale<br>Animée par Sandrine Turgis<br>Amphi 2 - 14h00"));

            layers.event.addLayer(L.marker([jmLat - 0.0001, jmLng - 0.0002], { icon: eventIcon }).bindPopup("<b>Consultation Doyen</b><br>Avec les services de la faculté<br>Salle du Conseil - Mercredi 10h"));

            layers.ecology.addLayer(L.marker([jmLat + 0.0002, jmLng - 0.0001], { icon: ecoIcon }).bindPopup("<b>Sensibilisation Biodiversité</b><br>Collectif Les Cols Verts<br>Hall Principal - Jeudi 12h-14h"));

            // --- NOUVEAUX PINGS ECO JEAN MACÉ ---
            layers.ecology.addLayer(L.marker([jmLat + 0.00005, jmLng - 0.00005], { icon: createSmallPin('green', 'fa-solid fa-trash-can-arrow-up') }).bindPopup("<b>Bac de Tri</b><br>Hall Principal"));
            // Ajout composteur près du jardin
            layers.ecology.addLayer(L.marker([jmLat - 0.00005, jmLng + 0.00005], { icon: createInfraPin('green', 'fa-solid fa-leaf') }).bindPopup("<b>Composteur</b><br>Jardin Intérieur"));
            layers.ecology.addLayer(L.marker([jmLat + 0.0001, jmLng + 0.0001], { icon: createSmallPin('green', 'fa-solid fa-shirt') }).bindPopup("<b>Borne Relais</b><br>Vêtements"));

            // --- DATA EXISTANTE ---
            // Food
            layers.food.addLayer(L.marker([48.119, -1.699], { icon: foodIcon }).bindPopup("<b>RU Métronome</b><br>Menu: Pâtes Bolo / Steak Frites"));
            layers.food.addLayer(L.marker([48.120, -1.700], { icon: foodIcon }).bindPopup("<b>Crous Market Hall B</b><br>Menu: Sandwichs / Salades"));
            layers.food.addLayer(L.marker([48.117, -1.685], { icon: foodIcon }).bindPopup("<b>L'Astrolabe</b><br>Menu: Pâtes Fraîches / Grillades"));

            map.addLayer(layers.ecology); map.addLayer(layers.covoit); map.addLayer(layers.urgency); map.addLayer(layers.food); map.addLayer(layers.event);

            // Auto-center on all markers
            var allGroups = L.featureGroup([layers.ecology, layers.covoit, layers.urgency, layers.food, layers.event]);
            map.fitBounds(allGroups.getBounds(), { padding: [50, 50] });

            mapInitialized = true;
        }

        // --- SIGNALEMENT VIVANT (Ajout dynamique au layer Urgency) ---
        function submitReport(type) {
            alert("Signalement '" + type + "' transmis aux équipes.");

            if (map) {
                // Création d'un ping Urgence (Rouge) à une position aléatoire proche pour la démo
                var lat = 48.119 + (Math.random() - 0.5) * 0.005;
                var lng = -1.701 + (Math.random() - 0.5) * 0.005;

                var newMarker = L.marker([lat, lng], {
                    icon: L.divIcon({
                        className: 'custom-pin pin-red',
                        html: `<div class="pin-inner"><div class="pin-content-rotate"><i class="fa-solid fa-triangle-exclamation"></i></div></div>`,
                        iconSize: [45, 45], iconAnchor: [22, 45], popupAnchor: [0, -50]
                    })
                });

                // Ajout au layer Urgency et ouverture
                newMarker.bindPopup("<b>" + type + "</b><br>Signalé à l'instant.").addTo(layers.urgency);
                newMarker.openPopup();

                // Si le filtre Urgency n'est pas actif, on pourrait forcer l'affichage, 
                // mais ici on suppose que l'utilisateur veut voir son ping.
                map.addLayer(layers.urgency);
            }
            closeModal('report-modal');
        }

        function filterMap(type, el) {
            document.querySelectorAll('.filter-chip').forEach(c => c.classList.remove('active')); el.classList.add('active');
            map.eachLayer(l => { if (l instanceof L.LayerGroup && l !== map) map.removeLayer(l); });
            if (type === 'all') { map.addLayer(layers.ecology); map.addLayer(layers.covoit); map.addLayer(layers.urgency); map.addLayer(layers.food); map.addLayer(layers.event); }
            else if (layers[type]) map.addLayer(layers[type]);
        }

        function openOfferDetail(title, partner, price, desc, code, i, c, b, imgUrl) {
            document.getElementById('offer-title-txt').innerText = title;
            document.getElementById('offer-partner-txt').innerText = partner;
            document.getElementById('offer-desc-txt').innerText = desc;
            document.getElementById('offer-code-txt').innerText = code;
            if (imgUrl) document.getElementById('offer-img-src').src = imgUrl;
            document.getElementById('offer-modal').style.display = 'flex';
        }

        function closeModal(id) { document.getElementById(id).style.display = 'none'; }
        function openCalendarModal() { document.getElementById('calendar-modal').style.display = 'flex'; }
        function openEventsModal() { document.getElementById('events-modal').style.display = 'flex'; }
        function openCovoitModal() { document.getElementById('covoit-modal').style.display = 'flex'; }
        function openEmailModal() { document.getElementById('email-modal').style.display = 'flex'; }
        function openDocsModal() { document.getElementById('docs-modal').style.display = 'flex'; }
        function openReportModal() { document.getElementById('report-modal').style.display = 'flex'; }
        function openIzlyModal() { document.getElementById('izly-modal').style.display = 'flex'; }
        function openBookingModal() { document.getElementById('booking-modal').style.display = 'flex'; }
        function openTutoratModal() { document.getElementById('tutorat-modal').style.display = 'flex'; }
        function openDemarchesModal() { document.getElementById('demarches-modal').style.display = 'flex'; }
        function openAffluenceModal(p) { document.getElementById('affluence-modal').style.display = 'flex'; }
        function submitAffluence() {
            var val = document.getElementById('affluence-range').value;
            alert('Merci ! Affluence notée : ' + val + '/10');
            closeModal('affluence-modal');
        }
        function switchCovoitTab(t) {
            document.getElementById('tab-btn-campus').classList.toggle('active', t === 'campus');
            document.getElementById('tab-btn-blabla').classList.toggle('active', t === 'blabla');
            document.getElementById('covoit-campus-view').style.display = (t === 'campus' ? 'block' : 'none');
            document.getElementById('covoit-blabla-view').style.display = (t === 'blabla' ? 'block' : 'none');
        }

        // Logic Booking
        let currentRoom = "";
        var currentStep = 0;

        function slideTo(step) {
            currentStep = step;
            document.getElementById('booking-slider-track').style.transform = `translateX(-${step * 33.333}%)`;
        }

        function selectRoom(room) {
            currentRoom = room;
            document.getElementById('selected-room-name').innerText = room;
            slideTo(1); // Go to Time Selection
        }

        function goToConfirmation() {
            var week = document.getElementById('booking-week').value;
            var day = document.getElementById('booking-day').value;
            var slot = document.querySelector('input[name="slot"]:checked').value;

            document.getElementById('conf-room').innerText = currentRoom;
            document.getElementById('conf-date').innerText = week + " - " + day;
            document.getElementById('conf-time').innerText = slot;

            slideTo(2); // Go to Confirmation (Step 3)
        }

        // Deprecated but kept for safety
        function openConfirmBooking(room) { selectRoom(room); document.getElementById('booking-modal').style.display = 'flex'; }
        function closeConfirmBooking() { }

        function finalizeBooking() {
            alert('✅ Réservation validée avec succès !');
            closeModal('booking-modal');
        }

        function switchTab(tabId, navElement) {
            document.querySelectorAll('.tab-content').forEach(c => c.classList.remove('active'));
            document.querySelectorAll('.nav-item').forEach(i => i.classList.remove('active'));
            document.getElementById('tab-' + tabId).classList.add('active');
            if (navElement) navElement.classList.add('active');

            const homeHeader = document.getElementById('home-header-elements');
            const simpleHeader = document.getElementById('simple-header-title');
            if (tabId === 'home') { homeHeader.style.display = 'block'; simpleHeader.style.display = 'none'; }
            else { homeHeader.style.display = 'none'; simpleHeader.style.display = 'block'; }

            // Zoom Effect Reset (SUPPRIMÉ - Juste refresh layout)
            if (tabId === 'map') {
                initMap(); // FIX: Initialize map if not already done
                setTimeout(() => {
                    if (map) map.invalidateSize();
                }, 100);
            }
        }
    </script>
    </script>
</body>

</html>
