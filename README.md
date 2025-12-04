<!DOCTYPE html>
<html lang="ru">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>ВИБР - ремонт бытовой техники в Архангельске | Сервисный центр</title>
    <meta name="description" content="Профессиональный ремонт бытовой техники в Архангельске. Холодильники, стиральные машины, телевизоры, компьютеры. Гарантия 1 год. Выезд за 60 минут.">
    <meta name="keywords" content="ремонт техники Архангельск, сервисный центр, починить холодильник, ремонт стиральных машин, компьютерная помощь, мастер по ремонту, ВИБР">
    <meta name="author" content="ВИБР Сервис">
    <link rel="canonical" href="https://vibr-arh.ru">
    
    <!-- Open Graph / Facebook -->
    <meta property="og:type" content="website">
    <meta property="og:url" content="https://vibr-arh.ru/">
    <meta property="og:title" content="ВИБР - ремонт бытовой техники в Архангельске">
    <meta property="og:description" content="Профессиональный ремонт бытовой техники в Архангельске. Гарантия 1 год. Выезд за 60 минут.">
    <meta property="og:image" content="https://vibr-arh.ru/images/og-image.jpg">
    
    <!-- Twitter -->
    <meta property="twitter:card" content="summary_large_image">
    <meta property="twitter:url" content="https://vibr-arh.ru/">
    <meta property="twitter:title" content="ВИБР - ремонт бытовой техники в Архангельске">
    <meta property="twitter:description" content="Профессиональный ремонт бытовой техники в Архангельске. Гарантия 1 год. Выезд за 60 минут.">
    <meta property="twitter:image" content="https://vibr-arh.ru/images/og-image.jpg">
    
    <!-- Структурированные данные -->
    <script type="application/ld+json">
    {
        "@context": "https://schema.org",
        "@type": "LocalBusiness",
        "name": "ВИБР Сервис",
        "image": "https://vibr-arh.ru/images/logo.jpg",
        "description": "Профессиональный ремонт бытовой техники в Архангельске",
        "address": {
            "@type": "PostalAddress",
            "streetAddress": "ул. Гагарина, д. 51",
            "addressLocality": "Архангельск",
            "postalCode": "163000",
            "addressCountry": "RU"
        },
        "geo": {
            "@type": "GeoCoordinates",
            "latitude": 64.5393,
            "longitude": 40.5189
        },
        "url": "https://vibr-arh.ru",
        "telephone": "+78182501234",
        "openingHours": "Mo-Su 08:00-22:00",
        "priceRange": "₽₽",
        "serviceArea": {
            "@type": "GeoCircle",
            "geoMidpoint": {
                "@type": "GeoCoordinates",
                "latitude": 64.5393,
                "longitude": 40.5189
            },
            "geoRadius": "20000"
        },
        "hasOfferCatalog": {
            "@type": "OfferCatalog",
            "name": "Услуги по ремонту техники",
            "itemListElement": [
                {
                    "@type": "Offer",
                    "itemOffered": {
                        "@type": "Service",
                        "name": "Ремонт холодильников"
                    }
                },
                {
                    "@type": "Offer",
                    "itemOffered": {
                        "@type": "Service",
                        "name": "Ремонт стиральных машин"
                    }
                },
                {
                    "@type": "Offer",
                    "itemOffered": {
                        "@type": "Service",
                        "name": "Ремонт телевизоров"
                    }
                },
                {
                    "@type": "Offer",
                    "itemOffered": {
                        "@type": "Service",
                        "name": "Ремонт компьютеров"
                    }
                }
            ]
        }
    }
    </script>
    
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700&display=swap" rel="stylesheet">
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Inter', sans-serif;
        }
        
        :root {
            --primary: #1a1f36;
            --secondary: #4a5568;
            --accent: #2d3748;
            --highlight: #e2e8f0;
            --gold: #d4af37;
            --light: #f7fafc;
            --text: #2d3748;
            --text-light: #718096;
            --success: #38a169;
            --error: #e53e3e;
        }
        
        body {
            line-height: 1.6;
            color: var(--text);
            background-color: var(--light);
            overflow-x: hidden;
        }
        
        .container {
            width: 100%;
            max-width: 1200px;
            margin: 0 auto;
            padding: 0 20px;
        }
        
        img {
            max-width: 100%;
            height: auto;
            display: block;
        }
        
        /* Header */
        header {
            background-color: rgba(255, 255, 255, 0.98);
            backdrop-filter: blur(10px);
            position: fixed;
            top: 0;
            left: 0;
            right: 0;
            z-index: 1000;
            transition: all 0.3s ease;
            border-bottom: 1px solid rgba(0,0,0,0.05);
            box-shadow: 0 2px 20px rgba(0,0,0,0.05);
        }
        
        .header-container {
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding: 15px 0;
        }
        
        .logo {
            display: flex;
            align-items: center;
            cursor: pointer;
            z-index: 1001;
            text-decoration: none;
        }
        
        .logo-icon {
            width: 40px;
            height: 40px;
            background: linear-gradient(135deg, var(--primary) 0%, var(--accent) 100%);
            border-radius: 10px;
            display: flex;
            align-items: center;
            justify-content: center;
            margin-right: 10px;
            position: relative;
            overflow: hidden;
        }
        
        .logo-icon:before {
            content: '';
            position: absolute;
            width: 100%;
            height: 100%;
            background: linear-gradient(45deg, transparent 30%, rgba(255,255,255,0.1) 50%, transparent 70%);
            animation: shine 3s infinite linear;
        }
        
        @keyframes shine {
            0% { transform: translateX(-100%); }
            100% { transform: translateX(100%); }
        }
        
        .logo-text {
            font-size: 1.5rem;
            font-weight: 700;
            color: var(--primary);
            letter-spacing: 1px;
        }
        
        .logo-text span {
            color: var(--gold);
        }
        
        /* Мобильное меню */
        .menu-toggle {
            display: none;
            flex-direction: column;
            justify-content: space-between;
            width: 30px;
            height: 21px;
            background: transparent;
            border: none;
            cursor: pointer;
            z-index: 1001;
            padding: 0;
        }
        
        .menu-toggle span {
            display: block;
            height: 3px;
            width: 100%;
            background-color: var(--primary);
            border-radius: 3px;
            transition: all 0.3s ease;
        }
        
        nav {
            display: flex;
            align-items: center;
        }
        
        nav ul {
            display: flex;
            list-style: none;
        }
        
        nav ul li {
            margin-left: 25px;
        }
        
        nav ul li a {
            text-decoration: none;
            color: var(--text);
            font-weight: 500;
            transition: color 0.3s;
            position: relative;
            font-size: 0.95rem;
            padding: 5px 0;
        }
        
        nav ul li a:hover {
            color: var(--gold);
        }
        
        nav ul li a:after {
            content: '';
            position: absolute;
            width: 0;
            height: 2px;
            bottom: -2px;
            left: 0;
            background-color: var(--gold);
            transition: width 0.3s;
        }
        
        nav ul li a:hover:after {
            width: 100%;
        }
        
        .contact-header {
            display: flex;
            align-items: center;
            margin-left: 25px;
        }
        
        .phone-number {
            font-weight: 600;
            font-size: 1rem;
            color: var(--primary);
            text-decoration: none;
            transition: color 0.3s;
        }
        
        .phone-number:hover {
            color: var(--gold);
        }
        
        .btn {
            display: inline-flex;
            align-items: center;
            justify-content: center;
            background: linear-gradient(135deg, var(--primary) 0%, var(--accent) 100%);
            color: white;
            padding: 12px 28px;
            border-radius: 30px;
            text-decoration: none;
            font-weight: 500;
            transition: all 0.3s;
            border: none;
            cursor: pointer;
            box-shadow: 0 4px 15px rgba(26, 31, 54, 0.15);
            position: relative;
            overflow: hidden;
        }
        
        .btn:before {
            content: '';
            position: absolute;
            top: 0;
            left: -100%;
            width: 100%;
            height: 100%;
            background: linear-gradient(90deg, transparent, rgba(255,255,255,0.2), transparent);
            transition: left 0.5s;
        }
        
        .btn:hover:before {
            left: 100%;
        }
        
        .btn:hover {
            transform: translateY(-3px);
            box-shadow: 0 8px 20px rgba(26, 31, 54, 0.25);
        }
        
        .btn:active {
            transform: translateY(-1px);
        }
        
        .btn-outline {
            background: transparent;
            border: 1px solid var(--primary);
            color: var(--primary);
        }
        
        .btn-outline:hover {
            background: var(--primary);
            color: white;
        }
        
        .btn-light {
            background: white;
            color: var(--primary);
        }
        
        .btn-light:hover {
            background: var(--light);
        }
        
        .btn:disabled {
            opacity: 0.7;
            cursor: not-allowed;
            transform: none;
        }
        
        .loading-spinner {
            display: inline-block;
            width: 20px;
            height: 20px;
            border: 3px solid rgba(255,255,255,0.3);
            border-radius: 50%;
            border-top-color: white;
            animation: spin 1s ease-in-out infinite;
            margin-right: 8px;
        }
        
        @keyframes spin {
            to { transform: rotate(360deg); }
        }
        
        .form-loading .loading-spinner {
            display: inline-block;
        }
        
        /* Hero Section */
        .hero {
            padding: 150px 0 80px;
            background: linear-gradient(135deg, var(--light) 0%, #edf2f7 100%);
            position: relative;
            overflow: hidden;
        }
        
        .hero:before {
            content: '';
            position: absolute;
            width: 500px;
            height: 500px;
            border-radius: 50%;
            background: linear-gradient(135deg, rgba(212, 175, 55, 0.1) 0%, rgba(212, 175, 55, 0.05) 100%);
            top: -250px;
            right: -250px;
        }
        
        .hero:after {
            content: '';
            position: absolute;
            width: 300px;
            height: 300px;
            border-radius: 50%;
            background: linear-gradient(135deg, rgba(26, 31, 54, 0.05) 0%, rgba(26, 31, 54, 0.02) 100%);
            bottom: -150px;
            left: -150px;
        }
        
        .hero-container {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 40px;
            align-items: center;
        }
        
        .hero-content h1 {
            font-size: 2.5rem;
            font-weight: 700;
            line-height: 1.2;
            margin-bottom: 20px;
            color: var(--primary);
        }
        
        .hero-content h1 span {
            color: var(--gold);
            position: relative;
        }
        
        .hero-content h1 span:after {
            content: '';
            position: absolute;
            width: 100%;
            height: 8px;
            bottom: 5px;
            left: 0;
            background-color: rgba(212, 175, 55, 0.2);
            z-index: -1;
        }
        
        .hero-content p {
            font-size: 1.1rem;
            color: var(--text-light);
            margin-bottom: 30px;
            max-width: 500px;
        }
        
        .hero-image {
            position: relative;
        }
        
        .hero-image img {
            width: 100%;
            border-radius: 12px;
            box-shadow: 0 20px 40px rgba(0,0,0,0.1);
        }
        
        .floating-card {
            position: absolute;
            background: white;
            padding: 15px;
            border-radius: 10px;
            box-shadow: 0 10px 30px rgba(0,0,0,0.1);
            display: flex;
            align-items: center;
            animation: float 6s ease-in-out infinite;
            z-index: 2;
        }
        
        .floating-card:nth-child(1) {
            top: 15px;
            right: -15px;
            animation-delay: 0s;
        }
        
        .floating-card:nth-child(2) {
            bottom: 30px;
            left: -15px;
            animation-delay: 2s;
        }
        
        @keyframes float {
            0%, 100% { transform: translateY(0); }
            50% { transform: translateY(-15px); }
        }
        
        .floating-card i {
            font-size: 1.5rem;
            color: var(--gold);
            margin-right: 10px;
        }
        
        .floating-card h4 {
            font-size: 0.9rem;
            margin-bottom: 5px;
        }
        
        .floating-card p {
            font-size: 0.8rem;
            color: var(--text-light);
        }
        
        /* Trust Indicators */
        .trust {
            padding: 50px 0;
            background-color: white;
        }
        
        .trust-container {
            display: grid;
            grid-template-columns: repeat(4, 1fr);
            gap: 20px;
        }
        
        .trust-item {
            text-align: center;
            padding: 25px 15px;
            border-radius: 12px;
            transition: transform 0.3s, box-shadow 0.3s;
            background: white;
            border: 1px solid rgba(0,0,0,0.05);
        }
        
        .trust-item:hover {
            transform: translateY(-10px);
            box-shadow: 0 15px 30px rgba(0,0,0,0.1);
        }
        
        .trust-item i {
            font-size: 2rem;
            color: var(--gold);
            margin-bottom: 15px;
        }
        
        .trust-item h3 {
            font-size: 1.2rem;
            margin-bottom: 10px;
            color: var(--primary);
        }
        
        .trust-item p {
            color: var(--text-light);
            font-size: 0.9rem;
        }
        
        /* Services */
        .services {
            padding: 80px 0;
            background-color: var(--light);
        }
        
        .section-title {
            text-align: center;
            margin-bottom: 50px;
        }
        
        .section-title h2 {
            font-size: 2rem;
            color: var(--primary);
            margin-bottom: 15px;
            position: relative;
            display: inline-block;
        }
        
        .section-title h2:after {
            content: '';
            position: absolute;
            width: 80px;
            height: 3px;
            background-color: var(--gold);
            bottom: -10px;
            left: 50%;
            transform: translateX(-50%);
        }
        
        .section-title p {
            color: var(--text-light);
            max-width: 600px;
            margin: 20px auto 0;
            font-size: 1rem;
        }
        
        .services-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
            gap: 25px;
        }
        
        .service-card {
            background-color: white;
            border-radius: 12px;
            overflow: hidden;
            box-shadow: 0 10px 30px rgba(0,0,0,0.05);
            transition: all 0.3s;
            position: relative;
            z-index: 1;
        }
        
        .service-card:before {
            content: '';
            position: absolute;
            top: 0;
            left: 0;
            right: 0;
            height: 5px;
            background: linear-gradient(90deg, var(--primary) 0%, var(--gold) 100%);
            z-index: 2;
        }
        
        .service-card:hover {
            transform: translateY(-10px);
            box-shadow: 0 20px 40px rgba(0,0,0,0.1);
        }
        
        .service-icon {
            background-color: var(--light);
            color: var(--primary);
            height: 100px;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 2.5rem;
        }
        
        .service-content {
            padding: 25px;
        }
        
        .service-content h3 {
            margin-bottom: 15px;
            color: var(--primary);
            font-size: 1.2rem;
        }
        
        .service-content p {
            color: var(--text-light);
            margin-bottom: 20px;
            font-size: 0.95rem;
        }
        
        .service-features {
            list-style: none;
            margin-top: 20px;
        }
        
        .service-features li {
            margin-bottom: 8px;
            display: flex;
            align-items: center;
            font-size: 0.9rem;
        }
        
        .service-features li i {
            color: var(--gold);
            margin-right: 8px;
            font-size: 0.8rem;
        }
        
        /* About Section */
        .about {
            padding: 80px 0;
            background-color: white;
        }
        
        .about-container {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 40px;
            align-items: center;
        }
        
        .about-image {
            position: relative;
        }
        
        .about-image img {
            width: 100%;
            border-radius: 12px;
            box-shadow: 0 20px 40px rgba(0,0,0,0.1);
        }
        
        .clients-badge {
            position: absolute;
            bottom: -15px;
            right: -15px;
            background: linear-gradient(135deg, var(--primary) 0%, var(--accent) 100%);
            color: white;
            width: 120px;
            height: 120px;
            border-radius: 50%;
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: center;
            text-align: center;
            box-shadow: 0 10px 30px rgba(26, 31, 54, 0.3);
            z-index: 2;
        }
        
        .clients-badge .number {
            font-size: 1.8rem;
            font-weight: 700;
            line-height: 1;
        }
        
        .clients-badge .text {
            font-size: 0.75rem;
            padding: 0 5px;
        }
        
        .about-content h2 {
            font-size: 1.8rem;
            color: var(--primary);
            margin-bottom: 20px;
        }
        
        .about-content p {
            margin-bottom: 20px;
            color: var(--text-light);
            font-size: 0.95rem;
        }
        
        .about-features {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 15px;
            margin-top: 25px;
        }
        
        .about-feature {
            display: flex;
            align-items: flex-start;
        }
        
        .about-feature i {
            color: var(--gold);
            margin-right: 12px;
            font-size: 1.3rem;
            margin-top: 5px;
        }
        
        .about-feature h4 {
            margin-bottom: 5px;
            color: var(--primary);
            font-size: 1rem;
        }
        
        .about-feature p {
            font-size: 0.85rem;
            margin-bottom: 0;
        }
        
        /* Business Section */
        .business {
            padding: 80px 0;
            background-color: var(--light);
        }
        
        .business-container {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 40px;
            align-items: center;
        }
        
        .business-image img {
            width: 100%;
            border-radius: 12px;
            box-shadow: 0 20px 40px rgba(0,0,0,0.1);
        }
        
        .business-content h2 {
            font-size: 1.8rem;
            color: var(--primary);
            margin-bottom: 20px;
        }
        
        .business-content p {
            margin-bottom: 20px;
            color: var(--text-light);
            font-size: 0.95rem;
        }
        
        .business-features {
            display: grid;
            grid-template-columns: 1fr;
            gap: 15px;
            margin-top: 25px;
        }
        
        .business-feature {
            display: flex;
            align-items: flex-start;
            background: white;
            padding: 18px;
            border-radius: 8px;
            box-shadow: 0 5px 15px rgba(0,0,0,0.05);
            transition: transform 0.3s;
        }
        
        .business-feature:hover {
            transform: translateX(5px);
        }
        
        .business-feature i {
            color: var(--gold);
            margin-right: 12px;
            font-size: 1.3rem;
            margin-top: 5px;
        }
        
        .business-feature h4 {
            margin-bottom: 5px;
            color: var(--primary);
            font-size: 1rem;
        }
        
        .business-feature p {
            font-size: 0.85rem;
            margin-bottom: 0;
        }
        
        /* Process */
        .process {
            padding: 80px 0;
            background-color: white;
        }
        
        .process-steps {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
            gap: 25px;
            margin-top: 40px;
        }
        
        .process-step {
            text-align: center;
            padding: 30px 15px;
            position: relative;
        }
        
        .step-number {
            width: 50px;
            height: 50px;
            background: linear-gradient(135deg, var(--primary) 0%, var(--accent) 100%);
            color: white;
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            font-weight: 700;
            font-size: 1.1rem;
            margin: 0 auto 20px;
            position: relative;
            z-index: 2;
        }
        
        .process-step:not(:last-child):after {
            content: '';
            position: absolute;
            top: 50%;
            right: -25px;
            width: 50px;
            height: 2px;
            background-color: var(--highlight);
            z-index: 1;
        }
        
        .step-icon {
            font-size: 2rem;
            color: var(--gold);
            margin-bottom: 15px;
        }
        
        .process-step h3 {
            margin-bottom: 12px;
            color: var(--primary);
            font-size: 1.1rem;
        }
        
        .process-step p {
            font-size: 0.9rem;
        }
        
        /* CTA */
        .cta {
            padding: 80px 0;
            background: linear-gradient(135deg, var(--primary) 0%, var(--accent) 100%);
            color: white;
            text-align: center;
            position: relative;
            overflow: hidden;
        }
        
        .cta:before {
            content: '';
            position: absolute;
            width: 300px;
            height: 300px;
            border-radius: 50%;
            background: rgba(255,255,255,0.05);
            top: -150px;
            right: -150px;
        }
        
        .cta:after {
            content: '';
            position: absolute;
            width: 200px;
            height: 200px;
            border-radius: 50%;
            background: rgba(255,255,255,0.03);
            bottom: -100px;
            left: -100px;
        }
        
        .cta h2 {
            font-size: 2rem;
            margin-bottom: 20px;
            position: relative;
            z-index: 1;
        }
        
        .cta p {
            max-width: 700px;
            margin: 0 auto 30px;
            font-size: 1.1rem;
            opacity: 0.9;
            position: relative;
            z-index: 1;
        }
        
        /* Contact */
        .contact {
            padding: 80px 0;
            background-color: var(--light);
        }
        
        .contact-container {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 40px;
        }
        
        .contact-info h3 {
            font-size: 1.5rem;
            color: var(--primary);
            margin-bottom: 25px;
        }
        
        .contact-item {
            display: flex;
            margin-bottom: 25px;
        }
        
        .contact-item i {
            color: var(--gold);
            margin-right: 15px;
            font-size: 1.3rem;
            margin-top: 5px;
        }
        
        .contact-form {
            background-color: white;
            padding: 30px;
            border-radius: 12px;
            box-shadow: 0 10px 30px rgba(0,0,0,0.05);
            position: relative;
        }
        
        .honeypot {
            position: absolute;
            left: -9999px;
            opacity: 0;
            height: 0;
        }
        
        .form-group {
            margin-bottom: 20px;
        }
        
        .form-group label {
            display: block;
            margin-bottom: 8px;
            font-weight: 500;
            color: var(--primary);
            font-size: 0.95rem;
        }
        
        .form-control {
            width: 100%;
            padding: 14px 16px;
            border: 1px solid var(--highlight);
            border-radius: 8px;
            font-size: 1rem;
            transition: all 0.3s;
            background-color: white;
        }
        
        .form-control:focus {
            border-color: var(--gold);
            outline: none;
            box-shadow: 0 0 0 3px rgba(212, 175, 55, 0.1);
        }
        
        .form-control.error {
            border-color: var(--error);
        }
        
        .error-message {
            color: var(--error);
            font-size: 0.85rem;
            margin-top: 5px;
            display: none;
        }
        
        .form-control.error + .error-message {
            display: block;
        }
        
        textarea.form-control {
            min-height: 140px;
            resize: vertical;
        }
        
        /* Map */
        .map-container {
            margin-top: 30px;
            border-radius: 12px;
            overflow: hidden;
            box-shadow: 0 10px 30px rgba(0,0,0,0.1);
            height: 300px;
            background-color: var(--highlight);
            position: relative;
        }
        
        #map {
            width: 100%;
            height: 100%;
        }
        
        .map-overlay {
            position: absolute;
            top: 0;
            left: 0;
            right: 0;
            bottom: 0;
            display: flex;
            align-items: center;
            justify-content: center;
            background: rgba(255,255,255,0.9);
            z-index: 10;
        }
        
        .map-overlay.hidden {
            display: none;
        }
        
        /* Modal */
        .modal {
            display: none;
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background-color: rgba(0,0,0,0.7);
            z-index: 2000;
            align-items: center;
            justify-content: center;
            opacity: 0;
            transition: opacity 0.3s;
        }
        
        .modal.active {
            display: flex;
            opacity: 1;
        }
        
        .modal-content {
            background: white;
            padding: 30px;
            border-radius: 12px;
            max-width: 500px;
            width: 90%;
            position: relative;
            transform: translateY(20px);
            transition: transform 0.3s;
        }
        
        .modal.active .modal-content {
            transform: translateY(0);
        }
        
        .modal-close {
            position: absolute;
            top: 15px;
            right: 15px;
            background: none;
            border: none;
            font-size: 1.5rem;
            cursor: pointer;
            color: var(--text-light);
        }
        
        .modal-close:hover {
            color: var(--primary);
        }
        
        /* Success Message */
        .success-message {
            display: none;
            padding: 20px;
            background-color: rgba(56, 161, 105, 0.1);
            border: 1px solid var(--success);
            border-radius: 8px;
            color: var(--success);
            margin-top: 20px;
            text-align: center;
        }
        
        .success-message.active {
            display: block;
            animation: fadeIn 0.5s;
        }
        
        @keyframes fadeIn {
            from { opacity: 0; }
            to { opacity: 1; }
        }
        
        /* Online Chat */
        .chat-widget {
            position: fixed;
            bottom: 30px;
            right: 30px;
            z-index: 1000;
        }
        
        .chat-button {
            width: 60px;
            height: 60px;
            border-radius: 50%;
            background: linear-gradient(135deg, var(--primary) 0%, var(--accent) 100%);
            color: white;
            border: none;
            cursor: pointer;
            box-shadow: 0 5px 20px rgba(26, 31, 54, 0.3);
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 1.5rem;
            transition: transform 0.3s;
        }
        
        .chat-button:hover {
            transform: scale(1.1);
        }
        
        .chat-button .badge {
            position: absolute;
            top: -5px;
            right: -5px;
            background-color: var(--error);
            color: white;
            border-radius: 50%;
            width: 20px;
            height: 20px;
            font-size: 0.7rem;
            display: flex;
            align-items: center;
            justify-content: center;
        }
        
        .chat-popup {
            position: absolute;
            bottom: 70px;
            right: 0;
            width: 350px;
            background: white;
            border-radius: 12px;
            box-shadow: 0 10px 30px rgba(0,0,0,0.2);
            display: none;
            flex-direction: column;
            overflow: hidden;
        }
        
        .chat-popup.active {
            display: flex;
            animation: slideUp 0.3s;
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
        
        .chat-header {
            background: linear-gradient(135deg, var(--primary) 0%, var(--accent) 100%);
            color: white;
            padding: 15px;
            display: flex;
            justify-content: space-between;
            align-items: center;
        }
        
        .chat-body {
            padding: 15px;
            height: 300px;
            overflow-y: auto;
        }
        
        .chat-message {
            margin-bottom: 15px;
            padding: 10px 15px;
            border-radius: 18px;
            max-width: 80%;
        }
        
        .chat-message.bot {
            background: var(--light);
            align-self: flex-start;
        }
        
        .chat-message.user {
            background: linear-gradient(135deg, var(--primary) 0%, var(--accent) 100%);
            color: white;
            align-self: flex-end;
            margin-left: auto;
        }
        
        .chat-input {
            padding: 15px;
            border-top: 1px solid var(--highlight);
            display: flex;
        }
        
        .chat-input input {
            flex: 1;
            padding: 10px;
            border: 1px solid var(--highlight);
            border-radius: 20px;
            margin-right: 10px;
        }
        
        /* Scroll to top button */
        .scroll-top {
            position: fixed;
            bottom: 100px;
            right: 30px;
            width: 50px;
            height: 50px;
            border-radius: 50%;
            background: linear-gradient(135deg, var(--primary) 0%, var(--accent) 100%);
            color: white;
            border: none;
            cursor: pointer;
            box-shadow: 0 5px 20px rgba(26, 31, 54, 0.3);
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 1.2rem;
            opacity: 0;
            visibility: hidden;
            transition: all 0.3s;
            z-index: 999;
        }
        
        .scroll-top.visible {
            opacity: 1;
            visibility: visible;
        }
        
        /* Cookie Consent */
        .cookie-consent {
            position: fixed;
            bottom: 0;
            left: 0;
            right: 0;
            background: var(--primary);
            color: white;
            padding: 20px;
            display: none;
            z-index: 2000;
            box-shadow: 0 -5px 20px rgba(0,0,0,0.2);
        }
        
        .cookie-consent.active {
            display: block;
            animation: slideInUp 0.5s;
        }
        
        @keyframes slideInUp {
            from {
                transform: translateY(100%);
            }
            to {
                transform: translateY(0);
            }
        }
        
        .cookie-content {
            display: flex;
            align-items: center;
            justify-content: space-between;
            max-width: 1200px;
            margin: 0 auto;
            padding: 0 20px;
        }
        
        .cookie-text {
            flex: 1;
            margin-right: 20px;
        }
        
        .cookie-text a {
            color: var(--gold);
            text-decoration: underline;
        }
        
        /* Footer */
        footer {
            background-color: var(--primary);
            color: white;
            padding: 60px 0 25px;
        }
        
        .footer-container {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(180px, 1fr));
            gap: 30px;
            margin-bottom: 40px;
        }
        
        .footer-column h3 {
            font-size: 1.1rem;
            margin-bottom: 20px;
            color: var(--gold);
        }
        
        .footer-column ul {
            list-style: none;
        }
        
        .footer-column ul li {
            margin-bottom: 10px;
        }
        
        .footer-column ul li a {
            color: rgba(255,255,255,0.7);
            text-decoration: none;
            transition: color 0.3s;
            font-size: 0.9rem;
        }
        
        .footer-column ul li a:hover {
            color: var(--gold);
        }
        
        .social-links {
            display: flex;
            margin-top: 15px;
        }
        
        .social-links a {
            display: flex;
            align-items: center;
            justify-content: center;
            width: 36px;
            height: 36px;
            background-color: rgba(255,255,255,0.1);
            border-radius: 50%;
            margin-right: 8px;
            color: white;
            text-decoration: none;
            transition: all 0.3s;
        }
        
        .social-links a:hover {
            background-color: var(--gold);
            transform: translateY(-3px);
        }
        
        .copyright {
            text-align: center;
            padding-top: 25px;
            border-top: 1px solid rgba(255,255,255,0.1);
            color: rgba(255,255,255,0.5);
            font-size: 0.85rem;
        }
        
        /* Мобильная адаптация */
        @media (max-width: 992px) {
            .hero-container, .contact-container, .about-container, .business-container {
                grid-template-columns: 1fr;
            }
            
            .trust-container {
                grid-template-columns: repeat(2, 1fr);
            }
            
            .process-steps {
                grid-template-columns: 1fr;
            }
            
            .process-step:not(:last-child):after {
                display: none;
            }
            
            .about-features {
                grid-template-columns: 1fr;
            }
            
            .floating-card {
                position: relative;
                margin-bottom: 15px;
                animation: none;
            }
            
            .floating-card:nth-child(1),
            .floating-card:nth-child(2) {
                position: relative;
                top: auto;
                right: auto;
                bottom: auto;
                left: auto;
            }
            
            .chat-widget {
                bottom: 20px;
                right: 20px;
            }
            
            .chat-popup {
                width: calc(100vw - 40px);
                right: -20px;
            }
            
            .scroll-top {
                bottom: 90px;
                right: 20px;
            }
        }
        
        @media (max-width: 768px) {
            .header-container {
                padding: 12px 0;
            }
            
            .menu-toggle {
                display: flex;
            }
            
            nav {
                position: fixed;
                top: 0;
                right: -100%;
                width: 80%;
                max-width: 300px;
                height: 100vh;
                background: white;
                flex-direction: column;
                justify-content: flex-start;
                align-items: flex-start;
                padding: 80px 30px 30px;
                box-shadow: -5px 0 15px rgba(0,0,0,0.1);
                transition: right 0.3s ease;
                z-index: 1000;
            }
            
            nav.active {
                right: 0;
            }
            
            nav ul {
                flex-direction: column;
                width: 100%;
            }
            
            nav ul li {
                margin: 0 0 20px 0;
                width: 100%;
            }
            
            nav ul li a {
                display: block;
                padding: 10px 0;
                font-size: 1.1rem;
            }
            
            .contact-header {
                margin-top: 15px;
                justify-content: flex-start;
                width: 100%;
                margin-left: 0;
            }
            
            .hero {
                padding: 120px 0 60px;
            }
            
            .hero-content h1 {
                font-size: 2rem;
            }
            
            .hero-content p {
                font-size: 1rem;
            }
            
            .services, .about, .business, .process, .cta, .contact {
                padding: 60px 0;
            }
            
            .section-title h2 {
                font-size: 1.8rem;
            }
            
            .section-title p {
                font-size: 0.95rem;
            }
            
            .services-grid {
                grid-template-columns: 1fr;
            }
            
            .trust-container {
                grid-template-columns: 1fr;
                gap: 15px;
            }
            
            .trust-item {
                padding: 20px 15px;
            }
            
            .service-icon {
                height: 80px;
                font-size: 2rem;
            }
            
            .service-content {
                padding: 20px;
            }
            
            .about-content h2, .business-content h2 {
                font-size: 1.6rem;
            }
            
            .clients-badge {
                width: 100px;
                height: 100px;
                bottom: -10px;
                right: -10px;
            }
            
            .clients-badge .number {
                font-size: 1.5rem;
            }
            
            .clients-badge .text {
                font-size: 0.65rem;
            }
            
            .process-step {
                padding: 25px 10px;
            }
            
            .cta h2 {
                font-size: 1.8rem;
            }
            
            .cta p {
                font-size: 1rem;
            }
            
            .contact-form {
                padding: 25px;
            }
            
            .cookie-content {
                flex-direction: column;
                text-align: center;
            }
            
            .cookie-text {
                margin-right: 0;
                margin-bottom: 15px;
            }
            
            .footer-container {
                grid-template-columns: 1fr;
                gap: 25px;
            }
        }
        
        @media (max-width: 480px) {
            .hero {
                padding: 100px 0 50px;
            }
            
            .hero-content h1 {
                font-size: 1.8rem;
            }
            
            .btn {
                padding: 10px 24px;
                font-size: 0.95rem;
            }
            
            .services, .about, .business, .process, .cta, .contact {
                padding: 50px 0;
            }
            
            .section-title h2 {
                font-size: 1.6rem;
            }
            
            .section-title {
                margin-bottom: 40px;
            }
            
            .service-content h3 {
                font-size: 1.1rem;
            }
            
            .about-content h2, .business-content h2 {
                font-size: 1.4rem;
            }
            
            .cta h2 {
                font-size: 1.6rem;
            }
            
            .cta p {
                font-size: 0.95rem;
            }
            
            .contact-form {
                padding: 20px;
            }
            
            .form-control {
                padding: 12px 14px;
            }
            
            .chat-button {
                width: 50px;
                height: 50px;
                font-size: 1.3rem;
            }
        }
        
        /* Print styles */
        @media print {
            header, .chat-widget, .scroll-top, .cta .btn, footer {
                display: none !important;
            }
            
            body {
                color: black;
                background: white;
            }
            
            .hero, .services, .about, .business, .process, .contact {
                padding: 20px 0;
            }
            
            .btn {
                background: none;
                color: black;
                border: 1px solid black;
            }
        }
    </style>
