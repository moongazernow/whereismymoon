<!DOCTYPE html>
<html lang="he" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>הירח בשמי ישראל | מידע אסטרונומי בזמן אמת</title>
    <!-- טעינת Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- פונטים נקיים בעברית -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Heebo:wght@300;400;500;600;700;800&family=Inter:wght@400;600;700&display=swap" rel="stylesheet">
    <style id="main-custom-styles">
        body {
            font-family: 'Heebo', 'Inter', sans-serif;
            background: radial-gradient(ellipse at top, #0f1b38 0%, #070d1f 55%, #030712 100%);
            color: #f8fafc;
            min-height: 100vh;
            overflow-x: hidden;
        }

        .glass-card {
            background: rgba(15, 23, 42, 0.62);
            backdrop-filter: blur(16px);
            -webkit-backdrop-filter: blur(16px);
            border: 1px solid rgba(148, 163, 184, 0.16);
            box-shadow: 0 20px 40px -20px rgba(2, 6, 23, 0.85);
        }

        .glass-card-hover {
            transition: border-color 0.25s ease, transform 0.25s ease;
        }

        .glass-card-hover:hover {
            border-color: rgba(125, 211, 252, 0.32);
        }

        .sim-tintable {
            transition: background 0.35s ease, border-color 0.35s ease, box-shadow 0.35s ease;
        }

        body.sim-mode-active .sim-tintable {
            background: rgba(54, 24, 92, 0.62);
            border-color: rgba(192, 132, 252, 0.42);
            box-shadow: 0 20px 42px -18px rgba(88, 28, 135, 0.65), inset 0 0 24px rgba(168, 85, 247, 0.12);
        }

        body.sim-mode-active .sim-tintable:hover {
            border-color: rgba(216, 180, 254, 0.58);
        }

        .sim-active-pill {
            display: none;
        }

        body.sim-mode-active .sim-active-pill {
            display: inline-flex;
        }

        /* מלבן שליטה מרחף במצב סימולציה בלבד */
        body.sim-mode-active main {
            padding-bottom: 19rem;
        }

        body.sim-mode-active #sim-section {
            position: fixed;
            bottom: 0.75rem;
            left: 50%;
            transform: translateX(-50%);
            width: calc(100% - 1.25rem);
            max-width: 60rem;
            z-index: 45;
            background: rgba(42, 18, 76, 0.94);
            border-color: rgba(216, 180, 254, 0.55);
            box-shadow: 0 -10px 40px rgba(2, 6, 23, 0.75), 0 18px 45px rgba(88, 28, 135, 0.65);
            max-height: 82vh;
            overflow-y: auto;
        }

        body.sim-mode-active #sim-section.sim-minimized #sim-panel {
            display: none;
        }

        body.sim-mode-active #sim-minimize-btn {
            display: inline-flex;
        }

        body.sim-mode-active #open-mobile-preview-btn {
            bottom: auto;
            top: 1rem;
        }

        .moon-aura {
            filter: drop-shadow(0 0 28px rgba(245, 215, 142, 0.28));
        }

        @keyframes pulseLive {
            0%, 100% { opacity: 1; transform: scale(1); }
            50% { opacity: 0.45; transform: scale(0.85); }
        }

        .live-dot {
            animation: pulseLive 2s infinite ease-in-out;
        }

        @keyframes twinkle {
            0%, 100% { opacity: 0.25; }
            50% { opacity: 0.9; }
        }

        .star {
            position: fixed;
            border-radius: 9999px;
            background: #e2e8f0;
            pointer-events: none;
            z-index: 0;
            animation: twinkle var(--dur, 4s) infinite ease-in-out;
            animation-delay: var(--delay, 0s);
        }

        /* עיצוב סמני סימולציה */
        .sim-slider {
            -webkit-appearance: none;
            appearance: none;
            height: 6px;
            border-radius: 9999px;
            background: rgba(51, 65, 85, 0.85);
            outline: none;
        }

        .sim-slider::-webkit-slider-thumb {
            -webkit-appearance: none;
            appearance: none;
            width: 18px;
            height: 18px;
            border-radius: 50%;
            background: #38bdf8;
            border: 2px solid #e0f2fe;
            cursor: pointer;
            box-shadow: 0 0 10px rgba(56, 189, 248, 0.55);
        }

        .sim-slider::-moz-range-thumb {
            width: 18px;
            height: 18px;
            border-radius: 50%;
            background: #38bdf8;
            border: 2px solid #e0f2fe;
            cursor: pointer;
            box-shadow: 0 0 10px rgba(56, 189, 248, 0.55);
        }

        /* הסתרת טקסט זריחה/שיא/שקיעה מתוך איור הקשת בנייד (מוצג בכרטיסיות מתחת) */
        @media (max-width: 639px) {
            .arc-desktop-label {
                display: none;
            }
        }

        /* טקסט כיוונים בולט בשושנת הרוחות הקלאסית */
        .compass-cardinal-text {
            paint-order: stroke;
            stroke: #070d1f;
            stroke-width: 4.5px;
            stroke-linejoin: round;
            user-select: none;
        }
    </style>
