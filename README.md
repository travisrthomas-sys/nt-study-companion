# nt-study-companion
Old Testament Study Companion
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Encountering the New Testament – Full NT Module Companion</title>
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <style>
        * { margin:0; padding:0; box-sizing:border-box; }
        body {
            font-family: "Segoe UI", Tahoma, Geneva, Verdana, sans-serif;
            line-height:1.6;
            color:#333;
            background:linear-gradient(135deg,#f5f7fa 0%,#c3cfe2 100%);
        }
        header {
            background:linear-gradient(135deg,#1e3a5f 0%,#2d5a8c 100%);
            color:#fff;
            padding:15px 20px;
            border-bottom:4px solid #d4af37;
            box-shadow:0 4px 6px rgba(0,0,0,0.1);
            display:flex;
            justify-content:space-between;
            align-items:flex-start;
            gap:20px;
            flex-wrap:wrap;
        }
        .header-left {
            max-width:700px;
        }
        h1 {
            font-size:2em;
            margin-bottom:5px;
            text-shadow:2px 2px 4px rgba(0,0,0,0.3);
        }
        .subtitle {
            font-size:0.95em;
            opacity:0.95;
            font-style:italic;
        }
        .logo-strip {
            display:flex;
            gap:20px;
            margin-top:10px;
            flex-wrap:wrap;
            font-size:0.75em;
            opacity:0.9;
        }
        .logo-strip div strong {
            display:block;
            font-size:0.8em;
        }
        .header-right {
            font-size:0.8em;
            text-align:right;
            max-width:280px;
        }
        .header-right p {
            margin-bottom:4px;
        }
        .header-right .pill {
            display:inline-block;
            margin-top:6px;
            padding:4px 8px;
            border-radius:999px;
            font-size:0.7em;
            background:#fff;
            color:#1e3a5f;
        }
        .date-banner {
            background:#d4af37;
            color:#1e3a5f;
            padding:10px;
            text-align:center;
            font-weight:bold;
            font-size:1.1em;
            margin:15px 0;
            border-radius:6px;
        }
        .layout {
            display:flex;
            min-height:calc(100vh - 120px);
        }
        .sidebar {
            width:260px;
            background:#34495e;
            color:#ecf0f1;
            border-right:3px solid #1e3a5f;
            display:flex;
            flex-direction:column;
            position:sticky;
            top:0;
            max-height:100vh;
            overflow-y:auto;
        }
        .sidebar h2 {
            font-size:1em;
            padding:12px 15px;
            border-bottom:1px solid rgba(255,255,255,0.1);
        }
        .toc-section {
            padding:8px 10px;
            border-bottom:1px solid rgba(255,255,255,0.05);
        }
        .toc-section-title {
            font-size:0.85em;
            font-weight:600;
            color:#ecf0f1;
            margin-bottom:5px;
        }
        .toc-link {
            display:block;
            padding:6px 10px;
            font-size:0.8em;
            color:#ecf0f1;
            text-decoration:none;
            border-radius:4px;
            margin-bottom:3px;
            transition:all 0.2s ease;
        }
        .toc-link:hover {
            background:#2c3e50;
        }
        .toc-link.active {
            background:#d4af37;
            color:#1e3a5f;
        }
        .toc-link span.date {
            float:right;
            opacity:0.8;
        }
        .main {
            flex:1;
            padding:20px;
            overflow-y:auto;
        }
        .tab-bar {
            display:flex;
            flex-wrap:wrap;
            gap:5px;
            margin-bottom:10px;
        }
        .tab-button {
            padding:6px 10px;
            border:none;
            border-radius:4px 4px 0 0;
            background:#bdc3c7;
            color:#2c3e50;
            cursor:pointer;
            font-size:0.8em;
        }
        .tab-button.active {
            background:#ffffff;
            border-bottom:2px solid #ffffff;
            font-weight:600;
        }
        .tab-container {
            border-radius:0 6px 6px 6px;
            background:#ffffff;
            box-shadow:0 2px 6px rgba(0,0,0,0.15);
            padding:20px;
        }
        h2 {
            color:#1e3a5f;
            border-bottom:3px solid #d4af37;
            padding-bottom:8px;
            margin-bottom:15px;
            font-size:1.6em;
        }
        h3 {
            color:#2d5a8c;
            margin-top:20px;
            margin-bottom:10px;
            font-size:1.2em;
        }
        h4 {
            color:#34495e;
            margin-top:12px;
            margin-bottom:6px;
            font-size:1em;
        }
        p { margin-bottom:8px; }
        ul, ol { margin:8px 0 8px 20px; }
        li { margin-bottom:4px; }
        .blue-section {
            background:#e3f2fd;
            border-left:4px solid #2196F3;
            padding:10px 12px;
            margin:10px 0;
            border-radius:4px;
        }
        .green-section {
            background:#e8f5e9;
            border-left:4px solid #4CAF50;
            padding:10px 12px;
            margin:10px 0;
            border-radius:4px;
        }
        .red-section {
            background:#ffebee;
            border-left:4px solid #E74C3C;
            padding:10px 12px;
            margin:10px 0;
            border-radius:4px;
        }
        .answer-box {
            background:#f8f9fa;
            border-left:4px solid #d4af37;
            padding:10px 12px;
            margin:10px 0;
            border-radius:4px;
        }
        .question {
            color:#1e3a5f;
            font-weight:600;
            font-style:italic;
            margin-bottom:6px;
        }
        .worksheet-table {
            width:100%;
            border-collapse:collapse;
            margin:10px 0;
            font-size:0.9em;
        }
        .worksheet-table th,
        .worksheet-table td {
            border:1px solid #ddd;
            padding:8px;
            vertical-align:top;
        }
        .worksheet-table th {
            background:#1e3a5f;
            color:#fff;
            width:28%;
        }
        .worksheet-table textarea {
            width:100%;
            min-height:50px;
            border:1px solid #ccc;
            border-radius:3px;
            padding:5px;
            font-family:inherit;
            font-size:0.9em;
            resize:vertical;
            background:#fcfcfc;
        }
        .comparison-table {
            width:100%;
            border-collapse:collapse;
            margin:10px 0;
            font-size:0.85em;
        }
        .comparison-table th,
        .comparison-table td {
            border:1px solid #ddd;
            padding:8px;
            vertical-align:top;
        }
        .comparison-table th {
            background:#1e3a5f;
            color:#fff;
        }
        .highlight {
            background:#fff9c4;
            padding:2px 4px;
            border-radius:3px;
        }
        footer {
            background:#1e3a5f;
            color:#fff;
            text-align:center;
            padding:15px 10px;
            border-top:4px solid #d4af37;
            font-size:0.8em;
            font-style:italic;
            margin-top:20px;
        }
        .footer-quote {
            margin-bottom:6px;
            color:#d4af37;
            font-weight:600;
        }
        @media (max-width:900px) {
            .layout { flex-direction:column; }
            .sidebar {
                width:100%;
                max-height:none;
                position:relative;
            }
        }
    </style>
</head>
<body>
<header>
    <div class="header-left">
        <h1>Encountering the New Testament</h1>
        <p class="subtitle">Full NT Module Study Companion • Aligned with Elwell & Yarbrough</p>
        <div class="logo-strip">
            <div>
                <strong>Kings Academy</strong>
                Ministry Apprenticeship
            </div>
            <div>
                <strong>Kingswood University</strong>
                Saint John, NB
            </div>
            <div>
                <strong>Course Text</strong>
                Encountering the New Testament (3rd ed.)
            </div>
        </div>
    </div>
    <div class="header-right">
        <p><strong>Learner Profile:</strong> Type 6 • Neurodivergent (ADHD/PTSD-aware)</p>
        <p><strong>Method:</strong> Hendricks (Observation–Interpretation–Application)</p>
        <p><strong>OT Lens:</strong> William Dyrness – Themes in OT Theology</p>
        <span class="pill">NT Module Companion • Continuous & Editable</span>
    </div>
</header>

<div class="date-banner">
    Today is January 04, 2026 — Course begins in 3 days! Prepare Week 1: Gospels
</div>

<div class="layout">
    <aside class="sidebar">
        <h2>Navigation</h2>
        <div class="toc-section">
            <div class="toc-section-title">Foundations</div>
            <a href="#" class="toc-link" data-tab="intro">Welcome & How to Use</a>
            <a href="#" class="toc-link" data-tab="syllabus">Official Syllabus</a>
            <a href="#" class="toc-link" data-tab="schedule">Weekly Schedule</a>
            <a href="#" class="toc-link" data-tab="dyrness">Dyrness OT Themes</a>
        </div>
        <div class="toc-section">
            <div class="toc-section-title">Week 1 – Gospels <span class="date">Jan 7</span></div>
            <a href="#" class="toc-link" data-tab="wk1-overview">Week 1 Overview</a>
            <a href="#" class="toc-link" data-tab="wk1-matthew">Matthew Worksheet</a>
            <a href="#" class="toc-link" data-tab="wk1-mark">Mark Worksheet</a>
            <a href="#" class="toc-link" data-tab="wk1-luke">Luke Worksheet</a>
            <a href="#" class="toc-link" data-tab="wk1-john">John Worksheet</a>
            <a href="#" class="toc-link" data-tab="wk1-assignment">Assignment 4 Builder</a>
        </div>
        <!-- Add other weeks as in your original code -->
    </aside>

    <main class="main">
        <div class="tab-bar" id="tabBar"></div>
        <div class="tab-container" id="tabContainer"></div>
    </main>
</div>

<footer>
    <div class="footer-quote">"All Scripture is God-breathed and is useful for teaching, rebuking, correcting and training in righteousness." – 2 Timothy 3:16</div>
    <p>Encountering the New Testament – NT Module Companion • Based on Elwell & Yarbrough (3rd ed.)</p>
    <p>Study with purpose • Encounter Jesus • Live in hope</p>
</footer>

<script>
    const tabContainer = document.getElementById('tabContainer');
    const tabBar = document.getElementById('tabBar');
    const tocLinks = document.querySelectorAll('.toc-link');
    const openTabs = {};

    const tabContentMap = {
        "intro": `<!-- Your full intro content from the code you provided -->`,
        "syllabus": `
            <h2>Official Course Syllabus – Know the Bible: New Testament</h2>
            <p><strong>Instructor:</strong> Rev. Jason Parker (ThB, MDiv, MAPT)</p>
            <div class="blue-section">
                <p><strong>Description:</strong> An overview of the 27 books of the protestant New Testament</p>
                <p><strong>Course Objectives:</strong></p>
                <ol>
                    <li>Understand the layout of each New Testament book and recognize their major thematic and theological categories.</li>
                    <li>Have a deeper, spiritual understanding of Jesus and an increased affection towards God's Word and His Church.</li>
                    <li>Develop greater critical reflection on leadership and lifestyle in keeping with God's Word.</li>
                </ol>
            </div>
            <h3>Course Texts and Resources</h3>
            <ul>
                <li>The Holy Bible (New Living Translation recommended) — <a href="https://www.biblegateway.com" target="_blank">BibleGateway</a></li>
                <li>Walter A. Elwell & Robert W. Yarbrough, <em>Encountering the New Testament</em>, Baker Academic, 2015.</li>
                <li>The Bible Project — <a href="https://bibleproject.com/explore/book-overviews/?type=new" target="_blank">NT Book Overviews</a></li>
            </ul>
            <h3>Course Schedule</h3>
            <table class="comparison-table">
                <tr><th>Weeks</th><th>Subject</th></tr>
                <tr><td>Week 1 (Jan 7)</td><td>Gospels</td></tr>
                <tr><td>Week 2 (Jan 14)</td><td>Acts/Romans</td></tr>
                <tr><td>Week 3 (Jan 21)</td><td>Letters to Troubled Churches</td></tr>
                <tr><td>Week 4 (Jan 28)</td><td>Paul's Epistle</td></tr>
                <tr><td>Week 5 (Feb 4)</td><td>Pastoral & General Letters</td></tr>
                <tr><td>Week 6 (Feb 11)</td><td>General Letters & Revelation</td></tr>
            </table>
            <h3>Assignments & Grading</h3>
            <!-- Full assignment and grading details from syllabus -->
        `,
        // Include all other tabContentMap entries from your provided code
    };

    function openTab(tabId, title) {
        if (openTabs[tabId]) {
            setActiveTab(tabId);
            return;
        }
        const btn = document.createElement('button');
        btn.className = 'tab-button';
        btn.textContent = title;
        btn.dataset.tabId = tabId;
        btn.addEventListener('click', () => setActiveTab(tabId));
        tabBar.appendChild(btn);
        openTabs[tabId] = { title, button: btn };
        setActiveTab(tabId);
    }

    function setActiveTab(tabId) {
        const html = tabContentMap[tabId] || `<h2>Coming soon</h2>`;
        tabContainer.innerHTML = html;
        document.querySelectorAll('.tab-button').forEach(b => {
            b.classList.toggle('active', b.dataset.tabId === tabId);
        });
        tocLinks.forEach(link => {
            link.classList.toggle('active', link.dataset.tab === tabId);
        });
    }

    tocLinks.forEach(link => {
        link.addEventListener('click', (e) => {
            e.preventDefault();
            const tabId = link.dataset.tab;
            const title = link.textContent.trim();
            openTab(tabId, title);
        });
    });

    openTab('intro', 'Welcome & How to Use');
</script>
</body>
</html>
