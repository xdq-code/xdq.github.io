<!DOCTYPE html>
<html lang="zh-CN">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>云大校园通 - Cyberpunk Edition</title>
    <link href="https://fonts.googleapis.com/css2?family=Noto+Sans+SC:wght@300;400;500;700&family=Orbitron:wght@400;500;600;700;800;900&display=swap" rel="stylesheet">
    <script src="https://cdn.jsdelivr.net/npm/gsap@3.12.5/dist/gsap.min.js"></script>
    <script src="https://cdn.jsdelivr.net/npm/gsap@3.12.5/dist/ScrollTrigger.min.js"></script>
    <script src="https://cdn.jsdelivr.net/npm/three@0.160.0/build/three.min.js"></script>
    <script src="https://cdn.jsdelivr.net/npm/three@0.160.0/examples/js/controls/OrbitControls.js"></script>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            cursor: none;
        }
        html {
            scroll-behavior: smooth;
        }
        body {
            font-family: 'Noto Sans SC', -apple-system, BlinkMacSystemFont, sans-serif;
            background: #0a0a0f;
            color: #fff;
            overflow-x: hidden;
            min-height: 100vh;
            position: relative;
        }
        #bg-container {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            z-index: 0;
        }
        #globe-canvas {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            z-index: 0;
            opacity: 0.85;
        }
        .gradient-overlay {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            pointer-events: none;
            z-index: 1;
            background: 
                radial-gradient(ellipse at 15% 20%, rgba(139,92,246,0.22) 0%, transparent 45%),
                radial-gradient(ellipse at 85% 80%, rgba(236,72,153,0.18) 0%, transparent 45%),
                radial-gradient(ellipse at 50% 50%, rgba(59,130,246,0.12) 0%, transparent 60%),
                radial-gradient(ellipse at 25% 75%, rgba(245,158,11,0.08) 0%, transparent 50%),
                radial-gradient(ellipse at 75% 25%, rgba(16,185,129,0.06) 0%, transparent 50%);
            animation: gradientShift 30s ease-in-out infinite;
        }
        @keyframes gradientShift {
            0%, 100% { opacity: 0.8; transform: scale(1) rotate(0deg); }
            25% { opacity: 1; transform: scale(1.02) rotate(1deg); }
            50% { opacity: 0.9; transform: scale(1) rotate(0deg); }
            75% { opacity: 1; transform: scale(1.02) rotate(-1deg); }
        }
        .noise-overlay {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            pointer-events: none;
            z-index: 2;
            opacity: 0.025;
            background-image: url("data:image/svg+xml,%3Csvg viewBox='0 0 200 200' xmlns='http://www.w3.org/2000/svg'%3E%3Cfilter id='noise'%3E%3CfeTurbulence type='fractalNoise' baseFrequency='0.9' numOctaves='4' stitchTiles='stitch'/%3E%3C/filter%3E%3Crect width='100%25' height='100%25' filter='url(%23noise)'/%3E%3C/svg%3E");
            animation: noiseMove 2s steps(2) infinite;
        }
        @keyframes noiseMove {
            0%, 100% { transform: translate(0, 0); }
            25% { transform: translate(-1%, -1%); }
            50% { transform: translate(1%, 0); }
            75% { transform: translate(-1%, 1%); }
        }
        .scanline {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            pointer-events: none;
            z-index: 3;
            background: repeating-linear-gradient(
                0deg,
                transparent,
                transparent 2px,
                rgba(0, 0, 0, 0.03) 2px,
                rgba(0, 0, 0, 0.03) 4px
            );
        }
        .cyber-cursor {
            position: fixed;
            width: 8px;
            height: 8px;
            border-radius: 50%;
            background: #00ffff;
            pointer-events: none;
            z-index: 9999;
            transition: transform 0.05s ease-out, opacity 0.15s;
            box-shadow: 
                0 0 15px #00ffff,
                0 0 30px #00ffff,
                0 0 45px rgba(0, 255, 255, 0.5);
            mix-blend-mode: screen;
        }
        .cyber-cursor::after {
            content: '';
            position: absolute;
            top: 50%;
            left: 50%;
            transform: translate(-50%, -50%);
            width: 3px;
            height: 3px;
            border-radius: 50%;
            background: #fff;
            box-shadow: 0 0 10px #fff;
        }
        .cyber-cursor-hover {
            transform: scale(3);
            background: #ff00ff;
            box-shadow: 
                0 0 30px #ff00ff,
                0 0 60px #ff00ff,
                0 0 90px rgba(255, 0, 255, 0.6);
        }
        .cyber-ring {
            position: fixed;
            width: 45px;
            height: 45px;
            border-radius: 50%;
            border: 2px solid rgba(0, 255, 255, 0.4);
            pointer-events: none;
            z-index: 9998;
            transition: transform 0.1s ease-out, border-color 0.2s;
        }
        .cyber-ring::before {
            content: '';
            position: absolute;
            top: 50%;
            left: 50%;
            transform: translate(-50%, -50%);
            width: 30px;
            height: 30px;
            border-radius: 50%;
            border: 1px solid rgba(255, 0, 255, 0.3);
        }
        .cyber-ring-hover {
            transform: scale(1.5);
            border-color: rgba(255, 0, 255, 0.9);
            box-shadow: 
                0 0 25px rgba(255, 0, 255, 0.8),
                inset 0 0 15px rgba(255, 0, 255, 0.3);
        }
        .header {
            position: fixed;
            top: 0;
            left: 0;
            right: 0;
            z-index: 1000;
            background: rgba(10, 10, 15, 0.85);
            backdrop-filter: blur(100px);
            -webkit-backdrop-filter: blur(100px);
            padding: 14px 24px;
            display: flex;
            justify-content: space-between;
            align-items: center;
            border-bottom: 1px solid rgba(0, 255, 255, 0.1);
            animation: headerSlide 1s cubic-bezier(0.34, 1.56, 0.64, 1);
            box-shadow: 
                0 0 30px rgba(0, 255, 255, 0.05),
                inset 0 1px 0 rgba(255, 255, 255, 0.05);
        }
        @keyframes headerSlide {
            from { transform: translateY(-100%); opacity: 0; }
            to { transform: translateY(0); opacity: 1; }
        }
        .logo {
            font-family: 'Orbitron', sans-serif;
            font-size: 1.8rem;
            font-weight: 800;
            background: linear-gradient(90deg, #00ffff, #ff00ff, #00ffff);
            background-size: 300% 100%;
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            background-clip: text;
            animation: logoGlitch 3s ease-in-out infinite;
            letter-spacing: 4px;
            position: relative;
        }
        @keyframes logoGlitch {
            0%, 100% { 
                background-position: 0% 50%;
                filter: drop-shadow(0 0 20px rgba(0, 255, 255, 0.5));
            }
            25% { 
                background-position: 50% 50%;
                filter: drop-shadow(0 0 30px rgba(255, 0, 255, 0.5));
            }
            50% { 
                background-position: 100% 50%;
                filter: drop-shadow(0 0 20px rgba(0, 255, 255, 0.5));
            }
            75% { 
                background-position: 50% 50%;
                filter: drop-shadow(0 0 30px rgba(255, 0, 255, 0.5));
            }
        }
        .logo::after {
            content: 'YD';
            position: absolute;
            top: -4px;
            right: -28px;
            font-size: 0.8rem;
            font-weight: 900;
            color: rgba(0, 255, 255, 0.6);
            letter-spacing: 2px;
        }
        .header-actions {
            display: flex;
            gap: 20px;
            font-size: 1.4rem;
        }
        .header-action {
            cursor: pointer;
            transition: all 0.4s cubic-bezier(0.34, 1.56, 0.64, 1);
            position: relative;
            padding: 8px;
            color: rgba(0, 255, 255, 0.7);
        }
        .header-action:hover {
            transform: scale(1.4);
            color: #fff;
            filter: drop-shadow(0 0 20px rgba(0, 255, 255, 0.9));
        }
        .header-action::before {
            content: '';
            position: absolute;
            top: 50%;
            left: 50%;
            transform: translate(-50%, -50%);
            width: 40px;
            height: 40px;
            border: 1px solid rgba(0, 255, 255, 0.3);
            border-radius: 50%;
            opacity: 0;
            transition: opacity 0.4s, transform 0.4s cubic-bezier(0.34, 1.56, 0.64, 1);
        }
        .header-action:hover::before {
            opacity: 1;
            transform: translate(-50%, -50%) scale(1.5);
        }
        .hero-section {
            padding: 160px 20px 100px;
            text-align: center;
            position: relative;
            overflow: hidden;
            z-index: 10;
        }
        .hero-grid {
            position: absolute;
            top: 50%;
            left: 50%;
            transform: translate(-50%, -50%);
            width: 600px;
            height: 600px;
            opacity: 0.08;
        }
        .hero-grid::before, .hero-grid::after {
            content: '';
            position: absolute;
            top: 0;
            left: 0;
            right: 0;
            bottom: 0;
            background-image: 
                linear-gradient(rgba(0, 255, 255, 0.3) 1px, transparent 1px),
                linear-gradient(90deg, rgba(0, 255, 255, 0.3) 1px, transparent 1px);
            background-size: 40px 40px;
            animation: gridRotate 30s linear infinite;
        }
        .hero-grid::after {
            animation-direction: reverse;
            opacity: 0.5;
        }
        @keyframes gridRotate {
            from { transform: rotate(0deg); }
            to { transform: rotate(360deg); }
        }
        .hero-core {
            position: absolute;
            top: 50%;
            left: 50%;
            transform: translate(-50%, -50%);
            width: 300px;
            height: 300px;
        }
        .core-ring {
            position: absolute;
            top: 50%;
            left: 50%;
            transform: translate(-50%, -50%);
            border-radius: 50%;
            border: 2px solid rgba(0, 255, 255, 0.2);
            animation: corePulse 4s ease-in-out infinite;
        }
        .core-ring:nth-child(1) {
            width: 100px;
            height: 100px;
            animation-duration: 2s;
        }
        .core-ring:nth-child(2) {
            width: 180px;
            height: 180px;
            animation-duration: 3s;
            animation-delay: 0.5s;
        }
        .core-ring:nth-child(3) {
            width: 260px;
            height: 260px;
            animation-duration: 4s;
            animation-delay: 1s;
        }
        .core-ring:nth-child(4) {
            width: 300px;
            height: 300px;
            animation-duration: 5s;
            animation-delay: 1.5s;
            border-color: rgba(255, 0, 255, 0.2);
        }
        @keyframes corePulse {
            0%, 100% { 
                transform: translate(-50%, -50%) scale(1); 
                opacity: 0.4; 
                box-shadow: 0 0 30px rgba(0, 255, 255, 0.2);
            }
            50% { 
                transform: translate(-50%, -50%) scale(1.1); 
                opacity: 0.8; 
                box-shadow: 0 0 60px rgba(0, 255, 255, 0.4), 0 0 100px rgba(255, 0, 255, 0.2);
            }
        }
        .hero-title-container {
            position: relative;
            margin-bottom: 20px;
            z-index: 1;
        }
        .hero-title {
            font-family: 'Orbitron', sans-serif;
            font-size: 4.5rem;
            font-weight: 900;
            background: linear-gradient(90deg, 
                #00ffff 0%, 
                #00d4ff 20%, 
                #ff00ff 50%, 
                #ff0080 70%, 
                #00ffff 100%);
            background-size: 400% 100%;
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            background-clip: text;
            animation: titleGlitch 8s ease-in-out infinite, titleGradient 6s ease infinite;
            letter-spacing: 8px;
            position: relative;
            display: inline-block;
            filter: drop-shadow(0 0 30px rgba(0, 255, 255, 0.5));
        }
        @keyframes titleGlitch {
            0%, 90%, 100% { 
                transform: translateX(0);
                filter: drop-shadow(0 0 30px rgba(0, 255, 255, 0.5));
            }
            92% { 
                transform: translateX(-2px);
                filter: drop-shadow(0 0 30px rgba(255, 0, 255, 0.5));
            }
            94% { 
                transform: translateX(2px);
                filter: drop-shadow(0 0 30px rgba(0, 255, 255, 0.5));
            }
            96% { 
                transform: translateX(-1px);
                filter: drop-shadow(0 0 30px rgba(255, 0, 255, 0.5));
            }
            98% { 
                transform: translateX(1px);
                filter: drop-shadow(0 0 30px rgba(0, 255, 255, 0.5));
            }
        }
        @keyframes titleGradient {
            0%, 100% { background-position: 0% 50%; }
            50% { background-position: 100% 50%; }
        }
        .hero-subtitle {
            font-family: 'Orbitron', sans-serif;
            font-size: 1.1rem;
            color: rgba(0, 255, 255, 0.8);
            font-weight: 400;
            letter-spacing: 8px;
            text-transform: uppercase;
            position: relative;
            display: inline-block;
            opacity: 0;
            animation: subtitleFade 1.5s ease-out 0.8s forwards;
        }
        @keyframes subtitleFade {
            from { opacity: 0; transform: translateY(25px); }
            to { opacity: 1; transform: translateY(0); }
        }
        .hero-subtitle::before,
        .hero-subtitle::after {
            content: '';
            position: absolute;
            top: 50%;
            width: 80px;
            height: 2px;
            background: linear-gradient(90deg, transparent, #00ffff, #ff00ff);
        }
        .hero-subtitle::before {
            right: 100%;
            margin-right: 20px;
        }
        .hero-subtitle::after {
            left: 100%;
            margin-left: 20px;
            background: linear-gradient(90deg, #ff00ff, #00ffff, transparent);
        }
        .hero-stats {
            display: flex;
            justify-content: center;
            gap: 60px;
            margin-top: 50px;
            position: relative;
            z-index: 1;
        }
        .stat-item {
            text-align: center;
            position: relative;
        }
        .stat-number {
            font-family: 'Orbitron', sans-serif;
            font-size: 2.8rem;
            font-weight: 800;
            color: #00ffff;
            text-shadow: 0 0 20px rgba(0, 255, 255, 0.8);
            position: relative;
        }
        .stat-label {
            font-size: 0.85rem;
            color: #6b7280;
            margin-top: 8px;
            letter-spacing: 2px;
        }
        .stat-item::before {
            content: '';
            position: absolute;
            top: 50%;
            right: -30px;
            transform: translateY(-50%);
            width: 1px;
            height: 40px;
            background: linear-gradient(180deg, transparent, rgba(0, 255, 255, 0.5), transparent);
        }
        .stat-item:last-child::before {
            display: none;
        }
        .quick-actions {
            display: grid;
            grid-template-columns: repeat(4, 1fr);
            gap: 18px;
            padding: 0 20px;
            max-width: 560px;
            margin: 0 auto 60px;
            position: relative;
            z-index: 10;
        }
        .quick-card {
            background: rgba(0, 0, 0, 0.4);
            backdrop-filter: blur(80px);
            -webkit-backdrop-filter: blur(80px);
            border-radius: 24px;
            padding: 28px 14px;
            text-align: center;
            border: 1px solid rgba(0, 255, 255, 0.15);
            transition: all 0.5s cubic-bezier(0.34, 1.56, 0.64, 1);
            position: relative;
            overflow: hidden;
        }
        .quick-card::before {
            content: '';
            position: absolute;
            top: 0;
            left: 0;
            right: 0;
            height: 3px;
            background: linear-gradient(90deg, #00ffff, #ff00ff, #00ffff);
            background-size: 200% 100%;
            transform: scaleX(0);
            transition: transform 0.5s cubic-bezier(0.34, 1.56, 0.64, 1);
            animation: borderGlow 3s ease infinite;
        }
        @keyframes borderGlow {
            0%, 100% { background-position: 0% 50%; }
            50% { background-position: 100% 50%; }
        }
        .quick-card::after {
            content: '';
            position: absolute;
            top: -50%;
            left: -50%;
            width: 150%;
            height: 150%;
            background: radial-gradient(circle, rgba(0, 255, 255, 0.15) 0%, transparent 60%);
            transform: scale(0);
            transition: transform 0.6s cubic-bezier(0.34, 1.56, 0.64, 1);
        }
        .quick-card:hover {
            transform: translateY(-20px) scale(1.08);
            border-color: rgba(0, 255, 255, 0.5);
            box-shadow: 
                0 50px 100px rgba(0, 0, 0, 0.5),
                0 0 50px rgba(0, 255, 255, 0.3),
                0 0 100px rgba(255, 0, 255, 0.2),
                inset 0 0 30px rgba(0, 255, 255, 0.05);
        }
        .quick-card:hover::before {
            transform: scaleX(1);
        }
        .quick-card:hover::after {
            transform: scale(1);
        }
        .quick-icon {
            font-size: 3rem;
            margin-bottom: 14px;
            transition: transform 0.5s cubic-bezier(0.34, 1.56, 0.64, 1), filter 0.4s;
            display: inline-block;
        }
        .quick-card:hover .quick-icon {
            transform: scale(1.5) rotate(15deg);
            filter: drop-shadow(0 0 30px rgba(0, 255, 255, 0.9));
        }
        .quick-label {
            font-size: 0.95rem;
            color: #e5e7eb;
            font-weight: 600;
            letter-spacing: 2px;
            text-transform: uppercase;
            position: relative;
        }
        .features-section {
            max-width: 580px;
            margin: 80px auto;
            padding: 0 20px;
            position: relative;
            z-index: 10;
        }
        .section-title {
            font-family: 'Orbitron', sans-serif;
            font-size: 1.4rem;
            font-weight: 700;
            margin-bottom: 30px;
            padding-left: 16px;
            position: relative;
            display: flex;
            align-items: center;
            gap: 14px;
            color: #00ffff;
            letter-spacing: 3px;
        }
        .section-title::before {
            content: '';
            position: absolute;
            left: 0;
            top: 50%;
            transform: translateY(-50%);
            width: 4px;
            height: 28px;
            background: linear-gradient(180deg, #00ffff, #ff00ff);
            border-radius: 2px;
            box-shadow: 0 0 20px rgba(0, 255, 255, 0.6);
        }
        .section-title::after {
            content: '';
            flex: 1;
            height: 1px;
            background: linear-gradient(90deg, rgba(0, 255, 255, 0.5), rgba(255, 0, 255, 0.3), transparent);
        }
        .feature-card {
            background: rgba(0, 0, 0, 0.35);
            backdrop-filter: blur(60px);
            border-radius: 24px;
            padding: 26px;
            margin-bottom: 20px;
            border: 1px solid rgba(0, 255, 255, 0.1);
            transition: all 0.5s cubic-bezier(0.34, 1.56, 0.64, 1);
            display: flex;
            gap: 20px;
            position: relative;
            overflow: hidden;
        }
        .feature-card::before {
            content: '';
            position: absolute;
            left: 0;
            top: 0;
            bottom: 0;
            width: 5px;
            background: linear-gradient(180deg, #00ffff, #ff00ff);
            transform: scaleY(0);
            transition: transform 0.5s cubic-bezier(0.34, 1.56, 0.64, 1);
            border-radius: 3px;
            box-shadow: 0 0 20px rgba(0, 255, 255, 0.5);
        }
        .feature-card::after {
            content: '';
            position: absolute;
            top: -60%;
            right: -60%;
            width: 180px;
            height: 180px;
            background: radial-gradient(circle, rgba(0, 255, 255, 0.12) 0%, transparent 70%);
            border-radius: 50%;
            transition: transform 0.5s cubic-bezier(0.34, 1.56, 0.64, 1);
        }
        .feature-card:hover {
            transform: translateX(16px);
            border-color: rgba(0, 255, 255, 0.4);
            box-shadow: 
                0 25px 60px rgba(0, 0, 0, 0.5),
                0 0 40px rgba(0, 255, 255, 0.15),
                inset 0 0 40px rgba(0, 255, 255, 0.05);
        }
        .feature-card:hover::before {
            transform: scaleY(1);
        }
        .feature-card:hover::after {
            transform: scale(2);
        }
        .feature-icon {
            width: 56px;
            height: 56px;
            border-radius: 16px;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 1.8rem;
            flex-shrink: 0;
            background: linear-gradient(135deg, rgba(0, 255, 255, 0.15), rgba(255, 0, 255, 0.15));
            border: 1px solid rgba(0, 255, 255, 0.2);
            transition: all 0.5s cubic-bezier(0.34, 1.56, 0.64, 1);
            position: relative;
        }
        .feature-icon::before {
            content: '';
            position: absolute;
            top: 0;
            left: 0;
            right: 0;
            bottom: 0;
            background: linear-gradient(135deg, rgba(255, 255, 255, 0.1), transparent);
            border-radius: 16px;
        }
        .feature-card:hover .feature-icon {
            transform: scale(1.3);
            background: linear-gradient(135deg, rgba(0, 255, 255, 0.3), rgba(255, 0, 255, 0.3));
            box-shadow: 0 0 30px rgba(0, 255, 255, 0.4);
        }
        .feature-content {
            flex: 1;
        }
        .feature-title {
            font-size: 1.1rem;
            font-weight: 600;
            margin-bottom: 8px;
            color: #fff;
            transition: color 0.35s;
        }
        .feature-card:hover .feature-title {
            color: #00ffff;
        }
        .feature-desc {
            font-size: 0.9rem;
            color: #9ca3af;
            line-height: 1.6;
        }
        .news-section {
            max-width: 580px;
            margin: 80px auto;
            padding: 0 20px;
            position: relative;
            z-index: 10;
        }
        .news-card {
            background: rgba(0, 0, 0, 0.35);
            backdrop-filter: blur(60px);
            border-radius: 22px;
            padding: 24px;
            margin-bottom: 18px;
            border: 1px solid rgba(0, 255, 255, 0.08);
            transition: all 0.5s cubic-bezier(0.34, 1.56, 0.64, 1);
            position: relative;
            overflow: hidden;
        }
        .news-card::before {
            content: '';
            position: absolute;
            top: 0;
            left: 0;
            right: 0;
            height: 3px;
            background: linear-gradient(90deg, #00ffff, #ff00ff, transparent);
            transform: scaleX(0);
            transition: transform 0.5s cubic-bezier(0.34, 1.56, 0.64, 1);
        }
        .news-card:hover {
            border-color: rgba(0, 255, 255, 0.3);
            transform: translateY(-10px);
            box-shadow: 
                0 30px 70px rgba(0, 0, 0, 0.5),
                0 0 50px rgba(0, 255, 255, 0.12);
        }
        .news-card:hover::before {
            transform: scaleX(1);
        }
        .news-header {
            display: flex;
            align-items: center;
            gap: 14px;
            margin-bottom: 16px;
        }
        .news-tag {
            padding: 6px 16px;
            border-radius: 16px;
            font-size: 0.8rem;
            font-weight: 600;
            background: linear-gradient(135deg, rgba(0, 255, 255, 0.2), rgba(255, 0, 255, 0.2));
            color: #00ffff;
            border: 1px solid rgba(0, 255, 255, 0.3);
            box-shadow: 0 0 15px rgba(0, 255, 255, 0.2);
        }
        .news-time {
            font-size: 0.82rem;
            color: #6b7280;
        }
        .news-title {
            font-size: 1.05rem;
            font-weight: 600;
            color: #fff;
            line-height: 1.6;
            margin-bottom: 12px;
            transition: color 0.35s;
        }
        .news-card:hover .news-title {
            color: #00ffff;
        }
        .news-preview {
            font-size: 0.9rem;
            color: #9ca3af;
            line-height: 1.7;
            display: -webkit-box;
            -webkit-line-clamp: 2;
            -webkit-box-orient: vertical;
            overflow: hidden;
        }
        .cyber-lines {
            position: fixed;
            top: 0;
            left: 15px;
            width: 2px;
            height: 100%;
            background: linear-gradient(180deg, 
                transparent 0%, 
                rgba(0, 255, 255, 0.7) 20%, 
                rgba(255, 0, 255, 0.5) 50%, 
                rgba(0, 255, 255, 0.7) 80%, 
                transparent 100%);
            z-index: 5;
            animation: cyberLine 8s ease-in-out infinite;
            border-radius: 1px;
            box-shadow: 0 0 15px rgba(0, 255, 255, 0.5);
        }
        .cyber-lines.right {
            left: auto;
            right: 15px;
            background: linear-gradient(180deg, 
                transparent 0%, 
                rgba(255, 0, 255, 0.5) 20%, 
                rgba(0, 255, 255, 0.7) 50%, 
                rgba(255, 0, 255, 0.5) 80%, 
                transparent 100%);
            animation-delay: 4s;
        }
        @keyframes cyberLine {
            0%, 100% { 
                opacity: 0.4; 
                box-shadow: 0 0 15px rgba(0, 255, 255, 0.3);
            }
            50% { 
                opacity: 0.9; 
                box-shadow: 0 0 30px rgba(0, 255, 255, 0.6), 0 0 50px rgba(255, 0, 255, 0.3);
            }
        }
        .floating-particles {
            position: fixed;
            width: 4px;
            height: 4px;
            border-radius: 50%;
            background: #00ffff;
            pointer-events: none;
            z-index: 5;
            animation: floatParticle 15s ease-in-out infinite;
            box-shadow: 0 0 10px rgba(0, 255, 255, 0.8);
        }
        .floating-particles:nth-child(1) { top: 10%; left: 10%; animation-delay: 0s; }
        .floating-particles:nth-child(2) { top: 20%; left: 85%; animation-delay: 3s; background: #ff00ff; }
        .floating-particles:nth-child(3) { top: 40%; left: 15%; animation-delay: 6s; }
        .floating-particles:nth-child(4) { top: 60%; left: 90%; animation-delay: 9s; background: #ff00ff; }
        .floating-particles:nth-child(5) { top: 80%; left: 20%; animation-delay: 12s; }
        @keyframes floatParticle {
            0%, 100% { transform: translate(0, 0) scale(1); opacity: 0.3; }
            25% { transform: translate(30px, -40px) scale(1.5); opacity: 0.8; }
            50% { transform: translate(-20px, -60px) scale(0.8); opacity: 0.5; }
            75% { transform: translate(40px, -30px) scale(1.2); opacity: 0.7; }
        }
        .bottom-nav {
            position: fixed;
            bottom: 0;
            left: 0;
            right: 0;
            background: rgba(10, 10, 15, 0.95);
            backdrop-filter: blur(100px);
            -webkit-backdrop-filter: blur(100px);
            padding: 16px 0 28px;
            display: flex;
            justify-content: space-around;
            z-index: 1000;
            border-top: 1px solid rgba(0, 255, 255, 0.1);
            box-shadow: 
                0 0 30px rgba(0, 0, 0, 0.5),
                inset 0 1px 0 rgba(255, 255, 255, 0.05);
        }
        .nav-item {
            display: flex;
            flex-direction: column;
            align-items: center;
            gap: 10px;
            color: #6b7280;
            text-decoration: none;
            font-size: 0.78rem;
            transition: all 0.5s cubic-bezier(0.34, 1.56, 0.64, 1);
            padding: 12px 22px;
            border-radius: 24px;
            position: relative;
        }
        .nav-item::before {
            content: '';
            position: absolute;
            top: 0;
            left: 50%;
            transform: translateX(-50%);
            width: 0;
            height: 3px;
            background: linear-gradient(90deg, #00ffff, #ff00ff);
            border-radius: 2px;
            transition: width 0.5s cubic-bezier(0.34, 1.56, 0.64, 1);
            box-shadow: 0 0 15px rgba(0, 255, 255, 0.7);
        }
        .nav-item.active, .nav-item:hover {
            color: #00ffff;
            transform: translateY(-12px);
        }
        .nav-item.active::before, .nav-item:hover::before {
            width: 70%;
        }
        .nav-item.active span:first-child, .nav-item:hover span:first-child {
            filter: drop-shadow(0 0 25px rgba(0, 255, 255, 0.9));
        }
        .nav-item span:first-child {
            font-size: 1.7rem;
            transition: filter 0.5s, transform 0.5s cubic-bezier(0.34, 1.56, 0.64, 1);
        }
        .nav-item.active span:first-child, .nav-item:hover span:first-child {
            transform: scale(1.4);
        }
        .scroll-indicator {
            position: fixed;
            top: 68px;
            left: 0;
            right: 0;
            height: 4px;
            background: linear-gradient(90deg, #00ffff, #ff00ff, #00ffff);
            background-size: 200% 100%;
            transform: scaleX(0);
            transform-origin: left;
            z-index: 1001;
            transition: transform 0.15s;
            border-radius: 2px;
            box-shadow: 0 0 15px rgba(0, 255, 255, 0.7);
            animation: indicatorGlow 3s ease infinite;
        }
        @keyframes indicatorGlow {
            0%, 100% { 
                background-position: 0% 50%;
                box-shadow: 0 0 15px rgba(0, 255, 255, 0.7);
            }
            50% { 
                background-position: 100% 50%;
                box-shadow: 0 0 25px rgba(255, 0, 255, 0.7);
            }
        }
        .footer {
            padding: 120px 20px 140px;
            text-align: center;
            color: #6b7280;
            font-size: 0.85rem;
            position: relative;
            z-index: 10;
        }
        .footer::before {
            content: '';
            position: absolute;
            top: 80px;
            left: 50%;
            transform: translateX(-50%);
            width: 150px;
            height: 2px;
            background: linear-gradient(90deg, transparent, rgba(0, 255, 255, 0.5), rgba(255, 0, 255, 0.5), transparent);
        }
        .footer-links {
            display: flex;
            justify-content: center;
            gap: 30px;
            margin-bottom: 20px;
            font-size: 0.8rem;
        }
        .footer-links a {
            color: #6b7280;
            text-decoration: none;
            transition: color 0.3s;
        }
        .footer-links a:hover {
            color: #00ffff;
        }
        .copyright {
            letter-spacing: 2px;
        }
        @media (min-width: 768px) {
            .hero-title {
                font-size: 6.5rem;
            }
            .hero-grid {
                width: 800px;
                height: 800px;
            }
            .hero-core {
                width: 400px;
                height: 400px;
            }
            .core-ring:nth-child(1) { width: 150px; height: 150px; }
            .core-ring:nth-child(2) { width: 250px; height: 250px; }
            .core-ring:nth-child(3) { width: 350px; height: 350px; }
            .core-ring:nth-child(4) { width: 400px; height: 400px; }
            .quick-actions {
                max-width: 680px;
                gap: 24px;
            }
            .features-section, .news-section {
                max-width: 680px;
            }
            .hero-stats {
                gap: 100px;
            }
            .stat-number {
                font-size: 3.5rem;
            }
            .cyber-lines {
                left: 30px;
            }
            .cyber-lines.right {
                right: 30px;
            }
        }
    </style>
</head>
<body>
    <div id="bg-container"></div>
    <canvas id="globe-canvas"></canvas>
    <div class="gradient-overlay"></div>
    <div class="noise-overlay"></div>
    <div class="scanline"></div>
    
    <div class="cyber-lines"></div>
    <div class="cyber-lines right"></div>
    <div class="floating-particles"></div>
    <div class="floating-particles"></div>
    <div class="floating-particles"></div>
    <div class="floating-particles"></div>
    <div class="floating-particles"></div>
    
    <div class="scroll-indicator" id="scrollIndicator"></div>
    
    <header class="header">
        <div class="logo">YUNDA</div>
        <div class="header-actions">
            <span class="header-action">🔍</span>
            <span class="header-action">🔔</span>
        </div>
    </header>

    <section class="hero-section">
        <div class="hero-grid"></div>
        <div class="hero-core">
            <div class="core-ring"></div>
            <div class="core-ring"></div>
            <div class="core-ring"></div>
            <div class="core-ring"></div>
        </div>
        <div class="hero-title-container">
            <h1 class="hero-title">YUNNAN</h1>
        </div>
        <p class="hero-subtitle">University Campus Hub</p>
        <div class="hero-stats">
            <div class="stat-item">
                <div class="stat-number">100K+</div>
                <div class="stat-label">学生</div>
            </div>
            <div class="stat-item">
                <div class="stat-number">200+</div>
                <div class="stat-label">建筑</div>
            </div>
            <div class="stat-item">
                <div class="stat-number">50+</div>
                <div class="stat-label">食堂</div>
            </div>
        </div>
    </section>

    <section class="quick-actions">
        <div class="quick-card" onclick="location.href='schedule.html'">
            <span class="quick-icon">📅</span>
            <span class="quick-label">课表</span>
        </div>
        <div class="quick-card" onclick="location.href='canteen.html'">
            <span class="quick-icon">🍜</span>
            <span class="quick-label">食堂</span>
        </div>
        <div class="quick-card" onclick="location.href='campus-map.html'">
            <span class="quick-icon">🗺️</span>
            <span class="quick-label">地图</span>
        </div>
        <div class="quick-card" onclick="location.href='lost-found.html'">
            <span class="quick-icon">🔍</span>
            <span class="quick-label">招领</span>
        </div>
    </section>

    <section class="features-section">
        <h2 class="section-title">SERVICES</h2>
        <div class="feature-card" onclick="location.href='schedule.html'">
            <div class="feature-icon">📅</div>
            <div class="feature-content">
                <div class="feature-title">课表查询</div>
                <div class="feature-desc">智能课表系统，实时查看课程安排，快速定位教室位置</div>
            </div>
        </div>
        <div class="feature-card" onclick="location.href='canteen.html'">
            <div class="feature-icon">🍜</div>
            <div class="feature-content">
                <div class="feature-title">食堂菜单</div>
                <div class="feature-desc">浏览各食堂今日菜单，AI美食推荐，扫码点餐</div>
            </div>
        </div>
        <div class="feature-card" onclick="location.href='campus-map.html'">
            <div class="feature-icon">🗺️</div>
            <div class="feature-content">
                <div class="feature-title">校园导航</div>
                <div class="feature-desc">3D校园地图，自习室查询，实时导航指引</div>
            </div>
        </div>
        <div class="feature-card" onclick="location.href='contacts.html'">
            <div class="feature-icon">📞</div>
            <div class="feature-content">
                <div class="feature-title">常用电话</div>
                <div class="feature-desc">学校各部门联系方式，紧急求助一键拨打</div>
            </div>
        </div>
        <div class="feature-card" onclick="location.href='lost-found.html'">
            <div class="feature-icon">🔍</div>
            <div class="feature-content">
                <div class="feature-title">失物招领</div>
                <div class="feature-desc">智能匹配系统，帮助失物快速回家</div>
            </div>
        </div>
    </section>

    <section class="news-section">
        <h2 class="section-title">NEWS</h2>
        <div class="news-card">
            <div class="news-header">
                <span class="news-tag">NOTICE</span>
                <span class="news-time">2小时前</span>
            </div>
            <div class="news-title">秋季学期体质健康测试通知</div>
            <div class="news-preview">根据教育部要求，我校将于10月15日至11月30日开展学生体质健康测试工作...</div>
        </div>
        <div class="news-card">
            <div class="news-header">
                <span class="news-tag">EVENT</span>
                <span class="news-time">5小时前</span>
            </div>
            <div class="news-title">云大讲坛：人工智能与未来教育</div>
            <div class="news-preview">特邀清华大学教授来校讲学，探讨AI对教育领域的深刻影响...</div>
        </div>
        <div class="news-card">
            <div class="news-header">
                <span class="news-tag">RESEARCH</span>
                <span class="news-time">昨天</span>
            </div>
            <div class="news-title">我校团队在Nature子刊发表重要成果</div>
            <div class="news-preview">生命科学学院科研团队在植物抗逆机制研究方面取得重大突破...</div>
        </div>
    </section>

    <footer class="footer">
        <div class="footer-links">
            <a href="#">关于我们</a>
            <a href="#">联系我们</a>
            <a href="#">隐私政策</a>
            <a href="#">使用条款</a>
        </div>
        <p class="copyright">YUNDA CAMPUS HUB © 2024</p>
    </footer>

    <nav class="bottom-nav">
        <a href="index.html" class="nav-item active">
            <span>🏠</span>
            <span>首页</span>
        </a>
        <a href="schedule.html" class="nav-item">
            <span>📅</span>
            <span>课表</span>
        </a>
        <a href="canteen.html" class="nav-item">
            <span>🍜</span>
            <span>食堂</span>
        </a>
        <a href="campus-map.html" class="nav-item">
            <span>🗺️</span>
            <span>地图</span>
        </a>
        <a href="contacts.html" class="nav-item">
            <span>👤</span>
            <span>更多</span>
        </a>
    </nav>

    <script>
        let scene, camera, renderer, globe;
        let particles = [];
        let animationId;

        function initGlobe() {
            const canvas = document.getElementById('globe-canvas');
            scene = new THREE.Scene();
            
            const width = window.innerWidth;
            const height = window.innerHeight;
            camera = new THREE.PerspectiveCamera(60, width / height, 0.1, 1000);
            camera.position.z = 3;
            
            renderer = new THREE.WebGLRenderer({ canvas, antialias: true, alpha: true });
            renderer.setSize(width, height);
            renderer.setPixelRatio(window.devicePixelRatio);

            const globeGeometry = new THREE.SphereGeometry(1.2, 64, 64);
            const globeMaterial = new THREE.ShaderMaterial({
                vertexShader: `
                    varying vec2 vUv;
                    varying vec3 vNormal;
                    varying vec3 vPosition;
                    void main() {
                        vUv = uv;
                        vNormal = normalize(normalMatrix * normal);
                        vPosition = position;
                        gl_Position = projectionMatrix * modelViewMatrix * vec4(position, 1.0);
                    }
                `,
                fragmentShader: `
                    varying vec2 vUv;
                    varying vec3 vNormal;
                    varying vec3 vPosition;
                    void main() {
                        float lat = atan(vPosition.z, sqrt(vPosition.x * vPosition.x + vPosition.y * vPosition.y));
                        float lon = atan(vPosition.y, vPosition.x);
                        
                        float pattern = sin(lat * 8.0) * cos(lon * 8.0);
                        pattern = smoothstep(-0.3, 0.3, pattern);
                        
                        vec3 color1 = vec3(0.0, 0.8, 0.8);
                        vec3 color2 = vec3(0.8, 0.0, 0.8);
                        vec3 color3 = vec3(0.1, 0.1, 0.2);
                        
                        vec3 finalColor = mix(color3, mix(color1, color2, vUv.x), pattern * 0.5);
                        
                        float rim = 1.0 - max(0.0, dot(vNormal, vec3(0.0, 0.0, 1.0)));
                        rim = pow(rim, 3.0);
                        finalColor += vec3(0.3, 0.6, 0.8) * rim * 0.5;
                        
                        gl_FragColor = vec4(finalColor, 0.4);
                    }
                `,
                transparent: true,
                side: THREE.DoubleSide
            });
            
            globe = new THREE.Mesh(globeGeometry, globeMaterial);
            scene.add(globe);

            const particleCount = 200;
            for (let i = 0; i < particleCount; i++) {
                const geometry = new THREE.SphereGeometry(0.008, 8, 8);
                const material = new THREE.MeshBasicMaterial({
                    color: Math.random() > 0.5 ? 0x00ffff : 0xff00ff,
                    transparent: true,
                    opacity: 0.6 + Math.random() * 0.4
                });
                const particle = new THREE.Mesh(geometry, material);
                particle.position.set(
                    (Math.random() - 0.5) * 8,
                    (Math.random() - 0.5) * 8,
                    (Math.random() - 0.5) * 8
                );
                particle.userData.speed = 0.002 + Math.random() * 0.003;
                particle.userData.angle = Math.random() * Math.PI * 2;
                particles.push(particle);
                scene.add(particle);
            }

            const ringGeometry = new THREE.RingGeometry(1.8, 1.85, 64);
            const ringMaterial = new THREE.MeshBasicMaterial({
                color: 0x00ffff,
                transparent: true,
                opacity: 0.3,
                side: THREE.DoubleSide
            });
            const ring = new THREE.Mesh(ringGeometry, ringMaterial);
            ring.rotation.x = Math.PI / 2;
            scene.add(ring);
        }

        function animateGlobe() {
            animationId = requestAnimationFrame(animateGlobe);
            
            if (globe) {
                globe.rotation.y += 0.002;
                globe.rotation.x += 0.0005;
            }
            
            particles.forEach(particle => {
                particle.userData.angle += 0.02;
                particle.position.x += Math.cos(particle.userData.angle) * particle.userData.speed;
                particle.position.y += Math.sin(particle.userData.angle) * particle.userData.speed;
                particle.position.z += Math.sin(particle.userData.angle * 0.5) * particle.userData.speed * 0.5;
            });
            
            renderer.render(scene, camera);
        }

        function handleResize() {
            const width = window.innerWidth;
            const height = window.innerHeight;
            camera.aspect = width / height;
            camera.updateProjectionMatrix();
            renderer.setSize(width, height);
        }

        const cyberCursor = document.createElement('div');
        cyberCursor.className = 'cyber-cursor';
        document.body.appendChild(cyberCursor);

        const cyberRing = document.createElement('div');
        cyberRing.className = 'cyber-ring';
        document.body.appendChild(cyberRing);

        let mouseX = 0, mouseY = 0;
        let cursorX = 0, cursorY = 0;
        let ringX = 0, ringY = 0;

        function animateCursor() {
            cursorX += (mouseX - cursorX) * 0.12;
            cursorY += (mouseY - cursorY) * 0.12;
            ringX += (mouseX - ringX) * 0.06;
            ringY += (mouseY - ringY) * 0.06;

            cyberCursor.style.left = cursorX - 4 + 'px';
            cyberCursor.style.top = cursorY - 4 + 'px';
            cyberRing.style.left = ringX - 22.5 + 'px';
            cyberRing.style.top = ringY - 22.5 + 'px';

            requestAnimationFrame(animateCursor);
        }

        document.addEventListener('mousemove', (e) => {
            mouseX = e.clientX;
            mouseY = e.clientY;
        });

        document.querySelectorAll('button, a, [onclick], .quick-card, .feature-card, .news-card, .nav-item, .header-action').forEach(el => {
            el.addEventListener('mouseenter', () => {
                cyberCursor.classList.add('cyber-cursor-hover');
                cyberRing.classList.add('cyber-ring-hover');
            });
            el.addEventListener('mouseleave', () => {
                cyberCursor.classList.remove('cyber-cursor-hover');
                cyberRing.classList.remove('cyber-ring-hover');
            });
        });

        function updateScrollIndicator() {
            const scrollTop = window.scrollY;
            const docHeight = document.documentElement.scrollHeight - window.innerHeight;
            const scrollPercent = scrollTop / docHeight;
            document.getElementById('scrollIndicator').style.transform = `scaleX(${scrollPercent})`;
        }

        gsap.registerPlugin(ScrollTrigger);

        gsap.from('.quick-card', {
            y: 40,
            opacity: 0,
            stagger: 0.12,
            duration: 0.9,
            ease: 'power2.out',
            scrollTrigger: {
                trigger: '.quick-actions',
                start: 'top 75%',
            }
        });

        gsap.from('.feature-card', {
            x: -40,
            opacity: 0,
            stagger: 0.14,
            duration: 0.8,
            ease: 'power2.out',
            scrollTrigger: {
                trigger: '.features-section',
                start: 'top 80%',
            }
        });

        gsap.from('.news-card', {
            y: 30,
            opacity: 0,
            stagger: 0.12,
            duration: 0.85,
            ease: 'power2.out',
            scrollTrigger: {
                trigger: '.news-section',
                start: 'top 80%',
            }
        });

        gsap.from('.stat-number', {
            scale: 0,
            opacity: 0,
            stagger: 0.2,
            duration: 0.8,
            ease: 'elastic.out(1, 0.5)',
            scrollTrigger: {
                trigger: '.hero-stats',
                start: 'top 60%',
            }
        });

        window.addEventListener('resize', () => {
            handleResize();
        });

        window.addEventListener('scroll', updateScrollIndicator);

        initGlobe();
        animateGlobe();
        animateCursor();
        updateScrollIndicator();
    </script>
</body>
</html>