</head>
<body class="antialiased selection:bg-sky-500/30 selection:text-sky-100">
    <!-- שכבת כוכבים עדינה ברקע -->
    <div id="stars-container" aria-hidden="true"></div>

    <!-- מעטפת ראשית -->
    <main class="relative z-10 max-w-5xl mx-auto px-4 sm:px-6 py-6 sm:py-8 space-y-6">

        <!-- כותרת עליונה: מיקום + תאריך לועזי ועברי + שעון ישראל חי (תמיד בזמן אמת) -->
        <header class="glass-card rounded-3xl p-5 sm:p-6">
            <div class="flex flex-col lg:flex-row lg:items-center justify-between gap-4">
                <!-- כותרת ובחירת מיקום בישראל -->
                <div class="flex flex-col sm:flex-row sm:items-center gap-3 sm:gap-4">
                    <div class="flex items-center gap-3">
                        <div class="w-11 h-11 rounded-2xl bg-amber-400/15 border border-amber-300/30 flex items-center justify-center shrink-0">
                            <svg class="w-6 h-6 text-amber-200" viewBox="0 0 24 24" fill="currentColor">
                                <path d="M21 12.79A9 9 0 1 1 11.21 3a7 7 0 0 0 9.79 9.79z"/>
                            </svg>
                        </div>
                        <div>
                            <h1 class="text-xl sm:text-2xl font-extrabold tracking-tight text-white">הירח בשמי ישראל</h1>
                            <p class="text-xs sm:text-sm text-slate-400">מבט אסטרונומי מדויק • שעון ישראל (IST/IDT)</p>
                        </div>
                    </div>

                    <!-- בורר עיר בישראל -->
                    <div class="sm:mr-2">
                        <label for="city-select" class="sr-only">בחר מיקום בישראל</label>
                        <select id="city-select" class="w-full sm:w-auto bg-slate-900/85 hover:bg-slate-800/90 border border-slate-700/70 text-slate-100 text-xs sm:text-sm rounded-xl px-3.5 py-2 focus:outline-none focus:ring-2 focus:ring-sky-400/50 transition cursor-pointer">
                            <option value="tel_aviv" selected>תל אביב - יפו</option>
                            <option value="jerusalem">ירושלים</option>
                            <option value="haifa">חיפה</option>
                            <option value="rehovot">רחובות</option>
                            <option value="beer_sheva">באר שבע</option>
                            <option value="eilat">אילת</option>
                        </select>
                    </div>
                </div>

                <!-- תאריך לועזי, תאריך עברי ושעון ישראל בזמן אמת -->
                <div class="flex flex-wrap items-center justify-between lg:justify-end gap-3 pt-3 lg:pt-0 border-t lg:border-t-0 border-slate-700/50">
                    <div class="text-right">
                        <div id="gregorian-date" class="text-sm sm:text-base font-semibold text-slate-100">--</div>
                        <div id="hebrew-date" class="text-xs sm:text-sm text-amber-200/90 font-medium">--</div>
                    </div>

                    <div class="flex items-center gap-3 bg-slate-950/60 border border-slate-700/50 rounded-xl px-3.5 py-2">
                        <div class="flex items-center gap-1.5">
                            <span id="live-indicator-dot" class="w-2 h-2 rounded-full bg-emerald-400 live-dot"></span>
                            <span id="live-indicator-text" class="text-[11px] font-medium text-emerald-300">זמן אמת</span>
                        </div>
                        <div id="israel-clock" class="text-lg sm:text-xl font-bold tabular-nums tracking-wider text-sky-100" dir="ltr">--:--:--</div>
                    </div>
                </div>
            </div>
        </header>

        <!-- כרטיס מופע הירח כעת -->
        <section class="glass-card glass-card-hover sim-tintable rounded-3xl p-6 relative overflow-hidden">
            <div class="w-full flex items-start justify-between gap-2 mb-4">
                <h2 id="phase-section-title" class="text-lg sm:text-xl font-bold text-slate-100">מופע הירח כעת</h2>
                <span class="sim-active-pill px-2.5 py-1 rounded-full text-xs font-semibold border bg-purple-500/25 border-purple-300/50 text-purple-100 shrink-0">מצב סימולציה פעיל</span>
            </div>

            <div class="grid grid-cols-1 md:grid-cols-12 gap-6 items-center">
                <!-- איור SVG מדויק של מופע הירח (חצי הכדור הצפוני - ישראל) -->
                <div class="md:col-span-5 flex items-center justify-center">
                    <div class="w-48 h-48 sm:w-56 sm:h-56 moon-aura">
                        <svg id="moon-phase-svg" viewBox="0 0 200 200" class="w-full h-full">
                            <defs>
                                <!-- צד מואר מציאותי -->
                                <radialGradient id="moonLightGrad" cx="38%" cy="35%" r="68%">
                                    <stop offset="0%" stop-color="#fffef7"/>
                                    <stop offset="50%" stop-color="#f4e6c6"/>
                                    <stop offset="85%" stop-color="#d8c59e"/>
                                    <stop offset="100%" stop-color="#bcae8e"/>
                                </radialGradient>
                                <!-- צד מוצל עם Earthshine עדין -->
                                <radialGradient id="moonDarkGrad" cx="50%" cy="50%" r="55%">
                                    <stop offset="0%" stop-color="#1c2744"/>
                                    <stop offset="75%" stop-color="#11192f"/>
                                    <stop offset="100%" stop-color="#090e1c"/>
                                </radialGradient>
                                <!-- קליפ עיגול הירח R=90 סביב (100,100) -->
                                <clipPath id="moonCircleClip">
                                    <circle cx="100" cy="100" r="90"/>
                                </clipPath>
                            </defs>

                            <!-- דיסקת הירח המוצלת (Earthshine) -->
                            <circle cx="100" cy="100" r="90" fill="url(#moonDarkGrad)" stroke="rgba(148, 163, 184, 0.22)" stroke-width="1"/>

                            <!-- שכבת ימים ירחיים עדינה בצד המוצל -->
                            <g clip-path="url(#moonCircleClip)" opacity="0.14" fill="#040712">
                                <ellipse cx="75" cy="70" rx="22" ry="18" transform="rotate(-18 75 70)"/>
                                <ellipse cx="128" cy="78" rx="20" ry="24" transform="rotate(12 128 78)"/>
                                <ellipse cx="104" cy="118" rx="24" ry="16" transform="rotate(-8 104 118)"/>
                            </g>

                            <!-- הצד המואר הדינמי (מחושב במדויק לכל 4 הרבעים) -->
                            <g clip-path="url(#moonCircleClip)">
                                <path id="moon-lit-path" d="" fill="url(#moonLightGrad)"/>

                                <!-- טקסטורת ימים ירחיים (Maria) ומכתשים עדינים -->
                                <g opacity="0.15" fill="#64748b" style="mix-blend-mode: multiply;">
                                    <ellipse cx="72" cy="68" rx="22" ry="17" transform="rotate(-15 72 68)"/>
                                    <ellipse cx="126" cy="76" rx="19" ry="22" transform="rotate(14 126 76)"/>
                                    <ellipse cx="102" cy="116" rx="21" ry="14" transform="rotate(-10 102 116)"/>
                                    <circle cx="136" cy="130" r="13"/>
                                    <circle cx="62" cy="118" r="11"/>
                                    <circle cx="108" cy="52" r="9"/>
                                    <circle cx="80" cy="96" r="7"/>
                                    <circle cx="118" cy="108" r="6"/>
                                    <circle cx="92" cy="148" r="8"/>
                                </g>
                            </g>

                            <!-- מסגרת היקפית עדינה -->
                            <circle cx="100" cy="100" r="90" fill="none" stroke="rgba(245, 215, 142, 0.24)" stroke-width="1.2"/>
                        </svg>
                    </div>
                </div>

                <!-- פרטי המופע ומגמה -->
                <div class="md:col-span-7 text-center md:text-right space-y-4">
                    <div>
                        <h3 id="phase-name" class="text-2xl sm:text-3xl font-bold text-amber-100 hidden"></h3>
                        <div class="mt-2 flex items-center justify-center md:justify-start gap-2">
                            <span id="phase-trend-badge" class="inline-flex items-center gap-1.5 px-3 py-1 rounded-full text-xs font-semibold border bg-slate-800/80 border-slate-600/50 text-slate-200">
                                --
                            </span>
                        </div>
                    </div>

                    <div class="grid grid-cols-2 gap-3 pt-1">
                        <div class="bg-slate-950/50 border border-slate-700/40 rounded-2xl p-3.5 text-center">
                            <div class="text-xs text-slate-400">אחוז השטח המואר</div>
                            <div id="illumination-pct" class="text-xl sm:text-2xl font-bold text-sky-200 mt-0.5 tabular-nums">--%</div>
                        </div>
                        <div class="bg-slate-950/50 border border-slate-700/40 rounded-2xl p-3.5 text-center">
                            <div class="text-xs text-slate-400">מספר הימים מאז מולד הירח</div>
                            <div id="moon-age" class="text-xl sm:text-2xl font-bold text-amber-200 mt-0.5 tabular-nums">-- ימים</div>
                        </div>
                    </div>
                </div>
            </div>
        </section>

        <!-- איור מבט על: מסלול הירח סביב כדור הארץ וכיוון אור השמש -->
        <section class="glass-card glass-card-hover sim-tintable rounded-3xl p-6">
            <div class="flex items-start justify-between gap-2 mb-4">
                <div>
                    <h2 id="orbit-section-title" class="text-lg sm:text-xl font-bold text-slate-100">מדוע זה מופע הירח כעת?</h2>
                    <p class="text-xs text-slate-400">מיקום הירח במסלולו סביב כדור הארץ, מבט מעל הקוטב הצפוני.</p>
                </div>
                <span class="sim-active-pill px-2.5 py-1 rounded-full text-xs font-semibold border bg-purple-500/25 border-purple-300/50 text-purple-100 shrink-0">מצב סימולציה פעיל</span>
            </div>

            <div class="w-full overflow-hidden">
                <svg id="orbit-diagram-svg" viewBox="105 18 525 264" class="w-full h-auto max-h-[300px]">
                    <defs>
                        <!-- זוהר השמש מימין -->
                        <radialGradient id="sunGlowGrad" cx="50%" cy="50%" r="50%">
                            <stop offset="0%" stop-color="#fef08a" stop-opacity="0.95"/>
                            <stop offset="45%" stop-color="#f59e0b" stop-opacity="0.55"/>
                            <stop offset="100%" stop-color="#f59e0b" stop-opacity="0"/>
                        </radialGradient>
                        <!-- אוקיינוס כדור הארץ -->
                        <radialGradient id="earthOceanGrad" cx="65%" cy="45%" r="65%">
                            <stop offset="0%" stop-color="#38bdf8"/>
                            <stop offset="65%" stop-color="#0284c7"/>
                            <stop offset="100%" stop-color="#0c4a6e"/>
                        </radialGradient>
                        <!-- קליפ עיגול כדור הארץ במרכז (240, 150) -->
                        <clipPath id="earthCircleClip">
                            <circle cx="240" cy="150" r="32"/>
                        </clipPath>
                        <!-- קליפ עיגול הירח באיור מבט העל -->
                        <clipPath id="orbitMoonClip">
                            <circle cx="0" cy="0" r="14"/>
                        </clipPath>
                    </defs>

                    <!-- השמש בצד ימין -->
                    <g transform="translate(565, 150)">
                        <circle cx="0" cy="0" r="56" fill="url(#sunGlowGrad)"/>
                        <circle cx="0" cy="0" r="28" fill="#fde047" stroke="#fef9c3" stroke-width="2"/>
                    </g>

                    <!-- מסלול ההקפה של הירח סביב כדור הארץ -->
                    <circle cx="240" cy="150" r="104" fill="none" stroke="rgba(148, 163, 184, 0.28)" stroke-width="1.8" stroke-dasharray="6 5"/>

                    <!-- קשת התקדמות צהובה נגד כיוון השעון ממולד הירח ועד למיקום הנוכחי -->
                    <path id="orbit-progress-arc" d="" fill="none" stroke="rgba(250, 204, 21, 0.65)" stroke-width="3" stroke-linecap="round"/>

                    <!-- 4 חיצי כיוון ברורים נגד כיוון השעון לאורך המסלול -->
                    <g fill="#cbd5e1" opacity="0.65">
                        <!-- רבע עליון-ימני (45°) -->
                        <polygon points="0,-5 10,0 0,5" transform="translate(313.5, 76.5) rotate(-135)"/>
                        <!-- רבע עליון-שמאלי (135°) -->
                        <polygon points="0,-5 10,0 0,5" transform="translate(166.5, 76.5) rotate(135)"/>
                        <!-- רבע תחתון-שמאלי (225°) -->
                        <polygon points="0,-5 10,0 0,5" transform="translate(166.5, 223.5) rotate(45)"/>
                        <!-- רבע תחתון-ימני (315°) -->
                        <polygon points="0,-5 10,0 0,5" transform="translate(313.5, 223.5) rotate(-45)"/>
                    </g>

                    <!-- קו ראייה מכדור הארץ אל הירח -->
                    <line id="orbit-sight-line" x1="240" y1="150" x2="344" y2="150" stroke="rgba(125, 211, 252, 0.4)" stroke-width="1.4" stroke-dasharray="4 4"/>

                    <!-- כדור הארץ במרכז (240, 150) בצבעי כחול וירוק כלליים -->
                    <g>
                        <circle cx="240" cy="150" r="32" fill="url(#earthOceanGrad)"/>
                        <!-- צורות יבשות כלליות בירוק -->
                        <g clip-path="url(#earthCircleClip)" fill="#22c55e" opacity="0.88">
                            <ellipse cx="228" cy="138" rx="12" ry="8" transform="rotate(-20 228 138)"/>
                            <ellipse cx="255" cy="142" rx="11" ry="13" transform="rotate(15 255 142)"/>
                            <ellipse cx="236" cy="166" rx="14" ry="8" transform="rotate(10 236 166)"/>
                            <circle cx="256" cy="164" r="6"/>
                        </g>
                        <!-- חצי כדור הארץ המוצל (צד שמאל, רחוק מהשמש) -->
                        <g clip-path="url(#earthCircleClip)">
                            <rect x="208" y="118" width="32" height="64" fill="#020617" opacity="0.62"/>
                        </g>
                        <circle cx="240" cy="150" r="32" fill="none" stroke="rgba(125, 211, 252, 0.55)" stroke-width="1.5"/>
                    </g>

                    <!-- הירח הנע על המסלול (צידו הימני תמיד מואר לכיוון השמש) -->
                    <g id="orbit-moon-group" transform="translate(344, 150)">
                        <circle cx="0" cy="0" r="19" fill="rgba(254, 240, 138, 0.16)"/>
                        <circle cx="0" cy="0" r="14" fill="#1e293b"/>
                        <g clip-path="url(#orbitMoonClip)">
                            <rect x="0" y="-14" width="14" height="28" fill="#fef08a"/>
                        </g>
                        <circle cx="0" cy="0" r="14" fill="none" stroke="#f8fafc" stroke-width="1.4"/>
                    </g>
                </svg>
            </div>
        </section>

        <!-- כרטיס "היכן אראה את הירח כעת?" (שושנת רוחות ואזימוט) -->
        <section class="glass-card glass-card-hover sim-tintable rounded-3xl p-6 flex flex-col justify-between">
            <div class="flex items-start justify-between gap-2 mb-5">
                <div>
                    <h2 id="compass-section-title" class="text-lg sm:text-xl font-bold text-slate-100">היכן אראה את הירח כעת?</h2>
                    <p class="text-xs text-slate-400">כיוון לפי שושנת הרוחות ואזימוט</p>
                </div>
                <span class="sim-active-pill px-2.5 py-1 rounded-full text-xs font-semibold border bg-purple-500/25 border-purple-300/50 text-purple-100 shrink-0">מצב סימולציה פעיל</span>
            </div>

            <div class="grid grid-cols-1 md:grid-cols-12 gap-6 items-center">
                <!-- שושנת רוחות קלאסית עם מחוג צפון, מחוג ירח ומצב מצפן חי לטלפון -->
                <div class="md:col-span-5 flex flex-col items-center justify-center gap-3">
                    <div id="compass-visual-wrap" class="w-60 h-60 sm:w-68 sm:h-68 max-w-[272px] max-h-[272px] transition-opacity duration-300">
                        <svg id="compass-svg" viewBox="-26 -26 292 292" class="w-full h-full">
                            <defs>
                                <!-- רקע עגול קלאסי למצפן -->
                                <radialGradient id="compassFaceGrad" cx="50%" cy="45%" r="55%">
                                    <stop offset="0%" stop-color="#15223e"/>
                                    <stop offset="70%" stop-color="#0b1326"/>
                                    <stop offset="100%" stop-color="#060b17"/>
                                </radialGradient>
                                <!-- מסגרת מתכתית עדינה -->
                                <linearGradient id="compassRimGrad" x1="0%" y1="0%" x2="100%" y2="100%">
                                    <stop offset="0%" stop-color="#94a3b8" stop-opacity="0.65"/>
                                    <stop offset="50%" stop-color="#334155" stop-opacity="0.5"/>
                                    <stop offset="100%" stop-color="#cbd5e1" stop-opacity="0.65"/>
                                </linearGradient>
                                <!-- הצללה עדינה למחוגים -->
                                <filter id="needleShadow" x="-30%" y="-30%" width="160%" height="160%">
                                    <feDropShadow dx="0" dy="1.5" stdDeviation="2" flood-color="#020617" flood-opacity="0.75"/>
                                </filter>
                            </defs>

                            <!-- מסגרת חיצונית קבועה -->
                            <circle cx="120" cy="120" r="111" fill="none" stroke="url(#compassRimGrad)" stroke-width="2.5"/>

                            <!-- סמן כיוון ראש הטלפון (מופיע כאשר המצפן החי פעיל) -->
                            <g id="compass-lubber-mark" style="display: none;">
                                <polygon points="120,-12 113,-22 127,-22" fill="#38bdf8"/>
                                <line x1="120" y1="-10" x2="120" y2="9" stroke="#38bdf8" stroke-width="2" stroke-linecap="round"/>
                            </g>

                            <!-- חוגה מסתובבת (מסתובבת לפי חיישני הטלפון במצב מצפן חי) -->
                            <g id="compass-dial" transform="rotate(0 120 120)">
                                <!-- פני המצפן וטבעות קלאסיות -->
                                <circle cx="120" cy="120" r="108" fill="url(#compassFaceGrad)" stroke="rgba(148, 163, 184, 0.32)" stroke-width="1.4"/>
                                <circle cx="120" cy="120" r="97" fill="none" stroke="rgba(148, 163, 184, 0.22)" stroke-width="1"/>
                                <circle cx="120" cy="120" r="68" fill="none" stroke="rgba(148, 163, 184, 0.16)" stroke-width="1" stroke-dasharray="3 3"/>

                                <!-- שנתות וציוני מעלות סביב ההיקף (נוצרים דינמית ב-JS) -->
                                <g id="compass-ticks"></g>

                                <!-- כוכב שושנת הרוחות הקלאסי (8 קצוות דו-גוניים בסגנון מפות ניווט) -->
                                <g id="classic-compass-rose" opacity="0.82">
                                    <!-- 4 רוחות משנה -->
                                    <polygon points="120,120 151,89 128,118" fill="#64748b"/>
                                    <polygon points="120,120 151,89 122,112" fill="#334155"/>
                                    <polygon points="120,120 151,151 122,128" fill="#64748b"/>
                                    <polygon points="120,120 151,151 128,122" fill="#334155"/>
                                    <polygon points="120,120 89,151 112,122" fill="#64748b"/>
                                    <polygon points="120,120 89,151 118,128" fill="#334155"/>
                                    <polygon points="120,120 89,89 118,112" fill="#64748b"/>
                                    <polygon points="120,120 89,89 112,118" fill="#334155"/>

                                    <!-- 4 רוחות ראשיות קלאסיות -->
                                    <polygon points="120,120 120,62 110,110" fill="#cbd5e1"/>
                                    <polygon points="120,120 120,62 130,110" fill="#475569"/>
                                    <polygon points="120,120 178,120 130,110" fill="#cbd5e1"/>
                                    <polygon points="120,120 178,120 130,130" fill="#475569"/>
                                    <polygon points="120,120 120,178 130,130" fill="#cbd5e1"/>
                                    <polygon points="120,120 120,178 110,130" fill="#475569"/>
                                    <polygon points="120,120 62,120 110,130" fill="#cbd5e1"/>
                                    <polygon points="120,120 62,120 110,110" fill="#475569"/>

                                    <!-- טבעת מרכזית מעוטרת -->
                                    <circle cx="120" cy="120" r="14" fill="#0f172a" stroke="#64748b" stroke-width="1.2"/>
                                </g>

                                <!-- אותיות הכיוונים העיקריים (בולטות וחדות, נשארות ישרות גם בזמן סיבוב) -->
                                <g id="cardinal-n" transform="rotate(0 120 35)">
                                    <text x="120" y="35" text-anchor="middle" dominant-baseline="central" fill="#f87171" font-size="20" font-weight="800" class="compass-cardinal-text">צ</text>
                                </g>
                                <g id="cardinal-s" transform="rotate(0 120 205)">
                                    <text x="120" y="205" text-anchor="middle" dominant-baseline="central" fill="#f1f5f9" font-size="18" font-weight="800" class="compass-cardinal-text">ד</text>
                                </g>
                                <g id="cardinal-e" transform="rotate(0 204 120)">
                                    <text x="204" y="120" text-anchor="middle" dominant-baseline="central" fill="#f1f5f9" font-size="17" font-weight="800" class="compass-cardinal-text">מז</text>
                                </g>
                                <g id="cardinal-w" transform="rotate(0 36 120)">
                                    <text x="36" y="120" text-anchor="middle" dominant-baseline="central" fill="#f1f5f9" font-size="17" font-weight="800" class="compass-cardinal-text">מע</text>
                                </g>

                                <!-- מחוג ראשי קלאסי המצביע אל הצפון (אדום לצפון, כסוף לדרום) -->
                                <g id="compass-north-needle" filter="url(#needleShadow)">
                                    <polygon points="120,50 114,120 120,120" fill="#f87171"/>
                                    <polygon points="120,50 126,120 120,120" fill="#dc2626"/>
                                    <polygon points="120,186 114,120 120,120" fill="#e2e8f0"/>
                                    <polygon points="120,186 126,120 120,120" fill="#94a3b8"/>
                                </g>

                                <!-- מחוג כיוון הירח (חץ זהוב נקי ומדויק לפי האזימוט, ללא עיגול צהוב) -->
                                <g id="compass-pointer" transform="rotate(0 120 120)" filter="url(#needleShadow)" style="transition: transform 0.6s ease, opacity 0.4s ease;">
                                    <line x1="120" y1="142" x2="120" y2="33" stroke="#f59e0b" stroke-width="3.2" stroke-linecap="round"/>
                                    <line x1="120" y1="138" x2="120" y2="35" stroke="#fef08a" stroke-width="1.3" stroke-linecap="round"/>
                                    <polygon points="120,17 112,39 120,34 128,39" fill="#fde047" stroke="#b45309" stroke-width="1" stroke-linejoin="round"/>
                                    <polygon points="120,148 116.5,141 120,136 123.5,141" fill="#fbbf24" stroke="#92400e" stroke-width="0.8"/>
                                </g>

                                <!-- ציר מרכזי מתכתי -->
                                <circle cx="120" cy="120" r="6.5" fill="#0f172a" stroke="#cbd5e1" stroke-width="1.8"/>
                                <circle cx="120" cy="120" r="2.6" fill="#f8fafc"/>
                            </g>
                        </svg>
                    </div>

                    <!-- מקרא מחוגים קצר -->
                    <div class="flex flex-wrap items-center justify-center gap-4 text-[11px] sm:text-xs text-slate-300">
                        <span class="inline-flex items-center gap-1.5">
                            <span class="w-2.5 h-2.5 rounded-sm bg-red-500 border border-red-300/70 rotate-45 inline-block"></span>
                            <span>מחוג צפון</span>
                        </span>
                        <span class="inline-flex items-center gap-1.5">
                            <span class="w-0 h-0 border-l-[5px] border-l-transparent border-r-[5px] border-r-transparent border-b-[9px] border-b-amber-300 inline-block"></span>
                            <span>כיוון הירח</span>
                        </span>
                    </div>

                    <!-- הפעלת מצפן חי (מבוסס חיישני טלפון נייד) -->
                    <div class="flex flex-col items-center gap-1.5 w-full">
                        <button id="toggle-live-compass-btn" type="button" class="inline-flex items-center gap-2 px-3.5 py-2 rounded-xl text-xs font-semibold bg-slate-800/90 hover:bg-slate-700/90 border border-sky-400/40 text-sky-100 transition cursor-pointer">
                            <svg class="w-3.5 h-3.5 text-sky-300 shrink-0" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round">
                                <circle cx="12" cy="12" r="10"/>
                                <polygon points="16.24 7.76 14.12 14.12 7.76 16.24 9.88 9.88 16.24 7.76"/>
                            </svg>
                            <span id="live-compass-btn-text">הפעל מצפן חי (טלפון)</span>
                        </button>
                        <p id="live-compass-status" class="text-[11px] text-slate-400 text-center min-h-[16px]"></p>
                    </div>
                </div>

                <!-- פרטי הכיוון והראות -->
                <div class="md:col-span-7 space-y-4">
                    <!-- תצוגה כשהירח מעל האופק -->
                    <div id="visible-info-box" class="space-y-4">
                        <div class="bg-slate-950/50 border border-emerald-500/25 rounded-2xl p-4">
                            <div class="text-xs text-emerald-300 font-medium">כיוון נוכחי בשמיים</div>
                            <div id="compass-direction-text" class="text-2xl sm:text-3xl font-extrabold text-white mt-1">--</div>
                            <p id="compass-instruction" class="text-xs sm:text-sm text-slate-300 mt-1.5 leading-relaxed">--</p>
                        </div>

                        <div class="grid grid-cols-2 gap-3">
                            <div class="bg-slate-950/55 border border-slate-700/40 rounded-2xl p-3.5 text-center">
                                <div class="text-xs text-slate-400">אזימוט (אם יש לך מצפן)</div>
                                <div id="azimuth-value" class="text-xl font-bold text-sky-200 mt-0.5 tabular-nums" dir="ltr">--°</div>
                            </div>
                            <div class="bg-slate-950/55 border border-slate-700/40 rounded-2xl p-3.5 text-center">
                                <div class="text-xs text-slate-400">גובה מעל האופק</div>
                                <div id="altitude-value" class="text-xl font-bold text-amber-200 mt-0.5 tabular-nums" dir="ltr">--°</div>
                            </div>
                        </div>
                    </div>

                    <!-- תצוגה כשהירח מתחת לאופק -->
                    <div id="hidden-info-box" class="hidden space-y-4">
                        <div class="bg-slate-950/50 border border-slate-700/50 rounded-2xl p-4">
                            <p class="text-sm sm:text-base text-slate-200 leading-relaxed">
                                הירח יזרח בשעה
                                <span id="next-rise-inline" class="font-bold text-amber-200">--:--</span>
                                מכיוון
                                <span id="next-rise-dir-inline" class="font-bold text-sky-200">--</span>.
                            </p>
                        </div>

                        <div class="grid grid-cols-2 gap-3">
                            <div class="bg-slate-950/55 border border-slate-700/40 rounded-2xl p-3.5 text-center">
                                <div class="text-xs text-slate-400">אזימוט זריחה (אם יש לך מצפן)</div>
                                <div id="hidden-rise-az" class="text-xl font-bold text-sky-200 mt-0.5 tabular-nums" dir="ltr">--°</div>
                            </div>
                            <div class="bg-slate-950/55 border border-slate-700/40 rounded-2xl p-3.5 text-center">
                                <div class="text-xs text-slate-400">גובה נוכחי (מתחת לאופק)</div>
                                <div id="hidden-alt-value" class="text-xl font-bold text-slate-400 mt-0.5 tabular-nums" dir="ltr">--°</div>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </section>

        <!-- איור קשת מסלול הירח ממזרח למערב -->
        <section class="glass-card glass-card-hover sim-tintable rounded-3xl p-6">
            <div class="flex items-start justify-between gap-2 mb-4">
                <div>
                    <h2 id="arc-section-title" class="text-lg sm:text-xl font-bold text-slate-100">מתי ניתן יהיה לראות את הירח? (לא ניתן לראות אותו כרגע)</h2>
                </div>
                <span class="sim-active-pill px-2.5 py-1 rounded-full text-xs font-semibold border bg-purple-500/25 border-purple-300/50 text-purple-100 shrink-0">מצב סימולציה פעיל</span>
            </div>

            <div class="w-full overflow-hidden">
                <svg id="moon-arc-svg" viewBox="8 8 784 284" class="w-full h-auto max-h-[340px]">
                    <defs>
                        <!-- רקע הדרגתי עדין של שעות אור (תכלת) לעומת שעות חושך לאורך המסלול -->
                        <linearGradient id="arcDayNightGrad" x1="690" y1="0" x2="110" y2="0" gradientUnits="userSpaceOnUse">
                            <stop offset="0%" stop-color="#0f172a" stop-opacity="0.1"/>
                            <stop offset="100%" stop-color="#0f172a" stop-opacity="0.1"/>
                        </linearGradient>
                        <!-- מילוי עדין מתחת לקשת -->
                        <linearGradient id="arcFillGrad" x1="0%" y1="0%" x2="0%" y2="100%">
                            <stop offset="0%" stop-color="#38bdf8" stop-opacity="0.16"/>
                            <stop offset="100%" stop-color="#0f172a" stop-opacity="0.02"/>
                        </linearGradient>
                        <!-- זוהר לירח על הקשת -->
                        <filter id="arcMoonGlow" x="-50%" y="-50%" width="200%" height="200%">
                            <feGaussianBlur stdDeviation="4" result="blur"/>
                            <feComposite in="SourceGraphic" in2="blur" operator="over"/>
                        </filter>
                        <!-- קליפ עיגול הירח על הקשת להצגת המופע האמיתי -->
                        <clipPath id="arcMoonCircleClip">
                            <circle cx="0" cy="0" r="11"/>
                        </clipPath>
                    </defs>

                    <!-- שכבת רקע שמיים עדינה (תכלת בשעות אור, כהה בשעות חושך) -->
                    <rect x="44" y="12" width="712" height="218" rx="18" fill="url(#arcDayNightGrad)"/>

                    <!-- מילוי מתחת לקשת -->
                    <path d="M 110 230 Q 400 -20 690 230 L 690 230 L 110 230 Z" fill="url(#arcFillGrad)"/>

                    <!-- קו האופק עם ציוני מזרח ומערב בקצוות הציר -->
                    <line x1="64" y1="230" x2="736" y2="230" stroke="rgba(148, 163, 184, 0.35)" stroke-width="1.5" stroke-dasharray="6 4"/>
                    <text x="765" y="230" text-anchor="middle" dominant-baseline="central" fill="#fde68a" font-size="15" font-weight="700">מזרח</text>
                    <text x="35" y="230" text-anchor="middle" dominant-baseline="central" fill="#fdba74" font-size="15" font-weight="700">מערב</text>

                    <!-- קשת המסלול ממזרח (ימין: 690,230) למערב (שמאל: 110,230) -->
                    <path id="moon-arc-track" d="M 690 230 Q 400 -20 110 230" fill="none" stroke="rgba(245, 215, 142, 0.55)" stroke-width="2.5" stroke-dasharray="7 5"/>

                    <!-- חץ עדין לכיוון התנועה (ממזרח למערב) -->
                    <path d="M 555 148 L 542 142 L 547 156 Z" fill="#f5d78e" opacity="0.8"/>

                    <!-- נקודת שיא הגובה (מרכז הקשת: 400, 105) -->
                    <g transform="translate(400, 105)">
                        <line x1="0" y1="0" x2="0" y2="125" stroke="rgba(148, 163, 184, 0.2)" stroke-width="1" stroke-dasharray="3 3"/>
                        <circle cx="0" cy="0" r="6.5" fill="#38bdf8" stroke="#0f172a" stroke-width="2"/>
                        <g class="arc-desktop-label">
                            <rect x="-86" y="-92" width="172" height="76" rx="14" fill="rgba(15, 23, 42, 0.9)" stroke="rgba(56, 189, 248, 0.5)" stroke-width="1.4"/>
                            <text x="0" y="-68" text-anchor="middle" fill="#7dd3fc" font-size="14" font-weight="700">שיא הגובה</text>
                            <text id="arc-transit-time" x="0" y="-44" text-anchor="middle" fill="#ffffff" font-size="19" font-weight="800">--:--</text>
                            <text id="arc-transit-meta" x="0" y="-24" text-anchor="middle" fill="#cbd5e1" font-size="13">גובה --°</text>
                        </g>
                    </g>

                    <!-- נקודת הזריחה - מזרח (ימין: 690, 230) -->
                    <g transform="translate(690, 230)">
                        <circle cx="0" cy="0" r="7" fill="#fbbf24" stroke="#0f172a" stroke-width="2"/>
                        <g class="arc-desktop-label">
                            <text x="0" y="-22" text-anchor="middle" fill="#fde68a" font-size="15" font-weight="700">זריחה</text>
                            <text id="arc-rise-time" x="0" y="27" text-anchor="middle" fill="#ffffff" font-size="20" font-weight="800">--:--</text>
                            <text id="arc-rise-dir" x="0" y="47" text-anchor="middle" fill="#cbd5e1" font-size="13">--</text>
                        </g>
                    </g>

                    <!-- נקודת השקיעה - מערב (שמאל: 110, 230) -->
                    <g transform="translate(110, 230)">
                        <circle cx="0" cy="0" r="7" fill="#f97316" stroke="#0f172a" stroke-width="2"/>
                        <g class="arc-desktop-label">
                            <text x="0" y="-22" text-anchor="middle" fill="#fdba74" font-size="15" font-weight="700">שקיעה</text>
                            <text id="arc-set-time" x="0" y="27" text-anchor="middle" fill="#ffffff" font-size="20" font-weight="800">--:--</text>
                            <text id="arc-set-dir" x="0" y="47" text-anchor="middle" fill="#cbd5e1" font-size="13">--</text>
                        </g>
                    </g>

                    <!-- סמן מיקום הירח הנוכחי על הקשת עם מופע הירח האמיתי (מוצג רק כשמעל האופק) -->
                    <g id="arc-current-moon" style="display: none;" transform="translate(400, 105)">
                        <circle cx="0" cy="0" r="16" fill="rgba(254, 240, 138, 0.22)" filter="url(#arcMoonGlow)"/>
                        <circle cx="0" cy="0" r="11" fill="#131c33" stroke="rgba(245, 215, 142, 0.55)" stroke-width="1.2"/>
                        <g clip-path="url(#arcMoonCircleClip)">
                            <path id="arc-moon-lit-path" d="" fill="#fef08a"/>
                        </g>
                        <text id="arc-current-moon-label" x="0" y="29" text-anchor="middle" fill="#fef08a" font-size="13" font-weight="700">כעת</text>
                    </g>

                    <!-- חיווי כשהירח מתחת לאופק -->
                    <g id="arc-below-horizon" style="display: none;" transform="translate(400, 272)">
                        <rect x="-140" y="-15" width="280" height="26" rx="13" fill="rgba(15, 23, 42, 0.9)" stroke="rgba(148, 163, 184, 0.35)"/>
                        <text id="arc-below-horizon-text" x="0" y="3" text-anchor="middle" fill="#cbd5e1" font-size="13" font-weight="500">הירח נמצא כעת מתחת לקו האופק</text>
                    </g>
                </svg>
            </div>

            <!-- כרטיסיות נתונים ברורות וקריאות במיוחד לטלפון נייד -->
            <div class="grid grid-cols-3 gap-2 mt-4 sm:hidden">
                <div class="bg-slate-950/60 border border-amber-400/25 rounded-2xl p-2.5 text-center">
                    <div class="text-[11px] font-semibold text-amber-200">זריחה</div>
                    <div id="mob-rise-time" class="text-sm font-extrabold text-white mt-1 tabular-nums">--:--</div>
                    <div id="mob-rise-dir" class="text-[10px] text-slate-300 mt-0.5 leading-tight">--</div>
                </div>
                <div class="bg-slate-950/60 border border-sky-400/30 rounded-2xl p-2.5 text-center">
                    <div class="text-[11px] font-semibold text-sky-200">שיא הגובה</div>
                    <div id="mob-transit-time" class="text-sm font-extrabold text-white mt-1 tabular-nums">--:--</div>
                    <div id="mob-transit-meta" class="text-[10px] text-slate-300 mt-0.5 leading-tight">--</div>
                </div>
                <div class="bg-slate-950/60 border border-orange-400/25 rounded-2xl p-2.5 text-center">
                    <div class="text-[11px] font-semibold text-orange-200">שקיעה</div>
                    <div id="mob-set-time" class="text-sm font-extrabold text-white mt-1 tabular-nums">--:--</div>
                    <div id="mob-set-dir" class="text-[10px] text-slate-300 mt-0.5 leading-tight">--</div>
                </div>
            </div>
        </section>

        <!-- אזור סימולציה מתחת למסלול הירח הקרוב (הופך למרחף בעת הפעלת סימולציה) -->
        <section id="sim-section" class="glass-card sim-tintable rounded-3xl p-4 sm:p-5">
            <div id="sim-header-row" class="flex flex-wrap items-center justify-center gap-2.5">
                <div class="flex flex-wrap items-center justify-center gap-2.5 sm:gap-3">
                    <button id="toggle-sim-btn" type="button" class="flex items-center gap-2 text-xs sm:text-sm font-medium bg-slate-800/90 hover:bg-slate-700/90 border border-sky-400/40 text-sky-100 px-4 py-2.5 rounded-xl transition cursor-pointer">
                        <span id="toggle-sim-btn-text">סימולציה: אני רוצה לראות את הירח במועד אחר</span>
                    </button>

                    <!-- תאריך ושעה המוצגים באזור הסימולציה (גלוי רק כשהסימולציה פעילה) -->
                    <div id="sim-datetime-box" class="hidden flex-wrap items-center gap-2.5 sm:gap-3 bg-slate-950/60 border border-slate-700/50 rounded-xl px-3 py-1.5 sm:px-3.5 sm:py-2">
                        <div class="text-right">
                            <div id="sim-active-greg" class="text-xs sm:text-sm font-medium text-slate-100">--</div>
                            <div id="sim-active-heb" class="text-[11px] sm:text-xs text-amber-200/85">--</div>
                        </div>
                        <div id="sim-active-clock" class="text-sm sm:text-lg font-bold tabular-nums tracking-wider text-sky-200 pr-2 border-r border-slate-700/60" dir="ltr">--:--</div>
                    </div>
                </div>

                <div id="sim-active-controls" class="hidden items-center gap-2 shrink-0">
                    <button id="sim-minimize-btn" type="button" class="hidden items-center gap-1 px-2.5 py-1 rounded-full text-xs font-semibold border bg-slate-800/90 hover:bg-slate-700 border-purple-300/45 text-purple-100 transition cursor-pointer">
                        <span id="sim-minimize-text">מזער</span>
                    </button>
                    <span id="sim-status-badge" class="px-2.5 py-1 rounded-full text-xs font-semibold border bg-purple-500/25 border-purple-300/50 text-purple-100 shrink-0">מצב סימולציה פעיל</span>
                </div>
            </div>

            <!-- פאנל הסמנים של הסימולציה (נפתח בעת הפעלת סימולציה) -->
            <div id="sim-panel" class="hidden mt-4 pt-4 border-t border-purple-300/25 space-y-4">
                <div class="flex flex-wrap items-center justify-end gap-2">
                    <button id="reset-sim-btn" type="button" class="text-xs font-semibold px-3 py-1.5 rounded-lg bg-slate-900/80 hover:bg-slate-800 border border-purple-300/40 text-purple-100 transition cursor-pointer">
                        איפוס להיום ועכשיו
                    </button>
                </div>

                <div class="grid grid-cols-1 md:grid-cols-2 gap-4">
                    <!-- סקאלה ימנית: שעה אחרת ביום (חצות מימין, 23:55 משמאל) -->
                    <div class="bg-slate-950/55 border border-purple-300/25 rounded-2xl p-3.5 space-y-2">
                        <div class="flex items-center justify-between text-xs sm:text-sm">
                            <label for="sim-time-slider" class="font-semibold text-slate-200">שעה אחרת ביום</label>
                            <span id="sim-time-label" class="font-bold text-sky-200 tabular-nums" dir="ltr">12:00</span>
                        </div>
                        <input id="sim-time-slider" dir="rtl" type="range" min="0" max="1435" step="5" value="720" class="sim-slider w-full">
                        <div class="flex justify-between text-[11px] text-slate-400" dir="rtl">
                            <span dir="ltr">00:00</span>
                            <span dir="ltr">06:00</span>
                            <span dir="ltr">12:00</span>
                            <span dir="ltr">18:00</span>
                            <span dir="ltr">23:55</span>
                        </div>
                    </div>

                    <!-- סקאלה שמאלית: יום אחר במחזור הירח -->
                    <div class="bg-slate-950/55 border border-purple-300/25 rounded-2xl p-3.5 space-y-2">
                        <div class="flex items-center justify-between text-xs sm:text-sm">
                            <label for="sim-day-slider" class="font-semibold text-slate-200">יום אחר במחזור הירח</label>
                            <span id="sim-day-offset-label" class="font-bold text-amber-200">היום</span>
                        </div>
                        <input id="sim-day-slider" dir="rtl" type="range" min="-15" max="15" step="1" value="0" class="sim-slider w-full">
                        <div class="flex justify-between text-[11px] text-slate-400">
                            <span>לפני 15 יום</span>
                            <span>היום</span>
                            <span>בעוד 15 יום</span>
                        </div>
                    </div>
                </div>
            </div>
        </section>

        <!-- מועד הירח המלא הבא והירח החדש הבא (ללא גוון סימולציה) -->
        <div class="grid grid-cols-1 md:grid-cols-2 gap-6">
            <!-- הירח המלא הבא -->
            <section class="glass-card glass-card-hover rounded-3xl p-5 sm:p-6 flex items-center gap-4">
                <div class="w-14 h-14 rounded-full bg-gradient-to-br from-amber-100 via-amber-200 to-amber-400 shadow-[0_0_25px_rgba(251,191,36,0.4)] shrink-0 border border-amber-100/60"></div>
                <div class="min-w-0 flex-1">
                    <div class="flex flex-wrap items-center justify-between gap-2">
                        <h2 class="text-base sm:text-lg font-bold text-amber-100">הירח המלא הבא</h2>
                        <span id="next-full-countdown" class="px-2.5 py-0.5 rounded-full text-xs font-semibold bg-amber-400/15 border border-amber-300/35 text-amber-200">--</span>
                    </div>
                    <div id="next-full-greg" class="text-sm sm:text-base font-semibold text-white mt-1.5">--</div>
                    <div id="next-full-heb" class="text-xs sm:text-sm text-amber-200/85 mt-0.5">--</div>
                </div>
            </section>

            <!-- הירח החדש הבא -->
            <section class="glass-card glass-card-hover rounded-3xl p-5 sm:p-6 flex items-center gap-4">
                <div class="w-14 h-14 rounded-full bg-slate-900 border-2 border-sky-400/40 shadow-[inset_0_0_16px_rgba(56,189,248,0.18)] shrink-0"></div>
                <div class="min-w-0 flex-1">
                    <div class="flex flex-wrap items-center justify-between gap-2">
                        <h2 class="text-base sm:text-lg font-bold text-sky-100">הירח החדש הבא</h2>
                        <span id="next-new-countdown" class="px-2.5 py-0.5 rounded-full text-xs font-semibold bg-sky-400/15 border border-sky-300/35 text-sky-200">--</span>
                    </div>
                    <div id="next-new-greg" class="text-sm sm:text-base font-semibold text-white mt-1.5">--</div>
                    <div id="next-new-heb" class="text-xs sm:text-sm text-sky-200/85 mt-0.5">--</div>
                </div>
            </section>
        </div>

        <!-- פוטר קטן -->
        <footer class="text-center text-xs text-slate-500 pt-2 pb-4">
            חישובים אסטרונומיים עצמאיים לפי שיטת Jean Meeus (כולל פרלקסה טופוצנטרית ושבירה אטמוספרית) • מותאם לשעון ישראל (Asia/Jerusalem)
        </footer>
    </main>

    <!-- כלי זמני לתצוגה מקדימה של טלפון נייד -->
    <div id="mobile-preview-ui">
        <!-- כפתור צף בפינה השמאלית התחתונה -->
        <button id="open-mobile-preview-btn" type="button" class="fixed bottom-4 left-4 z-40 flex items-center gap-2 px-4 py-2.5 rounded-full bg-sky-500/90 hover:bg-sky-400 text-slate-950 font-bold text-xs sm:text-sm shadow-[0_10px_30px_rgba(14,165,233,0.45)] border border-sky-200/70 transition cursor-pointer">
            <svg class="w-4 h-4 shrink-0" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round">
                <rect x="6" y="2" width="12" height="20" rx="2.5"/>
                <line x1="12" y1="18" x2="12.01" y2="18"/>
            </svg>
            <span>תצוגת טלפון נייד (זמני)</span>
        </button>

        <!-- מודל המדמה מסך של טלפון נייד -->
        <div id="mobile-preview-modal" class="hidden fixed inset-0 z-50 bg-slate-950/85 backdrop-blur-md flex flex-col items-center justify-center p-3 sm:p-5">
            <!-- סרגל בקרה עליון לבחירת רוחב מכשיר וסגירה -->
            <div class="w-full max-w-md flex flex-wrap items-center justify-between gap-2 mb-3">
                <div class="flex items-center gap-1.5 bg-slate-900/90 border border-slate-700/70 rounded-xl p-1">
                    <button type="button" data-phone-width="360" class="phone-size-btn px-2.5 py-1 rounded-lg text-xs font-medium text-slate-300 hover:text-white transition cursor-pointer">קטן (360px)</button>
                    <button type="button" data-phone-width="390" class="phone-size-btn px-2.5 py-1 rounded-lg text-xs font-semibold bg-sky-500/25 text-sky-200 border border-sky-400/40 transition cursor-pointer">רגיל (390px)</button>
                    <button type="button" data-phone-width="430" class="phone-size-btn px-2.5 py-1 rounded-lg text-xs font-medium text-slate-300 hover:text-white transition cursor-pointer">גדול (430px)</button>
                </div>
                <button id="close-mobile-preview-btn" type="button" class="px-3.5 py-1.5 rounded-xl bg-rose-500/20 hover:bg-rose-500/35 border border-rose-400/40 text-rose-100 text-xs font-semibold transition cursor-pointer">
                    סגור תצוגה ✕
                </button>
            </div>

            <!-- מסגרת הטלפון -->
            <div id="mobile-device-shell" class="relative bg-slate-900 rounded-[2.6rem] p-2.5 border-[3px] border-slate-600/80 shadow-[0_25px_70px_rgba(0,0,0,0.85)] transition-all duration-300" style="width: 410px; max-width: 100%;">
                <!-- מגרעת עליונה (Notch) -->
                <div class="w-24 h-4 bg-slate-950 rounded-b-2xl mx-auto mb-1.5 flex items-center justify-center">
                    <span class="w-10 h-1 rounded-full bg-slate-800"></span>
                </div>
                <!-- מסך הנייד האמיתי (iframe ברוחב מובייל כך שכל ה-breakpoints של Tailwind יפעלו) -->
                <div class="rounded-[2rem] overflow-hidden bg-slate-950 border border-slate-800">
                    <iframe id="mobile-preview-frame" title="תצוגה מקדימה של טלפון נייד" class="w-full h-[78vh] max-h-[820px] border-0 block bg-slate-950"></iframe>
                </div>
            </div>
        </div>
    </div>

    <script>
    (function () {
        'use strict';

        // ==========================================
        // 1. קבועים, ערים בישראל ומצב מערכת
        // ==========================================
        const PI = Math.PI;
        const RAD = PI / 180;
        const DEG = 180 / PI;
        const DAY_MS = 86400000;
        const SYNODIC_MONTH = 29.530588853;
        const TIMEZONE = 'Asia/Jerusalem';
        // סף גובה נראה לירח (כולל רדיוס זוויתי עליון לאחר חישוב שבירה אטמוספרית)
        const HORIZON_ALT_DEG = -0.27;

        const CITIES = {
            tel_aviv:   { name: 'תל אביב - יפו', lat: 32.0853, lon: 34.7818 },
            jerusalem:  { name: 'ירושלים',       lat: 31.7683, lon: 35.2137 },
            haifa:      { name: 'חיפה',          lat: 32.7940, lon: 34.9896 },
            rehovot:    { name: 'רחובות',        lat: 31.8928, lon: 34.8113 },
            beer_sheva: { name: 'באר שבע',       lat: 31.2530, lon: 34.7915 },
            eilat:      { name: 'אילת',          lat: 29.5577, lon: 34.9519 }
        };

        let currentCityKey = 'tel_aviv';
        let isSimMode = false;
        let isSimMinimized = false;
        let simDayOffset = 0;
        let simMinutesOfDay = 720;

        // מטמון לחישובים כבדים
        let lastHeavyCalcKey = '';
        let cachedTrack = null;
        let lastPhaseEventsKey = '';
        let cachedNextFull = null;
        let cachedNextNew = null;

        // מצב מצפן חי (חיישני טלפון נייד)
        let isLiveCompassActive = false;
        let liveCompassHandler = null;
        let liveCompassEventName = null;
        let liveCompassFallbackTimer = null;
        let liveCompassEventCount = 0;
        let liveCompassHeading = null;
        let dialContinuousAngle = 0;

        // ==========================================
        // 2. מנוע חישוב אסטרונומי (Jean Meeus)
        // ==========================================

        /** המרת Date למספר ימים מ-J2000.0 */
        function toDaysSinceJ2000(date) {
            return (date.getTime() / DAY_MS) - 10957.5;
        }

        /** זמן כוכבי מקומי (Sidereal Time) ברדיאנים */
        function siderealTime(d, lw) {
            return RAD * (280.16 + 360.9856235 * d) - lw;
        }

        /** קואורדינטות השמש (אורך אקליפטי, עלייה ישרה ונטייה) */
        function getSunCoords(d) {
            const M = RAD * (357.5291 + 0.98560028 * d);
            const C = RAD * (1.9148 * Math.sin(M) + 0.02 * Math.sin(2 * M) + 0.0003 * Math.sin(3 * M));
            const P = RAD * 102.9372;
            const L = M + C + P + PI;
            const e = RAD * 23.4397;
            const ra = Math.atan2(Math.sin(L) * Math.cos(e), Math.cos(L));
            const dec = Math.asin(Math.sin(e) * Math.sin(L));
            return { ra, dec, eclLon: L };
        }

        /** גובה השמש במעלות מעל האופק (לחישוב אור/חושך במסלול הירח) */
        function getSunAltitude(date, lat, lon) {
            const d = toDaysSinceJ2000(date);
            const lw = -lon * RAD;
            const phi = lat * RAD;
            const c = getSunCoords(d);
            const H = siderealTime(d, lw) - c.ra;
            return Math.asin(Math.sin(phi) * Math.sin(c.dec) + Math.cos(phi) * Math.cos(c.dec) * Math.cos(H)) * DEG;
        }

        /** קואורדינטות הירח (כולל תיקונים מרכזיים של Meeus: Evection, Variation, Annual Eq) */
        function getMoonCoords(d) {
            const L = RAD * (218.316 + 13.176396 * d);
            const M = RAD * (134.963 + 13.064993 * d);
            const F = RAD * (93.272 + 13.229350 * d);
            const Ms = RAD * (357.5291 + 0.98560028 * d);
            const D = RAD * (297.8502 + 12.19074912 * d);

            // אורך ורוחב אקליפטיים
            const l = L + RAD * (
                6.289 * Math.sin(M) +
                1.274 * Math.sin(2 * D - M) +
                0.658 * Math.sin(2 * D) +
                0.214 * Math.sin(2 * M) -
                0.186 * Math.sin(Ms) -
                0.114 * Math.sin(2 * F)
            );
            const b = RAD * (
                5.128 * Math.sin(F) +
                0.280 * Math.sin(M + F) +
                0.277 * Math.sin(M - F) +
                0.173 * Math.sin(2 * D - F)
            );
            // מרחק ממרכז כדור הארץ (ק"מ)
            const dist = 385001 - 20905 * Math.cos(M) - 3699 * Math.cos(2 * D - M) - 2956 * Math.cos(2 * D) - 570 * Math.cos(2 * M);

            const e = RAD * 23.4397;
            const ra = Math.atan2(Math.sin(l) * Math.cos(e) - Math.tan(b) * Math.sin(e), Math.cos(l));
            const dec = Math.asin(Math.sin(b) * Math.cos(e) + Math.cos(b) * Math.sin(e) * Math.sin(l));

            return { ra, dec, dist, eclLon: l, eclLat: b };
        }

        /** תיקון שבירה אטמוספרית (ברדיאנים) */
        function astroRefraction(hRad) {
            const h = hRad < 0 ? 0 : hRad;
            return 0.0002967 / Math.tan(h + 0.00312536 / (h + 0.08901179));
        }

        /**
         * חישוב מיקום הירח בשמיים (אזימוט מצפון 0-360° וגובה טופוצנטרי במעלות כולל פרלקסה ושבירה)
         */
        function getMoonPosition(date, lat, lon) {
            const d = toDaysSinceJ2000(date);
            const lw = -lon * RAD;
            const phi = lat * RAD;
            const c = getMoonCoords(d);
            const H = siderealTime(d, lw) - c.ra;

            // גובה ואזימוט גיאוצנטריים
            const sinAlt = Math.sin(phi) * Math.sin(c.dec) + Math.cos(phi) * Math.cos(c.dec) * Math.cos(H);
            const h0 = Math.asin(Math.max(-1, Math.min(1, sinAlt)));

            // פרלקסה טופוצנטרית (קריטית לדיוק מיקום הירח בכ-1°)
            const hp = Math.asin(6378.14 / c.dist);
            const hTopo = h0 - hp * Math.cos(h0);

            // שבירה אטמוספרית
            const hApparent = hTopo + astroRefraction(hTopo);

            // אזימוט מדרום -> המרה לצפון (0°=צפון, 90°=מזרח, 180°=דרום, 270°=מערב)
            const azFromSouth = Math.atan2(Math.sin(H), Math.cos(H) * Math.sin(phi) - Math.tan(c.dec) * Math.cos(phi));
            const azimuth = ((azFromSouth * DEG) + 180 + 360) % 360;

            return {
                altitude: hApparent * DEG,
                azimuth: azimuth,
                distance: c.dist
            };
        }

        /** זווית אלונגציה בין הירח לשמש במעלות [0, 360) */
        function getMoonElongationDeg(date) {
            const d = toDaysSinceJ2000(date);
            const sun = getSunCoords(d);
            const moon = getMoonCoords(d);
            return (((moon.eclLon - sun.eclLon) * DEG) % 360 + 360) % 360;
        }

        /** נתוני מופע הירח, אחוז הארה, גיל ומגמה */
        function getMoonPhaseData(date) {
            const elongDeg = getMoonElongationDeg(date);
            const phase = elongDeg / 360; // 0 = מולד, 0.5 = מלא
            const illumination = (1 - Math.cos(elongDeg * RAD)) / 2;
            const age = phase * SYNODIC_MONTH;
            const isWaxing = phase < 0.5;

            // השארת שמות המופעים "מולד ירח" ו"ירח מלא" בלבד
            let phaseName = '';
            if (phase <= 0.03 || phase >= 0.97) {
                phaseName = 'מולד ירח';
            } else if (Math.abs(phase - 0.5) <= 0.03) {
                phaseName = 'ירח מלא';
            }

            return { phase, elongDeg, illumination, age, isWaxing, phaseName };
        }

        /** איתור המועד המדויק הבא של ירח מלא (targetDeg=180) או מולד ירח (targetDeg=0) */
        function findNextLunarPhase(fromDate, targetDeg) {
            const currentElong = getMoonElongationDeg(fromDate);
            let diff = ((targetDeg - currentElong) % 360 + 360) % 360;
            if (diff < 1.5) diff += 360;

            let t = fromDate.getTime() + (diff / 360) * SYNODIC_MONTH * DAY_MS;

            // שיפור איטרטיבי לדיוק של פחות מדקה
            for (let i = 0; i < 6; i++) {
                const elong = getMoonElongationDeg(new Date(t));
                let err = ((targetDeg - elong + 540) % 360) - 180;
                t += (err / 360) * SYNODIC_MONTH * DAY_MS;
            }
            return new Date(t);
        }

        /** חיפוש חציית אופק (זריחה או שקיעה) בדיוק של ~10 שניות באמצעות חצייה בינארית */
        function refineHorizonCrossing(t1, t2, lat, lon, lookingForRise) {
            let lo = t1;
            let hi = t2;
            for (let i = 0; i < 12; i++) {
                const mid = (lo + hi) / 2;
                const alt = getMoonPosition(new Date(mid), lat, lon).altitude;
                const above = alt >= HORIZON_ALT_DEG;
                if ((lookingForRise && above) || (!lookingForRise && !above)) {
                    hi = mid;
                } else {
                    lo = mid;
                }
            }
            const finalTime = new Date((lo + hi) / 2);
            const pos = getMoonPosition(finalTime, lat, lon);
            return { time: finalTime, azimuth: pos.azimuth, altitude: pos.altitude };
        }

        /**
         * חישוב מסלול הירח הנוכחי (אם מעל האופק) או הקרוב (אם מתחת לאופק): זריחה -> שיא הגובה -> שקיעה
         */
        function findUpcomingLunarTrack(refDate, lat, lon) {
            const stepMs = 10 * 60000; // 10 דקות
            const nowMs = refDate.getTime();
            const nowPos = getMoonPosition(refDate, lat, lon);
            const isUpNow = nowPos.altitude >= HORIZON_ALT_DEG;

            let rise = null;
            let set = null;

            if (isUpNow) {
                // חיפוש אחורה לזריחה האחרונה
                let prevT = nowMs;
                let prevAlt = nowPos.altitude;
                for (let i = 1; i <= 150; i++) {
                    const t = nowMs - i * stepMs;
                    const alt = getMoonPosition(new Date(t), lat, lon).altitude;
                    if (alt < HORIZON_ALT_DEG && prevAlt >= HORIZON_ALT_DEG) {
                        rise = refineHorizonCrossing(t, prevT, lat, lon, true);
                        break;
                    }
                    prevT = t;
                    prevAlt = alt;
                }

                // חיפוש קדימה לשקיעה הקרובה
                prevT = nowMs;
                prevAlt = nowPos.altitude;
                for (let i = 1; i <= 150; i++) {
                    const t = nowMs + i * stepMs;
                    const alt = getMoonPosition(new Date(t), lat, lon).altitude;
                    if (alt < HORIZON_ALT_DEG && prevAlt >= HORIZON_ALT_DEG) {
                        set = refineHorizonCrossing(prevT, t, lat, lon, false);
                        break;
                    }
                    prevT = t;
                    prevAlt = alt;
                }
            } else {
                // הירח מתחת לאופק -> מחפשים את הזריחה הבאה ואחריה את השקיעה
                let prevT = nowMs;
                let prevAlt = nowPos.altitude;
                for (let i = 1; i <= 200; i++) {
                    const t = nowMs + i * stepMs;
                    const alt = getMoonPosition(new Date(t), lat, lon).altitude;
                    if (alt >= HORIZON_ALT_DEG && prevAlt < HORIZON_ALT_DEG) {
                        rise = refineHorizonCrossing(prevT, t, lat, lon, true);
                        break;
                    }
                    prevT = t;
                    prevAlt = alt;
                }

                if (rise) {
                    let sPrevT = rise.time.getTime() + 60000;
                    let sPrevAlt = getMoonPosition(new Date(sPrevT), lat, lon).altitude;
                    for (let i = 1; i <= 160; i++) {
                        const t = rise.time.getTime() + i * stepMs;
                        const alt = getMoonPosition(new Date(t), lat, lon).altitude;
                        if (alt < HORIZON_ALT_DEG && sPrevAlt >= HORIZON_ALT_DEG) {
                            set = refineHorizonCrossing(sPrevT, t, lat, lon, false);
                            break;
                        }
                        sPrevT = t;
                        sPrevAlt = alt;
                    }
                }
            }

            // חישוב שיא הגובה (Transit) בין הזריחה לשקיעה
            let transit = null;
            if (rise && set && set.time.getTime() > rise.time.getTime()) {
                const startT = rise.time.getTime();
                const endT = set.time.getTime();
                let bestT = (startT + endT) / 2;
                let bestAlt = -90;

                // סריקה גסה כל 5 דקות
                for (let t = startT; t <= endT; t += 5 * 60000) {
                    const alt = getMoonPosition(new Date(t), lat, lon).altitude;
                    if (alt > bestAlt) {
                        bestAlt = alt;
                        bestT = t;
                    }
                }
                // חידוד כל דקה סביב השיא
                const refineStart = Math.max(startT, bestT - 6 * 60000);
                const refineEnd = Math.min(endT, bestT + 6 * 60000);
                for (let t = refineStart; t <= refineEnd; t += 60000) {
                    const alt = getMoonPosition(new Date(t), lat, lon).altitude;
                    if (alt > bestAlt) {
                        bestAlt = alt;
                        bestT = t;
                    }
                }
                const bestDate = new Date(bestT);
                const bestPos = getMoonPosition(bestDate, lat, lon);
                transit = { time: bestDate, azimuth: bestPos.azimuth, altitude: bestPos.altitude };
            }

            return { rise, transit, set };
        }

        // ==========================================
        // 3. עזרי עיצוב תאריך, שעה וכיוונים בעברית
        // ==========================================

        function formatTimeIsrael(date, withSeconds = false) {
            return new Intl.DateTimeFormat('he-IL', {
                timeZone: TIMEZONE,
                hour: '2-digit',
                minute: '2-digit',
                ...(withSeconds ? { second: '2-digit' } : {}),
                hour12: false
            }).format(date);
        }

        function formatGregorianIsrael(date) {
            return new Intl.DateTimeFormat('he-IL', {
                timeZone: TIMEZONE,
                weekday: 'long',
                day: 'numeric',
                month: 'long',
                year: 'numeric'
            }).format(date);
        }

        /** המרת מספר שלם לאותיות עבריות (גימטריה) עם גרש או גרשיים כמקובל */
        function numberToHebrewLetters(num) {
            let n = Math.floor(num);
            if (!n || n <= 0) return '';

            let letters = '';
            while (n >= 400) { letters += 'ת'; n -= 400; }
            const hundreds = [[300, 'ש'], [200, 'ר'], [100, 'ק']];
            for (const [val, ch] of hundreds) {
                if (n >= val) { letters += ch; n -= val; }
            }

            if (n === 15) {
                letters += 'טו';
                n = 0;
            } else if (n === 16) {
                letters += 'טז';
                n = 0;
            } else {
                const tens = [[90, 'צ'], [80, 'פ'], [70, 'ע'], [60, 'ס'], [50, 'נ'], [40, 'מ'], [30, 'ל'], [20, 'כ'], [10, 'י']];
                for (const [val, ch] of tens) {
                    if (n >= val) { letters += ch; n -= val; }
                }
                const units = [[9, 'ט'], [8, 'ח'], [7, 'ז'], [6, 'ו'], [5, 'ה'], [4, 'ד'], [3, 'ג'], [2, 'ב'], [1, 'א']];
                for (const [val, ch] of units) {
                    if (n >= val) { letters += ch; n -= val; }
                }
            }

            if (letters.length === 1) return `${letters}׳`;
            return `${letters.slice(0, -1)}״${letters.slice(-1)}`;
        }

        function formatHebrewDateIsrael(date) {
            try {
                const parts = new Intl.DateTimeFormat('he-IL-u-ca-hebrew', {
                    timeZone: TIMEZONE,
                    day: 'numeric',
                    month: 'long',
                    year: 'numeric'
                }).formatToParts(date);

                return parts.map((part) => {
                    if (part.type === 'day' && /\d/.test(part.value)) {
                        const dayNum = parseInt(part.value.replace(/[^\d]/g, ''), 10);
                        return numberToHebrewLetters(dayNum);
                    }
                    if (part.type === 'year' && /\d/.test(part.value)) {
                        const yearNum = parseInt(part.value.replace(/[^\d]/g, ''), 10);
                        // הצגת השנה ללא ספרת האלפים כמקובל (למשל תשפ״ז)
                        const shortYear = yearNum % 1000;
                        return numberToHebrewLetters(shortYear > 0 ? shortYear : yearNum);
                    }
                    return part.value;
                }).join('');
            } catch (e) {
                return '';
            }
        }

        /** חילוץ רכיבי תאריך ושעה לפי אזור הזמן של ישראל */
        function getIsraelParts(date) {
            const parts = new Intl.DateTimeFormat('en-CA', {
                timeZone: TIMEZONE,
                year: 'numeric',
                month: '2-digit',
                day: '2-digit',
                hour: '2-digit',
                minute: '2-digit',
                second: '2-digit',
                hourCycle: 'h23'
            }).formatToParts(date);

            const map = {};
            for (const p of parts) {
                if (p.type !== 'literal') {
                    map[p.type] = parseInt(p.value, 10);
                }
            }
            return {
                year: map.year,
                month: map.month,
                day: map.day,
                hour: map.hour === 24 ? 0 : map.hour,
                minute: map.minute,
                second: map.second
            };
        }

        /** בניית אובייקט Date מדויק לשעה ותאריך מקומיים בישראל (כולל מעברי שעון קיץ/חורף) */
        function createIsraelDate(dayOffset, minutesOfDay) {
            const nowParts = getIsraelParts(new Date());
            const hours = Math.floor(minutesOfDay / 60);
            const minutes = minutesOfDay % 60;
            const targetWallMs = Date.UTC(nowParts.year, nowParts.month - 1, nowParts.day + dayOffset, hours, minutes, 0);

            let candidate = new Date(targetWallMs - 2 * 3600000);
            for (let i = 0; i < 2; i++) {
                const p = getIsraelParts(candidate);
                const actualWallMs = Date.UTC(p.year, p.month - 1, p.day, p.hour, p.minute, p.second);
                candidate = new Date(candidate.getTime() + (targetWallMs - actualWallMs));
            }
            return candidate;
        }

        /** תגית יום יחסי (מחר / אתמול) ביחס למועד הייחוס לפי שעון ישראל */
        function getRelativeDayTag(eventDate, refDate) {
            const ep = getIsraelParts(eventDate);
            const rp = getIsraelParts(refDate);
            const eventDayUtc = Date.UTC(ep.year, ep.month - 1, ep.day);
            const refDayUtc = Date.UTC(rp.year, rp.month - 1, rp.day);
            const diffDays = Math.round((eventDayUtc - refDayUtc) / DAY_MS);

            if (diffDays === 1) return ' (מחר)';
            if (diffDays === -1) return ' (אתמול)';
            return '';
        }

        /** עיצוב ספירה לאחור בימים למועד הירח המלא/החדש הבא */
        function formatCountdownDays(targetDate, fromDate) {
            const diffDays = Math.round((targetDate.getTime() - fromDate.getTime()) / DAY_MS);
            if (diffDays <= 0) return 'היום';
            if (diffDays === 1) return 'מחר';
            if (diffDays === 2) return 'בעוד יומיים';
            return `בעוד ${diffDays} ימים`;
        }

        /** המרת אזימוט (0-360°) לכיוון מילולי בעברית לפי 8 רוחות השמיים */
        function getCompassDirectionHebrew(az) {
            const norm = ((az % 360) + 360) % 360;
            const directions = [
                'צפון',
                'צפון-מזרח',
                'מזרח',
                'דרום-מזרח',
                'דרום',
                'דרום-מערב',
                'מערב',
                'צפון-מערב'
            ];
            return directions[Math.round(norm / 45) % 8];
        }

        /** הנחיה ברורה בעברית היכן להביט בשמיים לפי כיוון וגובה */
        function getMoonDirectionInstruction(az, alt) {
            const dir = getCompassDirectionHebrew(az);
            const altRounded = Math.round(alt);
            let heightDesc = 'בגובה בינוני בשמיים';
            if (altRounded < 15) {
                heightDesc = 'נמוך קרוב לקו האופק';
            } else if (altRounded < 35) {
                heightDesc = 'בגובה נמוך-בינוני מעל האופק';
            } else if (altRounded >= 60) {
                heightDesc = 'גבוה מאוד בשמיים';
            }
            return `הבט לכיוון ${dir}, ${heightDesc} (כ-${altRounded}° מעל האופק).`;
        }

        // ==========================================
        // 4. יצירת אלמנטים גרפיים (כוכבים, שושנת רוחות ואיורים)
        // ==========================================

        /** יצירת שכבת כוכבים עדינה ברקע */
        function initStars() {
            const container = document.getElementById('stars-container');
            if (!container || container.childElementCount > 0) return;

            const fragment = document.createDocumentFragment();
            for (let i = 0; i < 65; i++) {
                const star = document.createElement('span');
                star.className = 'star';
                const size = (Math.random() * 2 + 1).toFixed(1);
                star.style.width = `${size}px`;
                star.style.height = `${size}px`;
                star.style.top = `${(Math.random() * 100).toFixed(2)}%`;
                star.style.left = `${(Math.random() * 100).toFixed(2)}%`;
                star.style.setProperty('--dur', `${(Math.random() * 4 + 2.5).toFixed(1)}s`);
                star.style.setProperty('--delay', `${(Math.random() * 4).toFixed(1)}s`);
                fragment.appendChild(star);
            }
            container.appendChild(fragment);
        }

        /** יצירת שנתות וציוני מעלות סביב מעגל שושנת הרוחות */
        function initCompassTicks() {
            const group = document.getElementById('compass-ticks');
            if (!group || group.childElementCount > 0) return;

            const svgNS = 'http://www.w3.org/2000/svg';
            const cx = 120;
            const cy = 120;

            for (let deg = 0; deg < 360; deg += 5) {
                const rad = (deg - 90) * RAD;
                const isMajor = deg % 45 === 0;
                const isMedium = deg % 15 === 0;

                const rOuter = 108;
                const rInner = isMajor ? 95 : (isMedium ? 99 : 103);

                const line = document.createElementNS(svgNS, 'line');
                line.setAttribute('x1', (cx + rOuter * Math.cos(rad)).toFixed(2));
                line.setAttribute('y1', (cy + rOuter * Math.sin(rad)).toFixed(2));
                line.setAttribute('x2', (cx + rInner * Math.cos(rad)).toFixed(2));
                line.setAttribute('y2', (cy + rInner * Math.sin(rad)).toFixed(2));
                line.setAttribute('stroke', isMajor ? 'rgba(226, 232, 240, 0.72)' : (isMedium ? 'rgba(148, 163, 184, 0.45)' : 'rgba(148, 163, 184, 0.25)'));
                line.setAttribute('stroke-width', isMajor ? '1.6' : '1');
                group.appendChild(line);

                // ציוני מעלות כל 45° סביב היקף המעגל
                if (isMajor) {
                    const rLabel = 122;
                    const lx = (cx + rLabel * Math.cos(rad)).toFixed(1);
                    const ly = (cy + rLabel * Math.sin(rad)).toFixed(1);

                    const labelGroup = document.createElementNS(svgNS, 'g');
                    labelGroup.setAttribute('class', 'compass-deg-label');
                    labelGroup.setAttribute('data-cx', lx);
                    labelGroup.setAttribute('data-cy', ly);
                    labelGroup.setAttribute('transform', `rotate(0 ${lx} ${ly})`);

                    const text = document.createElementNS(svgNS, 'text');
                    text.setAttribute('x', lx);
                    text.setAttribute('y', ly);
                    text.setAttribute('text-anchor', 'middle');
                    text.setAttribute('dominant-baseline', 'central');
                    text.setAttribute('fill', deg === 0 ? '#fca5a5' : '#94a3b8');
                    text.setAttribute('font-size', '10.5');
                    text.setAttribute('font-weight', deg % 90 === 0 ? '700' : '500');
                    text.textContent = `${deg}°`;

                    labelGroup.appendChild(text);
                    group.appendChild(labelGroup);
                }
            }
        }

        /** בניית נתיב SVG מדויק לחלק המואר של הירח (חצי הכדור הצפוני - ישראל) */
        function buildMoonLitPath(phase, cx, cy, r) {
            if (phase <= 0.005 || phase >= 0.995) {
                return '';
            }
            if (Math.abs(phase - 0.5) <= 0.005) {
                return `M ${cx} ${cy - r} A ${r} ${r} 0 1 1 ${cx} ${cy + r} A ${r} ${r} 0 1 1 ${cx} ${cy - r} Z`;
            }

            const phaseAngle = phase * 2 * PI;
            const rx = Math.max(0.01, Math.abs(r * Math.cos(phaseAngle)));
            const topY = cy - r;
            const botY = cy + r;

            if (phase < 0.5) {
                // ירח מתמלא: הצד הימני מואר
                const termSweep = phase < 0.25 ? 0 : 1;
                return `M ${cx} ${topY} A ${r} ${r} 0 0 1 ${cx} ${botY} A ${rx.toFixed(3)} ${r} 0 0 ${termSweep} ${cx} ${topY} Z`;
            } else {
                // ירח מתמעט: הצד השמאלי מואר
                const termSweep = phase < 0.75 ? 0 : 1;
                return `M ${cx} ${topY} A ${r} ${r} 0 0 0 ${cx} ${botY} A ${rx.toFixed(3)} ${r} 0 0 ${termSweep} ${cx} ${topY} Z`;
            }
        }

        /** עדכון איור מבט העל: מיקום הירח במסלולו נגד כיוון השעון וקשת ההתקדמות */
        function updateOrbitDiagram(elongDeg) {
            const cx = 240;
            const cy = 150;
            const r = 104;
            const rad = elongDeg * RAD;

            // נגד כיוון השעון ממבט מעל הקוטב הצפוני (0° מימין לכיוון השמש)
            const mx = cx + r * Math.cos(rad);
            const my = cy - r * Math.sin(rad);

            const moonGroup = document.getElementById('orbit-moon-group');
            const sightLine = document.getElementById('orbit-sight-line');
            const progressArc = document.getElementById('orbit-progress-arc');

            if (moonGroup) {
                moonGroup.setAttribute('transform', `translate(${mx.toFixed(1)}, ${my.toFixed(1)})`);
            }
            if (sightLine) {
                sightLine.setAttribute('x2', mx.toFixed(1));
                sightLine.setAttribute('y2', my.toFixed(1));
            }
            if (progressArc) {
                if (elongDeg < 1.5) {
                    progressArc.setAttribute('d', '');
                } else {
                    const clampedDeg = Math.min(359.5, elongDeg);
                    const cRad = clampedDeg * RAD;
                    const ax = cx + r * Math.cos(cRad);
                    const ay = cy - r * Math.sin(cRad);
                    const largeArc = clampedDeg > 180 ? 1 : 0;
                    progressArc.setAttribute(
                        'd',
                        `M ${cx + r} ${cy} A ${r} ${r} 0 ${largeArc} 0 ${ax.toFixed(2)} ${ay.toFixed(2)}`
                    );
                }
            }
        }

        /** יצירת מעבר צבע הדרגתי ועדין בין תכלת (שעות אור) לכהה (שעות חושך) לאורך קשת המסלול */
        function updateArcDayNightGradient(track, lat, lon) {
            const grad = document.getElementById('arcDayNightGrad');
            if (!grad || !track || !track.rise || !track.set) return;

            const startT = track.rise.time.getTime();
            const endT = track.set.time.getTime();
            const span = endT - startT;
            if (span <= 0) return;

            const svgNS = 'http://www.w3.org/2000/svg';
            while (grad.firstChild) {
                grad.removeChild(grad.firstChild);
            }

            const steps = 16;
            for (let i = 0; i <= steps; i++) {
                const ratio = i / steps;
                const sampleDate = new Date(startT + ratio * span);
                const sunAlt = getSunAltitude(sampleDate, lat, lon);

                // מעבר חלק בין לילה (-8°) ליום מלא (+8°)
                const daylightFactor = Math.max(0, Math.min(1, (sunAlt + 8) / 16));
                const rCol = Math.round(15 + (56 - 15) * daylightFactor);
                const gCol = Math.round(23 + (189 - 23) * daylightFactor);
                const bCol = Math.round(42 + (248 - 42) * daylightFactor);
                const opacity = (0.10 + 0.20 * daylightFactor).toFixed(3);

                const stop = document.createElementNS(svgNS, 'stop');
                stop.setAttribute('offset', `${(ratio * 100).toFixed(1)}%`);
                stop.setAttribute('stop-color', `rgb(${rCol}, ${gCol}, ${bCol})`);
                stop.setAttribute('stop-opacity', opacity);
                grad.appendChild(stop);
            }
        }

        // ==========================================
        // 5. עדכון ממשק המשתמש בזמן אמת ובסימולציה
        // ==========================================
        const phaseTitle = document.getElementById('phase-section-title');
        const orbitTitle = document.getElementById('orbit-section-title');
        const compassTitle = document.getElementById('compass-section-title');
        const arcTitle = document.getElementById('arc-section-title');

        function getActiveDate() {
            if (!isSimMode) return new Date();
            return createIsraelDate(simDayOffset, simMinutesOfDay);
        }

        function updateUI() {
            const now = new Date();
            const activeDate = getActiveDate();
            const city = CITIES[currentCityKey] || CITIES.tel_aviv;

            // 1. עדכון כותרת עליונה (תמיד מציגה זמן אמת בישראל)
            document.getElementById('gregorian-date').textContent = formatGregorianIsrael(now);
            document.getElementById('hebrew-date').textContent = formatHebrewDateIsrael(now);
            document.getElementById('israel-clock').textContent = formatTimeIsrael(now, true);

            // עדכון תאריך ושעה באזור הסימולציה
            document.getElementById('sim-active-greg').textContent = formatGregorianIsrael(activeDate);
            document.getElementById('sim-active-heb').textContent = formatHebrewDateIsrael(activeDate);
            document.getElementById('sim-active-clock').textContent = formatTimeIsrael(activeDate, false);

            // 2. חישוב מופע הירח ומיקומו
            const phaseData = getMoonPhaseData(activeDate);
            const moonPos = getMoonPosition(activeDate, city.lat, city.lon);
            const isVisible = moonPos.altitude >= HORIZON_ALT_DEG;

            // עדכון איור מופע הירח הראשי והירח שעל קשת המסלול
            const moonLitPath = document.getElementById('moon-lit-path');
            if (moonLitPath) {
                moonLitPath.setAttribute('d', buildMoonLitPath(phaseData.phase, 100, 100, 90));
            }
            const arcMoonLitPath = document.getElementById('arc-moon-lit-path');
            if (arcMoonLitPath) {
                arcMoonLitPath.setAttribute('d', buildMoonLitPath(phaseData.phase, 0, 0, 11));
            }

            // שם מופע (מולד ירח / ירח מלא בלבד) ומגמת ההארה
            const phaseNameEl = document.getElementById('phase-name');
            if (phaseNameEl) {
                if (phaseData.phaseName) {
                    phaseNameEl.textContent = phaseData.phaseName;
                    phaseNameEl.classList.remove('hidden');
                } else {
                    phaseNameEl.textContent = '';
                    phaseNameEl.classList.add('hidden');
                }
            }

            const trendBadge = document.getElementById('phase-trend-badge');
            if (trendBadge) {
                if (phaseData.isWaxing) {
                    trendBadge.textContent = 'הולך וגדל לקראת ירח מלא';
                    trendBadge.className = 'inline-flex items-center px-3 py-1 rounded-full text-xs font-semibold border bg-amber-400/15 border-amber-300/35 text-amber-200';
                } else {
                    trendBadge.textContent = 'הולך וקטן לקראת מולד ירח חדש';
                    trendBadge.className = 'inline-flex items-center px-3 py-1 rounded-full text-xs font-semibold border bg-sky-400/15 border-sky-300/35 text-sky-200';
                }
            }

            document.getElementById('illumination-pct').textContent = `${Math.round(phaseData.illumination * 100)}%`;
            document.getElementById('moon-age').textContent = `${phaseData.age.toFixed(1)} ימים`;

            // 3. עדכון איור מבט העל
            updateOrbitDiagram(phaseData.elongDeg);

            // 4. חישוב מסלול קרוב ומועדי ירח מלא/חדש (עם מטמון לביצועים חלקים)
            const heavyKey = `${currentCityKey}_${isSimMode ? 'sim' : 'live'}_${Math.floor(activeDate.getTime() / (5 * 60000))}_${isVisible ? 'up' : 'dn'}`;
            if (heavyKey !== lastHeavyCalcKey || !cachedTrack) {
                cachedTrack = findUpcomingLunarTrack(activeDate, city.lat, city.lon);
                lastHeavyCalcKey = heavyKey;
            }
            const track = cachedTrack;

            const phaseEventsKey = `${Math.floor(now.getTime() / (15 * 60000))}`;
            if (phaseEventsKey !== lastPhaseEventsKey || !cachedNextFull || !cachedNextNew) {
                cachedNextFull = findNextLunarPhase(now, 180);
                cachedNextNew = findNextLunarPhase(now, 0);
                lastPhaseEventsKey = phaseEventsKey;
            }

            // 5. כותרות דינמיות לשושנת הרוחות ולקשת המסלול
            if (compassTitle) {
                if (isSimMode) {
                    compassTitle.textContent = isVisible
                        ? 'היכן אראה את הירח במועד שנבחר?'
                        : 'לא ניתן לראות את הירח במועד שנבחר';
                } else {
                    compassTitle.textContent = isVisible
                        ? 'היכן אראה את הירח כעת?'
                        : 'לא ניתן לראות את הירח כעת';
                }
            }

            if (arcTitle) {
                if (isSimMode) {
                    arcTitle.textContent = 'מסלול הירח במועד שנבחר';
                } else {
                    arcTitle.textContent = isVisible
                        ? 'מסלול הירח כעת, ממזרח למערב'
                        : 'מתי ניתן יהיה לראות את הירח? (לא ניתן לראות אותו כרגע)';
                }
            }

            // 6. עדכון שושנת הרוחות ותיבות המידע
            const visibleBox = document.getElementById('visible-info-box');
            const hiddenBox = document.getElementById('hidden-info-box');
            const compassPointer = document.getElementById('compass-pointer');
            const compassVisualWrap = document.getElementById('compass-visual-wrap');

            if (compassVisualWrap) {
                compassVisualWrap.style.opacity = isVisible ? '1' : '0.48';
            }

            if (isVisible) {
                visibleBox.classList.remove('hidden');
                hiddenBox.classList.add('hidden');

                document.getElementById('compass-direction-text').textContent = getCompassDirectionHebrew(moonPos.azimuth);
                document.getElementById('compass-instruction').textContent = getMoonDirectionInstruction(moonPos.azimuth, moonPos.altitude);
                document.getElementById('azimuth-value').textContent = `${Math.round(moonPos.azimuth)}°`;
                document.getElementById('altitude-value').textContent = `${Math.round(moonPos.altitude)}°`;

                if (compassPointer) {
                    compassPointer.setAttribute('transform', `rotate(${moonPos.azimuth.toFixed(1)} 120 120)`);
                    compassPointer.style.opacity = '1';
                }
            } else {
                visibleBox.classList.add('hidden');
                hiddenBox.classList.remove('hidden');

                if (track && track.rise) {
                    const riseTag = getRelativeDayTag(track.rise.time, activeDate);
                    document.getElementById('next-rise-inline').textContent = `${formatTimeIsrael(track.rise.time)}${riseTag}`;
                    document.getElementById('next-rise-dir-inline').textContent = getCompassDirectionHebrew(track.rise.azimuth);
                    document.getElementById('hidden-rise-az').textContent = `${Math.round(track.rise.azimuth)}°`;

                    if (compassPointer) {
                        compassPointer.setAttribute('transform', `rotate(${track.rise.azimuth.toFixed(1)} 120 120)`);
                        compassPointer.style.opacity = '0.45';
                    }
                } else {
                    document.getElementById('next-rise-inline').textContent = '--:--';
                    document.getElementById('next-rise-dir-inline').textContent = '--';
                    document.getElementById('hidden-rise-az').textContent = '--°';
                    if (compassPointer) {
                        compassPointer.style.opacity = '0.25';
                    }
                }

                document.getElementById('hidden-alt-value').textContent = `${Math.round(moonPos.altitude)}°`;
            }

            // עדכון קשת "מסלול הירח"
            if (track) {
                updateArcDayNightGradient(track, city.lat, city.lon);

                if (track.rise) {
                    const riseTag = getRelativeDayTag(track.rise.time, activeDate);
                    const riseTimeStr = `${formatTimeIsrael(track.rise.time)}${riseTag}`;
                    const riseAzStr = `אזימוט ${Math.round(track.rise.azimuth)}°`;
                    document.getElementById('arc-rise-time').textContent = riseTimeStr;
                    document.getElementById('arc-rise-dir').textContent = riseAzStr;
                    document.getElementById('mob-rise-time').textContent = riseTimeStr;
                    document.getElementById('mob-rise-dir').textContent = riseAzStr;
                } else {
                    document.getElementById('arc-rise-time').textContent = '--:--';
                    document.getElementById('arc-rise-dir').textContent = '--';
                    document.getElementById('mob-rise-time').textContent = '--:--';
                    document.getElementById('mob-rise-dir').textContent = '--';
                }

                if (track.transit) {
                    const transitTag = getRelativeDayTag(track.transit.time, activeDate);
                    const transitTimeStr = `${formatTimeIsrael(track.transit.time)}${transitTag}`;
                    const transitMetaStr = `גובה ${Math.round(track.transit.altitude)}°`;
                    document.getElementById('arc-transit-time').textContent = transitTimeStr;
                    document.getElementById('arc-transit-meta').textContent = transitMetaStr;
                    document.getElementById('mob-transit-time').textContent = transitTimeStr;
                    document.getElementById('mob-transit-meta').textContent = transitMetaStr;
                } else {
                    document.getElementById('arc-transit-time').textContent = '--:--';
                    document.getElementById('arc-transit-meta').textContent = 'גובה --°';
                    document.getElementById('mob-transit-time').textContent = '--:--';
                    document.getElementById('mob-transit-meta').textContent = 'גובה --°';
                }

                if (track.set) {
                    const setTag = getRelativeDayTag(track.set.time, activeDate);
                    const setTimeStr = `${formatTimeIsrael(track.set.time)}${setTag}`;
                    const setAzStr = `אזימוט ${Math.round(track.set.azimuth)}°`;
                    document.getElementById('arc-set-time').textContent = setTimeStr;
                    document.getElementById('arc-set-dir').textContent = setAzStr;
                    document.getElementById('mob-set-time').textContent = setTimeStr;
                    document.getElementById('mob-set-dir').textContent = setAzStr;
                } else {
                    document.getElementById('arc-set-time').textContent = '--:--';
                    document.getElementById('arc-set-dir').textContent = '--';
                    document.getElementById('mob-set-time').textContent = '--:--';
                    document.getElementById('mob-set-dir').textContent = '--';
                }

                // מיקום הירח הנוכחי על קשת ה-Bézier הריבועית (P0=690,230; P1=400,-20; P2=110,230)
                const arcMoonEl = document.getElementById('arc-current-moon');
                const arcMoonLabelEl = document.getElementById('arc-current-moon-label');
                const arcBelowEl = document.getElementById('arc-below-horizon');
                const arcBelowTextEl = document.getElementById('arc-below-horizon-text');

                if (arcMoonLabelEl) {
                    arcMoonLabelEl.textContent = isSimMode ? formatTimeIsrael(activeDate, false) : 'כעת';
                }
                if (arcBelowTextEl) {
                    arcBelowTextEl.textContent = isSimMode
                        ? 'הירח נמצא מתחת לקו האופק'
                        : 'הירח נמצא כעת מתחת לקו האופק';
                }

                if (isVisible && track.rise && track.set) {
                    const totalSpan = track.set.time.getTime() - track.rise.time.getTime();
                    const elapsed = activeDate.getTime() - track.rise.time.getTime();
                    const t = totalSpan > 0 ? Math.max(0, Math.min(1, elapsed / totalSpan)) : 0.5;
                    const omt = 1 - t;
                    const bx = omt * omt * 690 + 2 * omt * t * 400 + t * t * 110;
                    const by = omt * omt * 230 + 2 * omt * t * (-20) + t * t * 230;

                    arcMoonEl.setAttribute('transform', `translate(${bx.toFixed(1)}, ${by.toFixed(1)})`);
                    arcMoonEl.style.display = 'block';
                    arcBelowEl.style.display = 'none';
                } else {
                    arcMoonEl.style.display = 'none';
                    arcBelowEl.style.display = 'block';
                }
            }

            // עדכון מועדי הירח המלא הבא והירח החדש הבא
            if (cachedNextFull) {
                document.getElementById('next-full-greg').textContent =
                    `${formatGregorianIsrael(cachedNextFull)} • ${formatTimeIsrael(cachedNextFull)}`;
                document.getElementById('next-full-heb').textContent = formatHebrewDateIsrael(cachedNextFull);
                document.getElementById('next-full-countdown').textContent = formatCountdownDays(cachedNextFull, now);
            }
            if (cachedNextNew) {
                document.getElementById('next-new-greg').textContent =
                    `${formatGregorianIsrael(cachedNextNew)} • ${formatTimeIsrael(cachedNextNew)}`;
                document.getElementById('next-new-heb').textContent = formatHebrewDateIsrael(cachedNextNew);
                document.getElementById('next-new-countdown').textContent = formatCountdownDays(cachedNextNew, now);
            }
        }

        // ==========================================
        // 6. בקרת סימולציה, סמנים ומלבן מרחף
        // ==========================================
        const citySelect = document.getElementById('city-select');
        const toggleSimBtn = document.getElementById('toggle-sim-btn');
        const toggleSimBtnText = document.getElementById('toggle-sim-btn-text');
        const simPanel = document.getElementById('sim-panel');
        const resetSimBtn = document.getElementById('reset-sim-btn');
        const simTimeSlider = document.getElementById('sim-time-slider');
        const simDaySlider = document.getElementById('sim-day-slider');
        const simTimeLabel = document.getElementById('sim-time-label');
        const simDayLabel = document.getElementById('sim-day-offset-label');
        const simStatusBadge = document.getElementById('sim-status-badge');
        const simHeaderRow = document.getElementById('sim-header-row');
        const simDatetimeBox = document.getElementById('sim-datetime-box');
        const simActiveControls = document.getElementById('sim-active-controls');
        const simSection = document.getElementById('sim-section');
        const simMinimizeBtn = document.getElementById('sim-minimize-btn');
        const simMinimizeText = document.getElementById('sim-minimize-text');

        function updateSimSliderLabels() {
            const h = String(Math.floor(simMinutesOfDay / 60)).padStart(2, '0');
            const m = String(simMinutesOfDay % 60).padStart(2, '0');
            if (simTimeLabel) simTimeLabel.textContent = `${h}:${m}`;

            if (simDayLabel) {
                if (simDayOffset === 0) simDayLabel.textContent = 'היום';
                else if (simDayOffset === 1) simDayLabel.textContent = 'מחר';
                else if (simDayOffset === -1) simDayLabel.textContent = 'אתמול';
                else if (simDayOffset > 1) simDayLabel.textContent = `בעוד ${simDayOffset} ימים`;
                else simDayLabel.textContent = `לפני ${Math.abs(simDayOffset)} ימים`;
            }
        }

        function syncSlidersToNow() {
            const p = getIsraelParts(new Date());
            simDayOffset = 0;
            simMinutesOfDay = Math.min(1435, Math.round((p.hour * 60 + p.minute) / 5) * 5);
            if (simDaySlider) simDaySlider.value = String(simDayOffset);
            if (simTimeSlider) simTimeSlider.value = String(simMinutesOfDay);
            updateSimSliderLabels();
        }

        function setSimMinimized(minimized) {
            isSimMinimized = minimized;
            if (simSection) {
                simSection.classList.toggle('sim-minimized', minimized);
            }
            if (simMinimizeText) {
                simMinimizeText.textContent = minimized ? 'הרחב סמנים' : 'מזער';
            }
        }

        function setSimMode(active) {
            isSimMode = active;
            document.body.classList.toggle('sim-mode-active', active);
            if (simPanel) simPanel.classList.toggle('hidden', !active);

            if (active) {
                syncSlidersToNow();
                if (simHeaderRow) simHeaderRow.className = 'flex flex-wrap items-start justify-between gap-2.5';
                if (simDatetimeBox) {
                    simDatetimeBox.classList.remove('hidden');
                    simDatetimeBox.classList.add('flex');
                }
                if (simActiveControls) {
                    simActiveControls.classList.remove('hidden');
                    simActiveControls.classList.add('flex');
                }
                toggleSimBtnText.textContent = 'כיבוי סימולציה';
                simStatusBadge.textContent = 'מצב סימולציה פעיל';
                simStatusBadge.className = 'px-2.5 py-1 rounded-full text-xs font-semibold border bg-purple-500/25 border-purple-300/50 text-purple-100 shrink-0';
                setSimMinimized(false);
                if (phaseTitle) phaseTitle.textContent = 'מופע הירח במועד שנבחר';
                if (orbitTitle) orbitTitle.textContent = 'מדוע זה מופע הירח במועד שנבחר?';
                if (arcTitle) arcTitle.textContent = 'מסלול הירח במועד שנבחר';
            } else {
                if (simHeaderRow) simHeaderRow.className = 'flex flex-wrap items-center justify-center gap-2.5';
                if (simDatetimeBox) {
                    simDatetimeBox.classList.add('hidden');
                    simDatetimeBox.classList.remove('flex');
                }
                if (simActiveControls) {
                    simActiveControls.classList.add('hidden');
                    simActiveControls.classList.remove('flex');
                }
                toggleSimBtnText.textContent = 'סימולציה: אני רוצה לראות את הירח במועד אחר';
                setSimMinimized(false);
                if (phaseTitle) phaseTitle.textContent = 'מופע הירח כעת';
                if (orbitTitle) orbitTitle.textContent = 'מדוע זה מופע הירח כעת?';
            }

            lastHeavyCalcKey = '';
            updateUI();
        }

        if (citySelect) {
            citySelect.addEventListener('change', (e) => {
                currentCityKey = e.target.value;
                lastHeavyCalcKey = '';
                updateUI();
            });
        }

        if (toggleSimBtn) {
            toggleSimBtn.addEventListener('click', () => setSimMode(!isSimMode));
        }

        if (simMinimizeBtn) {
            simMinimizeBtn.addEventListener('click', () => setSimMinimized(!isSimMinimized));
        }

        if (resetSimBtn) {
            resetSimBtn.addEventListener('click', () => {
                syncSlidersToNow();
                lastHeavyCalcKey = '';
                updateUI();
            });
        }

        if (simTimeSlider) {
            simTimeSlider.addEventListener('input', (e) => {
                simMinutesOfDay = parseInt(e.target.value, 10) || 0;
                updateSimSliderLabels();
                updateUI();
            });
        }

        if (simDaySlider) {
            simDaySlider.addEventListener('input', (e) => {
                simDayOffset = parseInt(e.target.value, 10) || 0;
                updateSimSliderLabels();
                lastHeavyCalcKey = '';
                updateUI();
            });
        }

        // ==========================================
        // 7. מצפן חי מבוסס חיישני טלפון נייד
        // ==========================================
        const compassDialEl = document.getElementById('compass-dial');
        const compassLubberEl = document.getElementById('compass-lubber-mark');
        const toggleLiveCompassBtn = document.getElementById('toggle-live-compass-btn');
        const liveCompassBtnText = document.getElementById('live-compass-btn-text');
        const liveCompassStatus = document.getElementById('live-compass-status');

        const cardinalAnchors = [
            { id: 'cardinal-n', x: 120, y: 35 },
            { id: 'cardinal-s', x: 120, y: 205 },
            { id: 'cardinal-e', x: 204, y: 120 },
            { id: 'cardinal-w', x: 36, y: 120 }
        ];

        /** חילוץ זווית ראש הטלפון מצפון (0-360°) ב-iOS וב-Android */
        function extractCompassHeading(event) {
            if (typeof event.webkitCompassHeading === 'number' && !isNaN(event.webkitCompassHeading)) {
                return (event.webkitCompassHeading + 360) % 360;
            }
            if (typeof event.alpha === 'number' && !isNaN(event.alpha)) {
                // פיצוי סיבוב מסך אם קיים
                const screenAngle = (window.screen && window.screen.orientation && typeof window.screen.orientation.angle === 'number')
                    ? window.screen.orientation.angle
                    : (typeof window.orientation === 'number' ? window.orientation : 0);
                return (360 - event.alpha + screenAngle + 360) % 360;
            }
            return null;
        }

        /** סיבוב חוגת שושנת הרוחות תוך שמירה על אותיות הכיוונים וציוני המעלות ישרים וקריאים */
        function applyDialRotation(angleDeg, smooth) {
            if (!compassDialEl) return;
            compassDialEl.style.transition = smooth ? 'transform 0.45s ease-out' : 'transform 0.08s linear';
            compassDialEl.setAttribute('transform', `rotate(${angleDeg.toFixed(1)} 120 120)`);

            const counterAngle = (-angleDeg).toFixed(1);
            cardinalAnchors.forEach(({ id, x, y }) => {
                const el = document.getElementById(id);
                if (el) el.setAttribute('transform', `rotate(${counterAngle} ${x} ${y})`);
            });

            const degLabels = document.querySelectorAll('.compass-deg-label');
            degLabels.forEach((el) => {
                const cx = el.getAttribute('data-cx');
                const cy = el.getAttribute('data-cy');
                el.setAttribute('transform', `rotate(${counterAngle} ${cx} ${cy})`);
            });
        }

        function setLiveCompassUIActive() {
            isLiveCompassActive = true;
            if (compassLubberEl) compassLubberEl.style.display = 'block';
            if (liveCompassBtnText) liveCompassBtnText.textContent = 'כבה מצפן חי';
            if (toggleLiveCompassBtn) {
                toggleLiveCompassBtn.className = 'inline-flex items-center gap-2 px-3.5 py-2 rounded-xl text-xs font-semibold bg-emerald-500/20 hover:bg-emerald-500/30 border border-emerald-400/50 text-emerald-100 transition cursor-pointer';
            }
        }

        function handleDeviceOrientation(event) {
            const heading = extractCompassHeading(event);
            if (heading === null) return;

            if (!isLiveCompassActive) {
                setLiveCompassUIActive();
            }
            if (liveCompassFallbackTimer) {
                clearTimeout(liveCompassFallbackTimer);
                liveCompassFallbackTimer = null;
            }

            liveCompassEventCount++;
            liveCompassHeading = heading;

            // חישוב הזווית הקצרה ביותר למניעת קפיצה של 360° במעבר על הצפון
            const targetDialAngle = -heading;
            const delta = ((targetDialAngle - dialContinuousAngle + 540) % 360) - 180;
            dialContinuousAngle += delta;

            applyDialRotation(dialContinuousAngle, false);

            if (liveCompassStatus) {
                const hRounded = Math.round(heading);
                liveCompassStatus.textContent = `מצפן חי פעיל • ראש הטלפון פונה ל-${getCompassDirectionHebrew(hRounded)} (${hRounded}°)`;
                liveCompassStatus.className = 'text-[11px] text-emerald-300 text-center min-h-[16px]';
            }
        }

        function stopLiveCompass(customMsg) {
            isLiveCompassActive = false;
            if (liveCompassFallbackTimer) {
                clearTimeout(liveCompassFallbackTimer);
                liveCompassFallbackTimer = null;
            }
            if (liveCompassHandler && liveCompassEventName) {
                window.removeEventListener(liveCompassEventName, liveCompassHandler, true);
                liveCompassHandler = null;
                liveCompassEventName = null;
            }
            dialContinuousAngle = 0;
            liveCompassHeading = null;
            applyDialRotation(0, true);

            if (compassLubberEl) compassLubberEl.style.display = 'none';
            if (liveCompassBtnText) liveCompassBtnText.textContent = 'הפעל מצפן חי (טלפון)';
            if (toggleLiveCompassBtn) {
                toggleLiveCompassBtn.className = 'inline-flex items-center gap-2 px-3.5 py-2 rounded-xl text-xs font-semibold bg-slate-800/90 hover:bg-slate-700/90 border border-sky-400/40 text-sky-100 transition cursor-pointer';
            }
            if (liveCompassStatus) {
                liveCompassStatus.textContent = customMsg || '';
                liveCompassStatus.className = customMsg
                    ? 'text-[11px] text-amber-200/90 text-center min-h-[16px]'
                    : 'text-[11px] text-slate-400 text-center min-h-[16px]';
            }
        }

        async function startLiveCompass(silentAuto = false) {
            if (typeof window.DeviceOrientationEvent === 'undefined') {
                if (!silentAuto) {
                    stopLiveCompass('חיישן מצפן אינו זמין בדפדפן או במכשיר זה.');
                }
                return;
            }

            // בקשת הרשאה נדרשת ב-iOS 13+ (רק בלחיצה יזומה של המשתמש)
            if (typeof window.DeviceOrientationEvent.requestPermission === 'function') {
                if (silentAuto) return;
                try {
                    const permission = await window.DeviceOrientationEvent.requestPermission();
                    if (permission !== 'granted') {
                        stopLiveCompass('לא ניתנה הרשאה לגישה לחיישני הכיוון של הטלפון.');
                        return;
                    }
                } catch (err) {
                    stopLiveCompass('לא ניתן היה לבקש הרשאה לחיישני המצפן (נדרש חיבור HTTPS).');
                    return;
                }
            }

            liveCompassEventCount = 0;
            dialContinuousAngle = 0;

            if (!silentAuto) {
                setLiveCompassUIActive();
                if (liveCompassStatus) {
                    liveCompassStatus.textContent = 'ממתין לנתוני מצפן... החזק את הטלפון שטוח וסובב אותו.';
                    liveCompassStatus.className = 'text-[11px] text-sky-200 text-center min-h-[16px]';
                }
            }

            liveCompassEventName = ('ondeviceorientationabsolute' in window)
                ? 'deviceorientationabsolute'
                : 'deviceorientation';
            liveCompassHandler = handleDeviceOrientation;
            window.addEventListener(liveCompassEventName, liveCompassHandler, true);

            // בדיקה אם לא התקבלו נתונים מהחיישן (במצב אוטומטי מכבה בשקט ללא הודעת שגיאה)
            liveCompassFallbackTimer = setTimeout(() => {
                if (liveCompassEventCount === 0) {
                    stopLiveCompass(silentAuto ? '' : 'לא זוהו נתוני מצפן במכשיר זה (המצפן החי פועל בטלפון נייד תחת HTTPS).');
                }
            }, silentAuto ? 2500 : 2200);
        }

        if (toggleLiveCompassBtn) {
            toggleLiveCompassBtn.addEventListener('click', () => {
                if (isLiveCompassActive) {
                    stopLiveCompass('');
                } else {
                    startLiveCompass(false);
                }
            });
        }

        // ==========================================
        // 8. כלי זמני לתצוגה מקדימה של טלפון נייד
        // ==========================================
        const openMobileBtn = document.getElementById('open-mobile-preview-btn');
        const closeMobileBtn = document.getElementById('close-mobile-preview-btn');
        const mobileModal = document.getElementById('mobile-preview-modal');
        const mobileShell = document.getElementById('mobile-device-shell');
        const mobileFrame = document.getElementById('mobile-preview-frame');
        const phoneSizeBtns = document.querySelectorAll('.phone-size-btn');

        function buildMobilePreviewHtml() {
            const clone = document.documentElement.cloneNode(true);
            // הסרת כפתור ומודל התצוגה המקדימה מתוך ה-iframe
            const previewUi = clone.querySelector('#mobile-preview-ui');
            if (previewUi) previewUi.remove();

            // איפוס מצב סימולציה ואלמנטים דינמיים לפני טעינה מחדש
            const clonedBody = clone.querySelector('body');
            if (clonedBody) clonedBody.classList.remove('sim-mode-active');

            const clonedStars = clone.querySelector('#stars-container');
            if (clonedStars) clonedStars.innerHTML = '';

            const clonedTicks = clone.querySelector('#compass-ticks');
            if (clonedTicks) clonedTicks.innerHTML = '';

            return '<!DOCTYPE html>\n' + clone.outerHTML;
        }

        function openMobilePreview() {
            if (!mobileModal || !mobileFrame) return;
            mobileFrame.srcdoc = buildMobilePreviewHtml();
            mobileModal.classList.remove('hidden');
            document.body.style.overflow = 'hidden';
        }

        function closeMobilePreview() {
            if (!mobileModal) return;
            mobileModal.classList.add('hidden');
            document.body.style.overflow = '';
            if (mobileFrame) mobileFrame.srcdoc = '';
        }

        if (openMobileBtn) {
            openMobileBtn.addEventListener('click', openMobilePreview);
        }

        if (closeMobileBtn) {
            closeMobileBtn.addEventListener('click', closeMobilePreview);
        }

        if (mobileModal) {
            mobileModal.addEventListener('click', (e) => {
                if (e.target === mobileModal) closeMobilePreview();
            });
        }

        phoneSizeBtns.forEach((btn) => {
            btn.addEventListener('click', () => {
                const w = parseInt(btn.getAttribute('data-phone-width'), 10) || 390;
                if (mobileShell) {
                    mobileShell.style.width = `${w + 20}px`;
                }
                phoneSizeBtns.forEach((b) => {
                    b.className = 'phone-size-btn px-2.5 py-1 rounded-lg text-xs font-medium text-slate-300 hover:text-white transition cursor-pointer';
                });
                btn.className = 'phone-size-btn px-2.5 py-1 rounded-lg text-xs font-semibold bg-sky-500/25 text-sky-200 border border-sky-400/40 transition cursor-pointer';
            });
        });

        document.addEventListener('keydown', (e) => {
            if (e.key === 'Escape' && mobileModal && !mobileModal.classList.contains('hidden')) {
                closeMobilePreview();
            }
        });

        // ==========================================
        // 9. אתחול ראשוני ולולאת עדכון חיה
        // ==========================================
        initStars();
        initCompassTicks();
        updateUI();
        // הפעלה אוטומטית ושקטה של המצפן במכשירים שאינם דורשים אישור (כגון אנדרואיד)
        startLiveCompass(true);

        // עדכון השעון והמיקום מדי שנייה
        setInterval(updateUI, 1000);
    })();
    </script>
</body>
</html>
