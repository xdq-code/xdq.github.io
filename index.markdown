---
layout: home
title: 云南大学 · 校园生活
---

<!DOCTYPE html>
<html lang="zh-CN">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>云大校园通</title>
    <link href="https://fonts.googleapis.com/css2?family=Noto+Sans+SC:wght@300;400;500;700&display=swap" rel="stylesheet">
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            cursor: none;
        }
        body {
            font-family: 'Noto Sans SC', -apple-system, BlinkMacSystemFont, sans-serif;
            background: #000;
            color: #fff;
            overflow-x: hidden;
            min-height: 100vh;
        }
        .cursor {
            position: fixed;
            width: 20px;
            height: 20px;
            border-radius: 50%;
            background: linear-gradient(135deg, #f09433 0%, #e6683c 25%, #dc2743 50%, #cc2366 75%, #bc1888 100%);
            pointer-events: none;
            z-index: 9999;
            mix-blend-mode: screen;
            transition: transform 0.15s ease-out;
        }
        .cursor::after {
            content: '';
            position: absolute;
            top: 50%;
            left: 50%;
            transform: translate(-50%, -50%);
            width: 8px;
            height: 8px;
            border-radius: 50%;
            background: #fff;
        }
        .cursor-hover {
            transform: scale(1.5);
            opacity: 0.7;
        }
        .particles-bg {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            pointer-events: none;
            z-index: 0;
            background: radial-gradient(ellipse at 50% 0%, rgba(240,147,51,0.1) 0%, transparent 50%),
                        radial-gradient(ellipse at 0% 100%, rgba(102,126,234,0.08) 0%, transparent 50%),
                        radial-gradient(ellipse at 100% 100%, rgba(220,39,67,0.05) 0%, transparent 50%);
        }
        .particle {
            position: absolute;
            width: 4px;
            height: 4px;
            background: rgba(255,255,255,0.3);
            border-radius: 50%;
            animation: float 6s infinite ease-in-out;
        }
        @keyframes float {
            0%, 100% { transform: translateY(0) translateX(0); opacity: 0.3; }
            50% { transform: translateY(-20px) translateX(10px); opacity: 0.8; }
        }
        .instagram-header {
            position: fixed;
            top: 0;
            left: 0;
            right: 0;
            z-index: 1000;
            background: rgba(0,0,0,0.8);
            backdrop-filter: blur(20px);
            -webkit-backdrop-filter: blur(20px);
            padding: 12px 20px;
            display: flex;
            justify-content: space-between;
            align-items: center;
            border-bottom: 1px solid rgba(255,255,255,0.1);
            animation: slideDown 0.5s ease-out;
        }
        @keyframes slideDown {
            from { transform: translateY(-100%); opacity: 0; }
            to { transform: translateY(0); opacity: 1; }
        }
        .logo {
            font-size: 1.4rem;
            font-weight: 700;
            background: linear-gradient(135deg, #f09433 0%, #e6683c 25%, #dc2743 50%, #cc2366 75%, #bc1888 100%);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            background-clip: text;
            animation: gradientShift 3s ease infinite;
            background-size: 200% 200%;
        }
        @keyframes gradientShift {
            0% { background-position: 0% 50%; }
            50% { background-position: 100% 50%; }
            100% { background-position: 0% 50%; }
        }
        .header-icons {
            display: flex;
            gap: 20px;
            font-size: 1.3rem;
        }
        .header-icons span {
            cursor: pointer;
            transition: all 0.3s;
            position: relative;
        }
        .header-icons span:hover {
            transform: scale(1.2);
            filter: drop-shadow(0 0 10px rgba(240,147,51,0.5));
        }
        .stories-bar {
            padding: 70px 0 15px;
            background: rgba(0,0,0,0.6);
            backdrop-filter: blur(10px);
            overflow-x: auto;
            -webkit-overflow-scrolling: touch;
            animation: fadeInUp 0.6s ease-out 0.2s both;
        }
        @keyframes fadeInUp {
            from { transform: translateY(20px); opacity: 0; }
            to { transform: translateY(0); opacity: 1; }
        }
        .stories-bar::-webkit-scrollbar {
            display: none;
        }
        .stories-container {
            display: flex;
            gap: 15px;
            padding: 0 15px;
            min-width: max-content;
        }
        .story-item {
            display: flex;
            flex-direction: column;
            align-items: center;
            gap: 6px;
            cursor: pointer;
            position: relative;
        }
        .story-avatar {
            width: 66px;
            height: 66px;
            border-radius: 50%;
            padding: 2px;
            background: linear-gradient(135deg, #f09433 0%, #e6683c 25%, #dc2743 50%, #cc2366 75%, #bc1888 100%);
            position: relative;
            transition: all 0.3s ease;
        }
        .story-avatar:hover {
            transform: scale(1.1);
            box-shadow: 0 0 20px rgba(240,147,51,0.4);
        }
        .story-avatar-inner {
            width: 100%;
            height: 100%;
            border-radius: 50%;
            border: 2px solid #000;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 1.8rem;
            background: #1a1a1a;
            transition: background 0.3s;
        }
        .story-item:hover .story-avatar-inner {
            background: #222;
        }
        .story-name {
            font-size: 0.7rem;
            color: #aaa;
            max-width: 70px;
            overflow: hidden;
            text-overflow: ellipsis;
            white-space: nowrap;
            transition: color 0.3s;
        }
        .story-item:hover .story-name {
            color: #fff;
        }
        .feed-container {
            max-width: 470px;
            margin: 0 auto;
            padding: 15px 0 80px;
            position: relative;
            z-index: 1;
        }
        .post-card {
            background: rgba(17,17,17,0.8);
            backdrop-filter: blur(10px);
            border-radius: 16px;
            margin-bottom: 20px;
            overflow: hidden;
            border: 1px solid rgba(255,255,255,0.1);
            transition: all 0.3s ease;
            animation: cardAppear 0.5s ease-out backwards;
        }
        .post-card:hover {
            transform: translateY(-3px);
            border-color: rgba(255,255,255,0.2);
            box-shadow: 0 10px 40px rgba(0,0,0,0.3);
        }
        @keyframes cardAppear {
            from { transform: translateY(30px); opacity: 0; }
            to { transform: translateY(0); opacity: 1; }
        }
        .post-header {
            display: flex;
            align-items: center;
            padding: 12px 15px;
            gap: 10px;
        }
        .post-avatar {
            width: 36px;
            height: 36px;
            border-radius: 50%;
            background: linear-gradient(135deg, #667eea, #764ba2);
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 1.1rem;
            transition: transform 0.3s;
        }
        .post-avatar:hover {
            transform: scale(1.1);
        }
        .post-user {
            flex: 1;
        }
        .post-username {
            font-size: 0.85rem;
            font-weight: 600;
            color: #fff;
            transition: color 0.3s;
        }
        .post-username:hover {
            color: #f09433;
        }
        .post-location {
            font-size: 0.7rem;
            color: #888;
        }
        .post-more {
            color: #fff;
            font-size: 1.2rem;
            cursor: pointer;
            transition: transform 0.3s;
        }
        .post-more:hover {
            transform: rotate(90deg);
        }
        .post-image {
            width: 100%;
            aspect-ratio: 1;
            background: linear-gradient(135deg, #1a1a2e, #16213e);
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 5rem;
            position: relative;
            overflow: hidden;
        }
        .post-image::before {
            content: '';
            position: absolute;
            top: 0;
            left: 0;
            right: 0;
            bottom: 0;
            background: linear-gradient(45deg, transparent 40%, rgba(255,255,255,0.03) 50%, transparent 60%);
            animation: shimmer 3s infinite;
        }
        @keyframes shimmer {
            0% { transform: translateX(-100%); }
            100% { transform: translateX(100%); }
        }
        .post-actions {
            display: flex;
            justify-content: space-between;
            padding: 12px 15px;
        }
        .action-left, .action-right {
            display: flex;
            gap: 15px;
            font-size: 1.4rem;
        }
        .action-icon {
            cursor: pointer;
            transition: all 0.2s;
            position: relative;
        }
        .action-icon:hover {
            transform: scale(1.3);
        }
        .action-icon.like:hover {
            color: #e6683c;
        }
        .action-icon.like.liked {
            color: #e6683c;
            animation: likePop 0.3s ease;
        }
        @keyframes likePop {
            0% { transform: scale(1); }
            50% { transform: scale(1.5); }
            100% { transform: scale(1); }
        }
        .post-likes {
            padding: 0 15px 8px;
            font-size: 0.85rem;
            font-weight: 600;
        }
        .post-caption {
            padding: 0 15px 12px;
            font-size: 0.85rem;
            line-height: 1.5;
            color: #ccc;
        }
        .post-time {
            padding: 0 15px 12px;
            font-size: 0.7rem;
            color: #666;
        }
        .service-grid {
            display: grid;
            grid-template-columns: repeat(3, 1fr);
            gap: 1px;
            background: rgba(255,255,255,0.1);
            border-radius: 12px;
            overflow: hidden;
            margin: 0 15px 20px;
            animation: fadeInUp 0.6s ease-out 0.4s both;
        }
        .service-item {
            background: rgba(17,17,17,0.8);
            backdrop-filter: blur(10px);
            padding: 25px 10px;
            text-align: center;
            cursor: pointer;
            transition: all 0.3s;
            position: relative;
            overflow: hidden;
        }
        .service-item::before {
            content: '';
            position: absolute;
            top: 0;
            left: 0;
            right: 0;
            height: 3px;
            background: linear-gradient(90deg, transparent, #f09433, transparent);
            transform: scaleX(0);
            transition: transform 0.3s;
        }
        .service-item:hover {
            background: rgba(30,30,30,0.9);
            transform: translateY(-5px);
        }
        .service-item:hover::before {
            transform: scaleX(1);
        }
        .service-icon {
            font-size: 2rem;
            margin-bottom: 10px;
            filter: drop-shadow(0 4px 8px rgba(0,0,0,0.3));
            transition: transform 0.3s;
        }
        .service-item:hover .service-icon {
            transform: scale(1.2) rotate(5deg);
        }
        .service-name {
            font-size: 0.75rem;
            color: #aaa;
            transition: color 0.3s;
        }
        .service-item:hover .service-name {
            color: #fff;
        }
        .bottom-nav {
            position: fixed;
            bottom: 0;
            left: 0;
            right: 0;
            background: rgba(0,0,0,0.95);
            backdrop-filter: blur(20px);
            -webkit-backdrop-filter: blur(20px);
            padding: 12px 0;
            display: flex;
            justify-content: space-around;
            border-top: 1px solid rgba(255,255,255,0.1);
            z-index: 1000;
            animation: slideUp 0.5s ease-out;
        }
        @keyframes slideUp {
            from { transform: translateY(100%); opacity: 0; }
            to { transform: translateY(0); opacity: 1; }
        }
        .nav-item {
            font-size: 1.5rem;
            cursor: pointer;
            padding: 8px 20px;
            border-radius: 20px;
            transition: all 0.3s;
            position: relative;
        }
        .nav-item::after {
            content: '';
            position: absolute;
            bottom: -2px;
            left: 50%;
            transform: translateX(-50%);
            width: 0;
            height: 2px;
            background: linear-gradient(90deg, #f09433, #dc2743);
            transition: width 0.3s;
        }
        .nav-item:hover, .nav-item.active {
            background: rgba(255,255,255,0.08);
            transform: translateY(-2px);
        }
        .nav-item.active::after {
            width: 60%;
        }
        .section-title {
            padding: 20px 15px 15px;
            font-size: 1.1rem;
            font-weight: 700;
            color: #fff;
            display: flex;
            align-items: center;
            gap: 8px;
        }
        .section-title::before {
            content: '';
            width: 4px;
            height: 16px;
            background: linear-gradient(180deg, #f09433, #dc2743);
            border-radius: 2px;
        }
        .quick-access {
            display: grid;
            grid-template-columns: repeat(2, 1fr);
            gap: 12px;
            padding: 0 15px;
            margin-bottom: 20px;
            animation: fadeInUp 0.6s ease-out 0.6s both;
        }
        .quick-card {
            background: linear-gradient(135deg, rgba(102,126,234,0.25), rgba(118,75,162,0.25));
            border-radius: 18px;
            padding: 22px;
            cursor: pointer;
            transition: all 0.3s;
            border: 1px solid rgba(255,255,255,0.08);
            position: relative;
            overflow: hidden;
        }
        .quick-card::before {
            content: '';
            position: absolute;
            top: 0;
            left: 0;
            right: 0;
            bottom: 0;
            background: linear-gradient(135deg, rgba(255,255,255,0.05) 0%, transparent 50%);
            opacity: 0;
            transition: opacity 0.3s;
        }
        .quick-card:hover {
            transform: translateY(-5px) scale(1.02);
            border-color: rgba(255,255,255,0.2);
            box-shadow: 0 15px 40px rgba(102,126,234,0.2);
        }
        .quick-card:hover::before {
            opacity: 1;
        }
        .quick-card .icon {
            font-size: 2.2rem;
            margin-bottom: 12px;
            transition: transform 0.3s;
        }
        .quick-card:hover .icon {
            transform: scale(1.15);
        }
        .quick-card .title {
            font-size: 1rem;
            font-weight: 600;
            margin-bottom: 6px;
        }
        .quick-card .desc {
            font-size: 0.78rem;
            color: #aaa;
        }
        .quick-card.large {
            grid-column: span 2;
            background: linear-gradient(135deg, rgba(240,147,51,0.25), rgba(220,39,67,0.25));
        }
        .quick-card.large:hover {
            box-shadow: 0 15px 40px rgba(240,147,51,0.2);
        }
        .live-badge {
            display: inline-flex;
            align-items: center;
            gap: 5px;
            background: linear-gradient(135deg, #dc2743, #e6683c);
            color: white;
            padding: 4px 12px;
            border-radius: 20px;
            font-size: 0.7rem;
            font-weight: 600;
            margin-left: 10px;
            animation: livePulse 2s infinite;
        }
        @keyframes livePulse {
            0%, 100% { box-shadow: 0 0 0 0 rgba(220,39,67,0.4); }
            50% { box-shadow: 0 0 0 8px rgba(220,39,67,0); }
        }
        .live-dot {
            width: 6px;
            height: 6px;
            background: white;
            border-radius: 50%;
            animation: pulse 1.5s infinite;
        }
        @keyframes pulse {
            0%, 100% { opacity: 1; transform: scale(1); }
            50% { opacity: 0.6; transform: scale(0.8); }
        }
        .campus-info {
            background: linear-gradient(135deg, rgba(240,147,51,0.15), rgba(220,39,67,0.15));
            margin: 0 15px 20px;
            padding: 22px;
            border-radius: 18px;
            border: 1px solid rgba(255,255,255,0.08);
            transition: all 0.3s;
            animation: fadeInUp 0.6s ease-out 0.5s both;
        }
        .campus-info:hover {
            border-color: rgba(255,255,255,0.15);
            transform: translateY(-2px);
        }
        .campus-info h3 {
            font-size: 1rem;
            margin-bottom: 12px;
            display: flex;
            align-items: center;
            gap: 8px;
        }
        .campus-info p {
            font-size: 0.82rem;
            color: #aaa;
            line-height: 1.6;
        }
        .ripple-effect {
            position: absolute;
            border-radius: 50%;
            background: rgba(255,255,255,0.3);
            transform: scale(0);
            animation: ripple 0.6s linear;
            pointer-events: none;
        }
        @keyframes ripple {
            to { transform: scale(4); opacity: 0; }
        }
        .scroll-indicator {
            position: fixed;
            top: 70px;
            left: 0;
            right: 0;
            height: 3px;
            background: linear-gradient(90deg, #f09433, #dc2743);
            transform: scaleX(0);
            transform-origin: left;
            z-index: 1001;
            transition: transform 0.1s;
        }
        @media (max-width: 480px) {
            .feed-container {
                padding: 15px 0 80px;
            }
            .service-grid {
                margin: 0 10px 20px;
            }
            .nav-item {
                font-size: 1.3rem;
                padding: 6px 15px;
            }
        }
    </style>
</head>
<body>
    <div class="particles-bg" id="particles"></div>
    <div class="scroll-indicator" id="scrollIndicator"></div>
    
    <div class="instagram-header">
        <div class="logo">云大校园通</div>
        <div class="header-icons">
            <span>➕</span>
            <span>❤️</span>
            <span>💬</span>
        </div>
    </div>

    <div class="stories-bar">
        <div class="stories-container">
            <div class="story-item" onclick="location.href='schedule.html'">
                <div class="story-avatar">
                    <div class="story-avatar-inner">📚</div>
                </div>
                <span class="story-name">课表查询</span>
            </div>
            <div class="story-item" onclick="location.href='canteen.html'">
                <div class="story-avatar">
                    <div class="story-avatar-inner">🍜</div>
                </div>
                <span class="story-name">食堂菜单</span>
            </div>
            <div class="story-item" onclick="location.href='campus-map.html'">
                <div class="story-avatar">
                    <div class="story-avatar-inner">🗺️</div>
                </div>
                <span class="story-name">校园地图</span>
            </div>
            <div class="story-item" onclick="location.href='contacts.html'">
                <div class="story-avatar">
                    <div class="story-avatar-inner">📞</div>
                </div>
                <span class="story-name">常用电话</span>
            </div>
            <div class="story-item" onclick="location.href='lost-found.html'">
                <div class="story-avatar">
                    <div class="story-avatar-inner">🔍</div>
                </div>
                <span class="story-name">失物招领</span>
            </div>
            <div class="story-item">
                <div class="story-avatar">
                    <div class="story-avatar-inner">🏆</div>
                </div>
                <span class="story-name">今日推荐</span>
            </div>
        </div>
    </div>

    <div class="feed-container">
        <div class="section-title">📍 快捷服务</div>
        <div class="service-grid">
            <div class="service-item" onclick="rippleClick(this); location.href='schedule.html'">
                <div class="service-icon">📅</div>
                <div class="service-name">课表查询</div>
            </div>
            <div class="service-item" onclick="rippleClick(this); location.href='canteen.html'">
                <div class="service-icon">🍽️</div>
                <div class="service-name">食堂菜单</div>
            </div>
            <div class="service-item" onclick="rippleClick(this); location.href='campus-map.html'">
                <div class="service-icon">🗺️</div>
                <div class="service-name">校园地图</div>
            </div>
            <div class="service-item" onclick="rippleClick(this); location.href='contacts.html'">
                <div class="service-icon">📞</div>
                <div class="service-name">常用电话</div>
            </div>
            <div class="service-item" onclick="rippleClick(this); location.href='lost-found.html'">
                <div class="service-icon">🔍</div>
                <div class="service-name">失物招领</div>
            </div>
            <div class="service-item" onclick="rippleClick(this)">
                <div class="service-icon">📰</div>
                <div class="service-name">校园资讯</div>
            </div>
        </div>

        <div class="campus-info">
            <h3>🎓 云南大学 <span class="live-badge"><span class="live-dot"></span>LIVE</span></h3>
            <p>云南大学始建于1922年，是国家"双一流"建设高校。校园位于昆明市呈贡区大学城，占地面积2600余亩，风景秀丽，环境宜人。欢迎来到云大，开启你的大学之旅！</p>
        </div>

        <div class="section-title">🔥 热门功能</div>
        <div class="quick-access">
            <div class="quick-card" onclick="rippleClick(this); location.href='schedule.html'">
                <div class="icon">📅</div>
                <div class="title">今日课表</div>
                <div class="desc">查看今日课程安排</div>
            </div>
            <div class="quick-card" onclick="rippleClick(this); location.href='canteen.html'">
                <div class="icon">🍜</div>
                <div class="title">知味堂推荐</div>
                <div class="desc">今晚吃什么？</div>
            </div>
            <div class="quick-card large" onclick="rippleClick(this); location.href='campus-map.html'">
                <div class="icon">🗺️</div>
                <div class="title">图书馆自习室余位</div>
                <div class="desc">实时查看图书馆、各教学楼自习室空余座位</div>
            </div>
        </div>

        <div class="section-title">📱 校园动态</div>
        <div class="post-card">
            <div class="post-header">
                <div class="post-avatar">📢</div>
                <div class="post-user">
                    <div class="post-username">云大学生处</div>
                    <div class="post-location">云南大学 · 呈贡校区</div>
                </div>
                <div class="post-more">•••</div>
            </div>
            <div class="post-image">📢</div>
            <div class="post-actions">
                <div class="action-left">
                    <span class="action-icon like" onclick="toggleLike(this)">❤️</span>
                    <span class="action-icon" onclick="rippleClick(this)">💬</span>
                    <span class="action-icon" onclick="rippleClick(this)">✈️</span>
                </div>
                <div class="action-right">
                    <span class="action-icon" onclick="rippleClick(this)">🔖</span>
                </div>
            </div>
            <div class="post-likes">2,468 赞</div>
            <div class="post-caption"><strong>云大学生处</strong> 关于2026年春季学期选课的通知：请各位同学于6月1日至6月15日完成下学期课程预选，届时请关注教务系统通知。</div>
            <div class="post-time">2 小时前</div>
        </div>

        <div class="post-card" style="animation-delay: 0.1s;">
            <div class="post-header">
                <div class="post-avatar">🍜</div>
                <div class="post-user">
                    <div class="post-username">云大后勤</div>
                    <div class="post-location">云南大学 · 食堂</div>
                </div>
                <div class="post-more">•••</div>
            </div>
            <div class="post-image">🍜</div>
            <div class="post-actions">
                <div class="action-left">
                    <span class="action-icon like" onclick="toggleLike(this)">❤️</span>
                    <span class="action-icon" onclick="rippleClick(this)">💬</span>
                    <span class="action-icon" onclick="rippleClick(this)">✈️</span>
                </div>
                <div class="action-right">
                    <span class="action-icon" onclick="rippleClick(this)">🔖</span>
                </div>
            </div>
            <div class="post-likes">1,892 赞</div>
            <div class="post-caption"><strong>云大后勤</strong> 🌸 春季新品上线！楠苑二楼「云南特色米线」窗口今日起供应小锅米线、过桥米线等多种口味，欢迎品尝！</div>
            <div class="post-time">5 小时前</div>
        </div>

        <div class="post-card" style="animation-delay: 0.2s;">
            <div class="post-header">
                <div class="post-avatar">🏃</div>
                <div class="post-user">
                    <div class="post-username">云大体院</div>
                    <div class="post-location">云南大学 · 体育馆</div>
                </div>
                <div class="post-more">•••</div>
            </div>
            <div class="post-image">🏃</div>
            <div class="post-actions">
                <div class="action-left">
                    <span class="action-icon like" onclick="toggleLike(this)">❤️</span>
                    <span class="action-icon" onclick="rippleClick(this)">💬</span>
                    <span class="action-icon" onclick="rippleClick(this)">✈️</span>
                </div>
                <div class="action-right">
                    <span class="action-icon" onclick="rippleClick(this)">🔖</span>
                </div>
            </div>
            <div class="post-likes">3,156 赞</div>
            <div class="post-caption"><strong>云大体院</strong> 🏆 春季运动会报名开始啦！4月15日至20日在体育馆举办，欢迎各学院同学踊跃报名参赛！</div>
            <div class="post-time">12 小时前</div>
        </div>
    </div>

    <nav class="bottom-nav">
        <div class="nav-item active" onclick="location.href='index.html'">🏠</div>
        <div class="nav-item" onclick="location.href='schedule.html'">📅</div>
        <div class="nav-item" onclick="location.href='canteen.html'">🍜</div>
        <div class="nav-item" onclick="location.href='campus-map.html'">🗺️</div>
        <div class="nav-item" onclick="location.href='lost-found.html'">🔍</div>
    </nav>

    <script>
        function createParticles() {
            const container = document.getElementById('particles');
            for (let i = 0; i < 20; i++) {
                const particle = document.createElement('div');
                particle.className = 'particle';
                particle.style.left = Math.random() * 100 + '%';
                particle.style.top = Math.random() * 100 + '%';
                particle.style.animationDelay = Math.random() * 6 + 's';
                particle.style.animationDuration = (4 + Math.random() * 4) + 's';
                particle.style.width = (2 + Math.random() * 4) + 'px';
                particle.style.height = particle.style.width;
                container.appendChild(particle);
            }
        }

        function toggleLike(element) {
            element.classList.toggle('liked');
        }

        function rippleClick(element) {
            const ripple = document.createElement('span');
            ripple.className = 'ripple-effect';
            element.appendChild(ripple);
            setTimeout(() => ripple.remove(), 600);
        }

        function updateScrollIndicator() {
            const scrollTop = window.scrollY;
            const docHeight = document.documentElement.scrollHeight - window.innerHeight;
            const scrollPercent = scrollTop / docHeight;
            document.getElementById('scrollIndicator').style.transform = `scaleX(${scrollPercent})`;
        }

        createParticles();
        window.addEventListener('scroll', updateScrollIndicator);
        updateScrollIndicator();

        const cursor = document.createElement('div');
        cursor.className = 'cursor';
        document.body.appendChild(cursor);

        document.addEventListener('mousemove', (e) => {
            cursor.style.left = e.clientX - 10 + 'px';
            cursor.style.top = e.clientY - 10 + 'px';
        });

        document.querySelectorAll('button, a, [onclick], .quick-card, .nav-item, .story-circle').forEach(el => {
            el.addEventListener('mouseenter', () => cursor.classList.add('cursor-hover'));
            el.addEventListener('mouseleave', () => cursor.classList.remove('cursor-hover'));
        });
    </script>
</body>
</html>