</head>
<body>
    <!-- Header -->
    <header>
        <div class="container header-container">
            <a href="#" class="logo" id="top-logo" aria-label="ВИБР - вернуться на главную">
                <div class="logo-icon">
                    <i class="fas fa-cog"></i>
                </div>
                <div class="logo-text">ВИ<span>БР</span></div>
            </a>
            
            <button class="menu-toggle" id="menu-toggle" aria-label="Открыть меню" aria-expanded="false">
                <span></span>
                <span></span>
                <span></span>
            </button>
            
            <nav id="main-nav" aria-label="Основная навигация">
                <ul>
                    <li><a href="#services" id="nav-services">Услуги</a></li>
                    <li><a href="#business" id="nav-business">Для бизнеса</a></li>
                    <li><a href="#about" id="nav-about">О нас</a></li>
                    <li><a href="#contact" id="nav-contact">Контакты</a></li>
                </ul>
                
                <div class="contact-header">
                    <a href="tel:+78182501234" class="phone-number" aria-label="Позвонить по телефону">+7 (8182) 50-12-34</a>
                </div>
            </nav>
        </div>
    </header>

    <!-- Hero Section -->
    <section class="hero" aria-labelledby="hero-title">
        <div class="container hero-container">
            <div class="hero-content">
                <h1 id="hero-title">Ремонт техники <span>в Архангельске</span></h1>
                <p>ВИБР — профессиональный сервисный центр в Архангельске. Ремонтируем бытовую, компьютерную технику и телевизоры с гарантией.</p>
                <a href="#contact" class="btn">Вызвать мастера</a>
            </div>
            
            <div class="hero-image">
                <img src="https://images.unsplash.com/photo-1581094794329-c8112a89af12?ixlib=rb-4.0.3&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D&auto=format&fit=crop&w=1170&q=80" alt="Мастер по ремонту техники" loading="eager">
                
                <div class="floating-card">
                    <i class="fas fa-award"></i>
                    <div>
                        <h4>Гарантия 1 год</h4>
                        <p>На все виды работ</p>
                    </div>
                </div>
                
                <div class="floating-card">
                    <i class="fas fa-clock"></i>
                    <div>
                        <h4>Выезд за 60 минут</h4>
                        <p>По Архангельску</p>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Trust Indicators -->
    <section class="trust" aria-labelledby="trust-title">
        <div class="container trust-container">
            <div class="trust-item">
                <i class="fas fa-user-tie" aria-hidden="true"></i>
                <h3>Эксперты</h3>
                <p>Сертифицированные мастера с опытом от 5 лет</p>
            </div>
            
            <div class="trust-item">
                <i class="fas fa-shield-alt" aria-hidden="true"></i>
                <h3>Надежность</h3>
                <p>Используем только оригинальные запчасти</p>
            </div>
            
            <div class="trust-item">
                <i class="fas fa-medal" aria-hidden="true"></i>
                <h3>Качество</h3>
                <p>Строгий контроль на каждом этапе работы</p>
            </div>
            
            <div class="trust-item">
                <i class="fas fa-headset" aria-hidden="true"></i>
                <h3>Поддержка</h3>
                <p>Персональный менеджер для каждого клиента</p>
            </div>
        </div>
    </section>

    <!-- Services Section -->
    <section class="services" id="services" aria-labelledby="services-title">
        <div class="container">
            <div class="section-title">
                <h2 id="services-title">Наши услуги</h2>
                <p>Мы специализируемся на ремонте всех видов техники с применением передовых технологий</p>
            </div>
            
            <div class="services-grid">
                <div class="service-card">
                    <div class="service-icon">
                        <i class="fas fa-snowflake"></i>
                    </div>
                    <div class="service-content">
                        <h3>Холодильное оборудование</h3>
                        <p>Профессиональный ремонт холодильников, морозильных камер и винных шкафов</p>
                        <ul class="service-features">
                            <li><i class="fas fa-check"></i> Диагностика систем охлаждения</li>
                            <li><i class="fas fa-check"></i> Замена компрессоров</li>
                            <li><i class="fas fa-check"></i> Ремонт систем No Frost</li>
                        </ul>
                    </div>
                </div>
                
                <div class="service-card">
                    <div class="service-icon">
                        <i class="fas fa-tint"></i>
                    </div>
                    <div class="service-content">
                        <h3>Стиральные машины</h3>
                        <p>Восстановление работоспособности стиральных и сушильных машин</p>
                        <ul class="service-features">
                            <li><i class="fas fa-check"></i> Замена подшипников и сальников</li>
                            <li><i class="fas fa-check"></i> Ремонт электронных модулей</li>
                            <li><i class="fas fa-check"></i> Устранение протечек</li>
                        </ul>
                    </div>
                </div>
                
                <div class="service-card">
                    <div class="service-icon">
                        <i class="fas fa-tv"></i>
                    </div>
                    <div class="service-content">
                        <h3>Телевизоры и мониторы</h3>
                        <p>Ремонт ЖК, LED, OLED телевизоров и компьютерных мониторов</p>
                        <ul class="service-features">
                            <li><i class="fas fa-check"></i> Замена матриц и подсветки</li>
                            <li><i class="fas fa-check"></i> Ремонт блоков питания</li>
                            <li><i class="fas fa-check"></i> Настройка Smart TV</li>
                        </ul>
                    </div>
                </div>
                
                <div class="service-card">
                    <div class="service-icon">
                        <i class="fas fa-laptop"></i>
                    </div>
                    <div class="service-content">
                        <h3>Компьютерная техника</h3>
                        <p>Ремонт компьютеров, ноутбуков, планшетов и периферии</p>
                        <ul class="service-features">
                            <li><i class="fas fa-check"></i> Диагностика и ремонт компонентов</li>
                            <li><i class="fas fa-check"></i> Чистка от пыли и замена термопасты</li>
                            <li><i class="fas fa-check"></i> Установка и настройка ПО</li>
                        </ul>
                    </div>
                </div>
                
                <div class="service-card">
                    <div class="service-icon">
                        <i class="fas fa-temperature-high"></i>
                    </div>
                    <div class="service-content">
                        <h3>Кухонная техника</h3>
                        <p>Ремонт плит, духовок, варочных панелей и другой кухонной техники</p>
                        <ul class="service-features">
                            <li><i class="fas fa-check"></i> Замена ТЭНов и нагревателей</li>
                            <li><i class="fas fa-check"></i> Ремонт систем управления</li>
                            <li><i class="fas fa-check"></i> Настройка точных температур</li>
                        </ul>
                    </div>
                </div>
                
                <div class="service-card">
                    <div class="service-icon">
                        <i class="fas fa-wind"></i>
                    </div>
                    <div class="service-content">
                        <h3>Климатическая техника</h3>
                        <p>Ремонт кондиционеров, обогревателей и вентиляционных систем</p>
                        <ul class="service-features">
                            <li><i class="fas fa-check"></i> Заправка фреоном</li>
                            <li><i class="fas fa-check"></i> Чистка и дезинфекция</li>
                            <li><i class="fas fa-check"></i> Ремонт компрессоров</li>
                        </ul>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Business Section -->
    <section class="business" id="business" aria-labelledby="business-title">
        <div class="container">
            <div class="section-title">
                <h2 id="business-title">Сотрудничество с бизнесом</h2>
                <p>Комплексное обслуживание техники для предприятий и организаций Архангельска</p>
            </div>
            
            <div class="business-container">
                <div class="business-content">
                    <h2>Обслуживание техники для ИП и организаций</h2>
                    <p>Мы предлагаем выгодные условия сотрудничества для предприятий и индивидуальных предпринимателей Архангельска. Наши услуги включают регулярное техническое обслуживание, оперативный ремонт и консультационную поддержку.</p>
                    <p>Заключаем договоры на абонентское обслуживание с фиксированной стоимостью, что позволяет планировать расходы и избежать неожиданных трат.</p>
                    
                    <div class="business-features">
                        <div class="business-feature">
                            <i class="fas fa-file-contract"></i>
                            <div>
                                <h4>Абонентское обслуживание</h4>
                                <p>Фиксированная ежемесячная плата за комплекс услуг</p>
                            </div>
                        </div>
                        <div class="business-feature">
                            <i class="fas fa-tools"></i>
                            <div>
                                <h4>Срочный выезд</h4>
                                <p>Приоритетный выезд к корпоративным клиентам</p>
                            </div>
                        </div>
                        <div class="business-feature">
                            <i class="fas fa-chart-line"></i>
                            <div>
                                <h4>Отчетность</h4>
                                <p>Подробные отчеты о проделанной работе и состоянии техники</p>
                            </div>
                        </div>
                    </div>
                </div>
                
                <div class="business-image">
                    <img src="https://images.unsplash.com/photo-1552664730-d307ca884978?ixlib=rb-4.0.3&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D&auto=format&fit=crop&w=1170&q=80" alt="Обслуживание техники для бизнеса" loading="lazy">
                </div>
            </div>
        </div>
    </section>

    <!-- About Section -->
    <section class="about" id="about" aria-labelledby="about-title">
        <div class="container">
            <div class="section-title">
                <h2 id="about-title">О компании ВИБР</h2>
                <p>Узнайте больше о нашей философии и подходе к работе</p>
            </div>
            
            <div class="about-container">
                <div class="about-content">
                    <h2>ВИБР — синоним качества в Архангельске</h2>
                    <p>Мы создали компанию с нуля, имея за плечами огромное желание изменить подход к ремонту бытовой техники. Наша цель — не просто починить сломанный прибор, а вернуть вам уверенность в надежности домашней техники.</p>
                    <p>Мы выработали уникальный подход, сочетающий техническую экспертизу, внимание к деталям и безупречный сервис. Каждый наш клиент получает персональное внимание и решение, адаптированное под его потребности.</p>
                    
                    <div class="about-features">
                        <div class="about-feature">
                            <i class="fas fa-bullseye"></i>
                            <div>
                                <h4>Наша миссия</h4>
                                <p>Вернуть комфорт в ваш дом через безупречный сервис</p>
                            </div>
                        </div>
                        <div class="about-feature">
                            <i class="fas fa-eye"></i>
                            <div>
                                <h4>Наше видение</h4>
                                <p>Стать эталоном качества в сфере ремонта бытовой техники</p>
                            </div>
                        </div>
                        <div class="about-feature">
                            <i class="fas fa-handshake"></i>
                            <div>
                                <h4>Наши ценности</h4>
                                <p>Честность, профессионализм, ответственность</p>
                            </div>
                        </div>
                        <div class="about-feature">
                            <i class="fas fa-chart-line"></i>
                            <div>
                                <h4>Наши достижения</h4>
                                <p>Более 5000 довольных клиентов по всему Архангельску</p>
                            </div>
                        </div>
                    </div>
                </div>
                
                <div class="about-image">
                    <img src="https://images.unsplash.com/photo-1621905251189-08b45d6a269e?ixlib=rb-4.0.3&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D&auto=format&fit=crop&w=1170&q=80" alt="Наша команда" loading="lazy">
                    <div class="clients-badge">
                        <div class="number">5000+</div>
                        <div class="text">довольных клиентов</div>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Process Section -->
    <section class="process" id="process" aria-labelledby="process-title">
        <div class="container">
            <div class="section-title">
                <h2 id="process-title">Как мы работаем</h2>
                <p>Четкий и прозрачный процесс, обеспечивающий безупречный результат</p>
            </div>
            
            <div class="process-steps">
                <div class="process-step">
                    <div class="step-number">1</div>
                    <div class="step-icon">
                        <i class="fas fa-phone-alt"></i>
                    </div>
                    <h3>Консультация</h3>
                    <p>Вы оставляете заявку, наш менеджер связывается с вами для уточнения деталей</p>
                </div>
                
                <div class="process-step">
                    <div class="step-number">2</div>
                    <div class="step-icon">
                        <i class="fas fa-user-cog"></i>
                    </div>
                    <h3>Диагностика</h3>
                    <p>Мастер проводит точную диагностику и составляет план работ</p>
                </div>
                
                <div class="process-step">
                    <div class="step-number">3</div>
                    <div class="step-icon">
                        <i class="fas fa-tools"></i>
                    </div>
                    <h3>Ремонт</h3>
                    <p>Выполняем ремонт с использованием профессионального оборудования</p>
                </div>
                
                <div class="process-step">
                    <div class="step-number">4</div>
                    <div class="step-icon">
                        <i class="fas fa-clipboard-check"></i>
                    </div>
                    <h3>Гарантия</h3>
                    <p>Выдаем гарантийный талон на 1 год и консультируем по эксплуатации</p>
                </div>
            </div>
        </div>
    </section>

    <!-- Call to Action -->
    <section class="cta" aria-labelledby="cta-title">
        <div class="container">
            <h2 id="cta-title">Готовы вернуть комфорт в ваш дом или офис?</h2>
            <p>Оставьте заявку и наш специалист свяжется с вами в течение 15 минут для бесплатной консультации</p>
            <a href="#contact" class="btn btn-light">Оставить заявку</a>
        </div>
    </section>

    <!-- Contact Section -->
    <section class="contact" id="contact" aria-labelledby="contact-title">
        <div class="container">
            <div class="section-title">
                <h2 id="contact-title">Свяжитесь с нами</h2>
                <p>Мы всегда на связи и готовы помочь с решением любой технической задачи</p>
            </div>
            
            <div class="contact-container">
                <div class="contact-info">
                    <h3>Наши контакты</h3>
                    
                    <div class="contact-item">
                        <i class="fas fa-map-marker-alt"></i>
                        <div>
                            <strong>Адрес сервисного центра:</strong><br>
                            г. Архангельск, ул. Гагарина, д. 51<br>
                            <em>Вход со стороны двора</em>
                        </div>
                    </div>
                    
                    <div class="contact-item">
                        <i class="fas fa-phone-alt"></i>
                        <div>
                            <strong>Телефон:</strong><br>
                            +7 (8182) 50-12-34<br>
                            <em>Ежедневно с 8:00 до 22:00</em>
                        </div>
                    </div>
                    
                    <div class="contact-item">
                        <i class="fas fa-envelope"></i>
                        <div>
                            <strong>Email:</strong><br>
                            info@vibr-arh.ru<br>
                            <em>Отвечаем в течение 2 часов</em>
                        </div>
                    </div>
                    
                    <div class="contact-item">
                        <i class="fas fa-clock"></i>
                        <div>
                            <strong>Режим работы:</strong><br>
                            Пн-Вс: 8:00 - 22:00<br>
                            <em>Без перерывов и выходных</em>
                        </div>
                    </div>
                    
                    <!-- Карта -->
                    <div class="map-container">
                        <div id="map"></div>
                        <div class="map-overlay" id="mapOverlay">
                            <div style="text-align: center; padding: 20px;">
                                <i class="fas fa-map-marker-alt" style="font-size: 2rem; color: var(--gold); margin-bottom: 10px;"></i>
                                <p>Карта загружается...</p>
                                <button class="btn" id="loadMapBtn" style="margin-top: 10px;">Загрузить карту</button>
                            </div>
                        </div>
                    </div>
                </div>
                
                <div class="contact-form">
                    <form id="contactForm">
                        <!-- Honeypot поле для защиты от спама -->
                        <input type="text" name="website" class="honeypot" tabindex="-1" autocomplete="off">
                        
                        <div class="form-group">
                            <label for="name">Ваше имя *</label>
                            <input type="text" id="name" class="form-control" placeholder="Как к вам обращаться?" required>
                            <div class="error-message">Пожалуйста, введите ваше имя</div>
                        </div>
                        
                        <div class="form-group">
                            <label for="phone">Телефон *</label>
                            <input type="tel" id="phone" class="form-control" placeholder="+7 (___) ___-__-__" required>
                            <div class="error-message">Пожалуйста, введите корректный номер телефона</div>
                        </div>
                        
                        <div class="form-group">
                            <label for="appliance">Тип техники *</label>
                            <select id="appliance" class="form-control" required>
                                <option value="">Выберите тип техники</option>
                                <option value="Холодильник">Холодильник</option>
                                <option value="Стиральная машина">Стиральная машина</option>
                                <option value="Телевизор">Телевизор</option>
                                <option value="Компьютер/ноутбук">Компьютер/ноутбук</option>
                                <option value="Посудомоечная машина">Посудомоечная машина</option>
                                <option value="Плита/духовка">Плита/духовка</option>
                                <option value="Кондиционер">Кондиционер</option>
                                <option value="Мелкая техника">Мелкая техника</option>
                                <option value="Другое">Другое</option>
                            </select>
                            <div class="error-message">Пожалуйста, выберите тип техники</div>
                        </div>
                        
                        <div class="form-group">
                            <label for="problem">Опишите проблему</label>
                            <textarea id="problem" class="form-control" placeholder="Что случилось с вашей техникой?"></textarea>
                        </div>
                        
                        <button type="submit" class="btn" style="width: 100%;">
                            <span class="loading-spinner"></span>
                            Отправить заявку
                        </button>
                        
                        <div class="success-message" id="successMessage">
                            <i class="fas fa-check-circle"></i>
                            <p>Спасибо! Ваша заявка отправлена. Мы свяжемся с вами в течение 15 минут.</p>
                        </div>
                    </form>
                </div>
            </div>
        </div>
    </section>

    <!-- Footer -->
    <footer>
        <div class="container">
            <div class="footer-container">
                <div class="footer-column">
                    <h3>ВИБР</h3>
                    <p>Элегантный ремонт бытовой техники в Архангельске. Мы ценим ваше время и доверие. Гарантия на все работы 1 год.</p>
                    <div class="social-links">
                        <a href="#" aria-label="ВКонтакте"><i class="fab fa-vk"></i></a>
                        <a href="#" aria-label="Telegram"><i class="fab fa-telegram"></i></a>
                        <a href="#" aria-label="Instagram"><i class="fab fa-instagram"></i></a>
                        <a href="#" aria-label="YouTube"><i class="fab fa-youtube"></i></a>
                    </div>
                </div>
                
                <div class="footer-column">
                    <h3>Услуги</h3>
                    <ul>
                        <li><a href="#services">Ремонт холодильников</a></li>
                        <li><a href="#services">Ремонт стиральных машин</a></li>
                        <li><a href="#services">Ремонт телевизоров</a></li>
                        <li><a href="#services">Ремонт компьютеров</a></li>
                    </ul>
                </div>
                
                <div class="footer-column">
                    <h3>Компания</h3>
                    <ul>
                        <li><a href="#about">О нас</a></li>
                        <li><a href="#business">Для бизнеса</a></li>
                        <li><a href="#" id="reviews-link">Отзывы</a></li>
                        <li><a href="#" id="vacancies-link">Вакансии</a></li>
                    </ul>
                </div>
                
                <div class="footer-column">
                    <h3>Контакты</h3>
                    <ul>
                        <li><i class="fas fa-phone"></i> +7 (8182) 50-12-34</li>
                        <li><i class="fas fa-envelope"></i> info@vibr-arh.ru</li>
                        <li><i class="fas fa-map-marker-alt"></i> г. Архангельск, ул. Гагарина, д. 51</li>
                    </ul>
                </div>
            </div>
            
            <div class="copyright">
                &copy; 2023 ВИБР. Все права защищены.
            </div>
        </div>
    </footer>

    <!-- Кнопка "Наверх" -->
    <button class="scroll-top" id="scrollTop" aria-label="Прокрутить наверх">
        <i class="fas fa-chevron-up"></i>
    </button>

    <!-- Онлайн чат -->
    <div class="chat-widget">
        <button class="chat-button" id="chatButton" aria-label="Открыть чат">
            <i class="fas fa-comment-dots"></i>
            <span class="badge">1</span>
        </button>
        <div class="chat-popup" id="chatPopup">
            <div class="chat-header">
                <h4>Онлайн консультация</h4>
                <button class="chat-close" id="chatClose" aria-label="Закрыть чат">&times;</button>
            </div>
            <div class="chat-body" id="chatBody">
                <div class="chat-message bot">
                    Здравствуйте! Чем могу помочь?
                </div>
            </div>
            <div class="chat-input">
                <input type="text" id="chatInput" placeholder="Введите сообщение...">
                <button class="btn" id="chatSend">Отпр.</button>
            </div>
        </div>
    </div>

    <!-- Cookie соглашение -->
    <div class="cookie-consent" id="cookieConsent">
        <div class="cookie-content">
            <div class="cookie-text">
                Мы используем файлы cookie для улучшения работы сайта. Продолжая использовать сайт, вы соглашаетесь с <a href="#" id="cookiePolicy">Политикой конфиденциальности</a>.
            </div>
            <button class="btn btn-light" id="cookieAccept">Принять</button>
        </div>
    </div>

    <!-- Модальные окна -->
    <div class="modal" id="policyModal">
        <div class="modal-content">
            <button class="modal-close" id="policyClose">&times;</button>
            <h3>Политика конфиденциальности</h3>
            <p>Мы собираем только необходимую информацию для обработки ваших заявок. Ваши данные защищены и не передаются третьим лицам.</p>
            <p>Сайт использует cookies для анализа трафика и улучшения пользовательского опыта.</p>
        </div>
    </div>

    <div class="modal" id="reviewsModal">
        <div class="modal-content">
            <button class="modal-close" id="reviewsClose">&times;</button>
            <h3>Отзывы клиентов</h3>
            <p>Здесь будут отображаться отзывы наших клиентов. Функция в разработке.</p>
        </div>
    </div>

    <div class="modal" id="vacanciesModal">
        <div class="modal-content">
            <button class="modal-close" id="vacanciesClose">&times;</button>
            <h3>Вакансии</h3>
            <p>В настоящее время открыты вакансии:</p>
            <ul>
                <li>Мастер по ремонту бытовой техники</li>
                <li>Менеджер по работе с клиентами</li>
            </ul>
            <p>Отправьте резюме на info@vibr-arh.ru</p>
        </div>
    </div>

    <script>
        // Основные переменные
        let lastSubmitTime = 0;
        const submitDelay = 30000; // 30 секунд

        // Аналитика (заглушка)
        function trackEvent(eventName, eventData) {
            console.log('Track:', eventName, eventData);
            // Здесь будет код для Яндекс.Метрики и Google Analytics
        }

        // Инициализация при загрузке страницы
        document.addEventListener('DOMContentLoaded', function() {
            // Инициализация года в футере
            document.querySelector('.copyright').innerHTML = `&copy; ${new Date().getFullYear()} ВИБР. Все права защищены.`;
            
            // Показать cookie соглашение через 2 секунды
            setTimeout(() => {
                if (!localStorage.getItem('cookiesAccepted')) {
                    document.getElementById('cookieConsent').classList.add('active');
                }
            }, 2000);
            
            // Отслеживание событий
            trackEvent('page_view', {page: 'home'});
        });

        // Плавная прокрутка для навигации
        document.querySelectorAll('nav a, .btn[href^="#"], .logo').forEach(anchor => {
            anchor.addEventListener('click', function(e) {
                if(this.getAttribute('href') && this.getAttribute('href').startsWith('#')) {
                    e.preventDefault();
                    
                    const targetId = this.getAttribute('href');
                    if(targetId === '#') return;
                    
                    const targetElement = document.querySelector(targetId);
                    
                    if(targetElement) {
                        window.scrollTo({
                            top: targetElement.offsetTop - 80,
                            behavior: 'smooth'
                        });
                        
                        // Закрываем мобильное меню после клика
                        document.getElementById('main-nav').classList.remove('active');
                        document.getElementById('menu-toggle').setAttribute('aria-expanded', 'false');
                        
                        trackEvent('navigation_click', {target: targetId});
                    }
                }
            });
        });

        // Бургер-меню для мобильных устройств
        const menuToggle = document.getElementById('menu-toggle');
        const mainNav = document.getElementById('main-nav');

        menuToggle.addEventListener('click', function() {
            mainNav.classList.toggle('active');
            const isExpanded = mainNav.classList.contains('active');
            this.setAttribute('aria-expanded', isExpanded);
            
            // Анимация кнопки меню
            const spans = this.querySelectorAll('span');
            if(isExpanded) {
                spans[0].style.transform = 'rotate(45deg) translate(6px, 6px)';
                spans[1].style.opacity = '0';
                spans[2].style.transform = 'rotate(-45deg) translate(6px, -6px)';
            } else {
                spans[0].style.transform = 'none';
                spans[1].style.opacity = '1';
                spans[2].style.transform = 'none';
            }
        });

        // Закрытие меню при клике вне его области
        document.addEventListener('click', function(e) {
            if (!mainNav.contains(e.target) && !menuToggle.contains(e.target) && mainNav.classList.contains('active')) {
                mainNav.classList.remove('active');
                menuToggle.setAttribute('aria-expanded', 'false');
                
                const spans = menuToggle.querySelectorAll('span');
                spans[0].style.transform = 'none';
                spans[1].style.opacity = '1';
                spans[2].style.transform = 'none';
            }
        });

        // Закрытие меню по Escape
        document.addEventListener('keydown', function(e) {
            if (e.key === 'Escape' && mainNav.classList.contains('active')) {
                mainNav.classList.remove('active');
                menuToggle.setAttribute('aria-expanded', 'false');
                
                const spans = menuToggle.querySelectorAll('span');
                spans[0].style.transform = 'none';
                spans[1].style.opacity = '1';
                spans[2].style.transform = 'none';
            }
        });

        // Закрытие меню при ресайзе
        window.addEventListener('resize', function() {
            if (window.innerWidth > 768 && mainNav.classList.contains('active')) {
                mainNav.classList.remove('active');
                menuToggle.setAttribute('aria-expanded', 'false');
                
                const spans = menuToggle.querySelectorAll('span');
                spans[0].style.transform = 'none';
                spans[1].style.opacity = '1';
                spans[2].style.transform = 'none';
            }
        });

        // Валидация и отправка формы
        const contactForm = document.getElementById('contactForm');
        const successMessage = document.getElementById('successMessage');
        const submitBtn = contactForm.querySelector('button[type="submit"]');

        // Маска для телефона
        const phoneInput = document.getElementById('phone');
        phoneInput.addEventListener('input', function(e) {
            let value = this.value.replace(/\D/g, '');
            
            if (value.length === 0) return;
            
            if (!value.startsWith('7') && !value.startsWith('8')) {
                value = '7' + value;
            }
            
            let formatted = '+7';
            
            if (value.length > 1) {
                formatted += ' (' + value.substring(1, 4);
            }
            if (value.length >= 5) {
                formatted += ') ' + value.substring(4, 7);
            }
            if (value.length >= 8) {
                formatted += '-' + value.substring(7, 9);
            }
            if (value.length >= 10) {
                formatted += '-' + value.substring(9, 11);
            }
            
            this.value = formatted;
        });

        // Валидация формы
        function validateForm() {
            let isValid = true;
            
            // Проверка имени
            const nameInput = document.getElementById('name');
            if (!nameInput.value.trim()) {
                nameInput.classList.add('error');
                isValid = false;
            } else {
                nameInput.classList.remove('error');
            }
            
            // Проверка телефона
            const phoneValue = phoneInput.value.replace(/\D/g, '');
            if (phoneValue.length < 11) {
                phoneInput.classList.add('error');
                isValid = false;
            } else {
                phoneInput.classList.remove('error');
            }
            
            // Проверка типа техники
            const applianceSelect = document.getElementById('appliance');
            if (!applianceSelect.value) {
                applianceSelect.classList.add('error');
                isValid = false;
            } else {
                applianceSelect.classList.remove('error');
            }
            
            return isValid;
        }

        // Обработка отправки формы
        contactForm.addEventListener('submit', async function(e) {
            e.preventDefault();
            
            // Проверка honeypot поля
            const honeypot = this.querySelector('[name="website"]');
            if (honeypot.value) {
                console.log('Spam detected');
                return false;
            }
            
            // Проверка временного интервала
            const now = Date.now();
            if (lastSubmitTime && now - lastSubmitTime < submitDelay) {
                alert('Пожалуйста, подождите 30 секунд перед повторной отправкой');
                return false;
            }
            
            // Валидация
            if (!validateForm()) {
                alert('Пожалуйста, заполните все обязательные поля корректно');
                return false;
            }
            
            // Блокируем кнопку и показываем индикатор загрузки
            submitBtn.disabled = true;
            contactForm.classList.add('form-loading');
            
            // Собираем данные формы
            const formData = {
                name: document.getElementById('name').value,
                phone: document.getElementById('phone').value,
                appliance: document.getElementById('appliance').value,
                problem: document.getElementById('problem').value,
                timestamp: new Date().toISOString()
            };
            
            // Эмуляция отправки на сервер
            try {
                // Здесь будет реальный fetch запрос
                await new Promise(resolve => setTimeout(resolve, 1500));
                
                // Успешная отправка
                successMessage.classList.add('active');
                contactForm.reset();
                
                // Сохраняем время отправки
                lastSubmitTime = Date.now();
                localStorage.setItem('lastSubmit', lastSubmitTime);
                
                // Отслеживаем событие
                trackEvent('form_submit', formData);
                
                // Скрываем сообщение через 5 секунд
                setTimeout(() => {
                    successMessage.classList.remove('active');
                }, 5000);
                
            } catch (error) {
                alert('Произошла ошибка при отправке. Пожалуйста, попробуйте еще раз или позвоните нам.');
                console.error('Form submission error:', error);
            } finally {
                // Разблокируем кнопку
                submitBtn.disabled = false;
                contactForm.classList.remove('form-loading');
            }
        });

        // Кнопка "Наверх"
        const scrollTopBtn = document.getElementById('scrollTop');
        
        window.addEventListener('scroll', function() {
            if (window.pageYOffset > 300) {
                scrollTopBtn.classList.add('visible');
            } else {
                scrollTopBtn.classList.remove('visible');
            }
        });
        
        scrollTopBtn.addEventListener('click', function() {
            window.scrollTo({
                top: 0,
                behavior: 'smooth'
            });
        });

        // Онлайн чат
        const chatButton = document.getElementById('chatButton');
        const chatPopup = document.getElementById('chatPopup');
        const chatClose = document.getElementById('chatClose');
        const chatSend = document.getElementById('chatSend');
        const chatInput = document.getElementById('chatInput');
        const chatBody = document.getElementById('chatBody');
        
        let chatHistory = [
            {type: 'bot', text: 'Здравствуйте! Чем могу помочь?'},
            {type: 'bot', text: 'Вы можете задать вопрос о ремонте техники, узнать стоимость услуг или записаться на диагностику.'}
        ];
        
        function updateChat() {
            chatBody.innerHTML = '';
            chatHistory.forEach(msg => {
                const div = document.createElement('div');
                div.className = `chat-message ${msg.type}`;
                div.textContent = msg.text;
                chatBody.appendChild(div);
            });
            chatBody.scrollTop = chatBody.scrollHeight;
        }
        
        chatButton.addEventListener('click', function() {
            chatPopup.classList.toggle('active');
            if (chatPopup.classList.contains('active')) {
                updateChat();
                trackEvent('chat_open', {});
            }
        });
        
        chatClose.addEventListener('click', function() {
            chatPopup.classList.remove('active');
        });
        
        function sendMessage() {
            const text = chatInput.value.trim();
            if (!text) return;
            
            // Добавляем сообщение пользователя
            chatHistory.push({type: 'user', text: text});
            updateChat();
            
            // Очищаем поле ввода
            chatInput.value = '';
            
            // Имитируем ответ бота через 1 секунду
            setTimeout(() => {
                const responses = [
                    'Понял ваш вопрос. Для точного ответа лучше позвонить по телефону +7 (8182) 50-12-34',
                    'Специалист свяжется с вами в рабочее время для уточнения деталей.',
                    'Вы можете оставить заявку на сайте, и наш мастер перезвонит вам.'
                ];
                const randomResponse = responses[Math.floor(Math.random() * responses.length)];
                chatHistory.push({type: 'bot', text: randomResponse});
                updateChat();
            }, 1000);
        }
        
        chatSend.addEventListener('click', sendMessage);
        chatInput.addEventListener('keypress', function(e) {
            if (e.key === 'Enter') {
                sendMessage();
            }
        });

        // Cookie соглашение
        const cookieAccept = document.getElementById('cookieAccept');
        const cookiePolicy = document.getElementById('cookiePolicy');
        
        cookieAccept.addEventListener('click', function() {
            localStorage.setItem('cookiesAccepted', 'true');
            document.getElementById('cookieConsent').classList.remove('active');
            trackEvent('cookies_accepted', {});
        });
        
        cookiePolicy.addEventListener('click', function(e) {
            e.preventDefault();
            document.getElementById('policyModal').classList.add('active');
        });

        // Модальные окна
        const policyModal = document.getElementById('policyModal');
        const policyClose = document.getElementById('policyClose');
        const reviewsLink = document.getElementById('reviews-link');
        const reviewsModal = document.getElementById('reviewsModal');
        const reviewsClose = document.getElementById('reviewsClose');
        const vacanciesLink = document.getElementById('vacancies-link');
        const vacanciesModal = document.getElementById('vacanciesModal');
        const vacanciesClose = document.getElementById('vacanciesClose');
        
        // Функции для работы с модальными окнами
        function openModal(modal) {
            modal.classList.add('active');
            document.body.style.overflow = 'hidden';
        }
        
        function closeModal(modal) {
            modal.classList.remove('active');
            document.body.style.overflow = 'auto';
        }
        
        // Обработчики для модальных окон
        policyClose.addEventListener('click', () => closeModal(policyModal));
        reviewsLink.addEventListener('click', (e) => {
            e.preventDefault();
            openModal(reviewsModal);
        });
        reviewsClose.addEventListener('click', () => closeModal(reviewsModal));
        vacanciesLink.addEventListener('click', (e) => {
            e.preventDefault();
            openModal(vacanciesModal);
        });
        vacanciesClose.addEventListener('click', () => closeModal(vacanciesModal));
        
        // Закрытие модальных окон при клике на фон
        [policyModal, reviewsModal, vacanciesModal].forEach(modal => {
            modal.addEventListener('click', function(e) {
                if (e.target === this) {
                    closeModal(this);
                }
            });
        });
        
        // Закрытие модальных окон по Escape
        document.addEventListener('keydown', function(e) {
            if (e.key === 'Escape') {
                [policyModal, reviewsModal, vacanciesModal].forEach(modal => {
                    if (modal.classList.contains('active')) {
                        closeModal(modal);
                    }
                });
            }
        });

        // Карта (Яндекс.Карты)
        const mapOverlay = document.getElementById('mapOverlay');
        const loadMapBtn = document.getElementById('loadMapBtn');
        
        loadMapBtn.addEventListener('click', function() {
            // Скрываем оверлей
            mapOverlay.classList.add('hidden');
            
            // Здесь будет код инициализации Яндекс.Карт
            // Для примера создаем простую заглушку
            const mapDiv = document.getElementById('map');
            mapDiv.innerHTML = `
                <div style="width:100%;height:100%;background:#e2e8f0;display:flex;align-items:center;justify-content:center;flex-direction:column;">
                    <i class="fas fa-map-marker-alt" style="font-size:3rem;color:var(--gold);margin-bottom:20px;"></i>
                    <h3 style="color:var(--primary);margin-bottom:10px;">ул. Гагарина, д. 51</h3>
                    <p style="color:var(--text-light);">г. Архангельск</p>
                </div>
            `;
            
            trackEvent('map_loaded', {});
        });

        // Эффект появления элементов при скролле
        const observerOptions = {
            threshold: 0.1,
            rootMargin: '0px 0px -50px 0px'
        };
        
        const observer = new IntersectionObserver((entries) => {
            entries.forEach(entry => {
                if (entry.isIntersecting) {
                    entry.target.style.opacity = 1;
                    entry.target.style.transform = 'translateY(0)';
                    entry.target.classList.add('animated');
                }
            });
        }, observerOptions);
        
        // Применяем анимацию к элементам
        document.querySelectorAll('.service-card, .trust-item, .process-step, .about-feature, .business-feature').forEach(el => {
            el.style.opacity = 0;
            el.style.transform = 'translateY(20px)';
            el.style.transition = 'opacity 0.5s ease, transform 0.5s ease';
            observer.observe(el);
        });

        // Ленивая загрузка изображений
        const lazyImages = document.querySelectorAll('img[loading="lazy"]');
        const imageObserver = new IntersectionObserver((entries, observer) => {
            entries.forEach(entry => {
                if (entry.isIntersecting) {
                    const img = entry.target;
                    img.src = img.dataset.src || img.src;
                    img.classList.add('loaded');
                    imageObserver.unobserve(img);
                }
            });
        });
        
        lazyImages.forEach(img => imageObserver.observe(img));

        // Автоматическое обновление статуса работы (пример)
        function updateWorkStatus() {
            const now = new Date();
            const hours = now.getHours();
            const isWorking = hours >= 8 && hours < 22;
            
            // Можно добавить отображение статуса на сайте
            if (isWorking) {
                console.log('Сейчас работаем (8:00-22:00)');
            } else {
                console.log('Сейчас не работаем. Режим работы: 8:00-22:00');
            }
        }
        
        // Проверяем статус каждую минуту
        updateWorkStatus();
        setInterval(updateWorkStatus, 60000);

        // Сохранение данных формы при закрытии страницы
        window.addEventListener('beforeunload', function() {
            const formData = {
                name: document.getElementById('name').value,
                phone: document.getElementById('phone').value,
                appliance: document.getElementById('appliance').value,
                problem: document.getElementById('problem').value
            };
            
            // Сохраняем только если есть хотя бы одно заполненное поле
            if (formData.name || formData.phone || formData.appliance || formData.problem) {
                localStorage.setItem('unsavedFormData', JSON.stringify(formData));
            }
        });
        
        // Восстановление данных формы при загрузке страницы
        const savedFormData = localStorage.getItem('unsavedFormData');
        if (savedFormData) {
            const formData = JSON.parse(savedFormData);
            document.getElementById('name').value = formData.name || '';
            document.getElementById('phone').value = formData.phone || '';
            document.getElementById('appliance').value = formData.appliance || '';
            document.getElementById('problem').value = formData.problem || '';
            
            // Очищаем сохраненные данные
            localStorage.removeItem('unsavedFormData');
        }
        
        // Восстановление времени последней отправки
        const savedSubmitTime = localStorage.getItem('lastSubmit');
        if (savedSubmitTime) {
            lastSubmitTime = parseInt(savedSubmitTime);
        }
    </script>
</body>
</html>
