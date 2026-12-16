<!DOCTYPE html>
<html lang="ja">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>1/8192</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Cinzel:wght@600;800&family=Inter:wght@400;600;700&family=Noto+Serif+JP:wght@500;700;900&display=swap" rel="stylesheet">
    <style>
        :root {
            --blue-glow: #00d2ff;
            --green-glow: #00ff9d;
            --gold-glow: #fbbf24;
        }

        body {
            font-family: 'Noto Serif JP', 'Inter', serif;
            background-color: #03050a;
            color: #e2e8f0;
            overflow-x: hidden;
            user-select: none;
            -webkit-tap-highlight-color: transparent;
        }

        .font-cinzel {
            font-family: 'Cinzel', serif;
        }

        .font-ui {
            font-family: 'Inter', sans-serif;
        }

        .bg-abyss {
            background: radial-gradient(circle at 50% 42%, #0c1428 0%, #050812 58%, #020307 100%);
            transition: background 1.2s ease;
        }

        /* 階層に応じた空間変化（昇天演出） */
        .aurora-layer {
            position: fixed;
            inset: 0;
            pointer-events: none;
            z-index: 0;
            opacity: 0;
            transition: opacity 1.1s ease, background 1.1s ease, transform 1.4s ease;
        }

        /* 第5〜8門：星雲の回廊 */
        body.realm-nebula .bg-abyss,
        body.realm-nebula {
            background: radial-gradient(circle at 50% 40%, #1c1038 0%, #0b071c 56%, #04020a 100%);
        }
        body.realm-nebula .aurora-layer {
            opacity: 0.75;
            background:
                radial-gradient(ellipse at 25% 30%, rgba(168, 85, 247, 0.22) 0%, transparent 55%),
                radial-gradient(ellipse at 75% 65%, rgba(56, 189, 248, 0.18) 0%, transparent 55%),
                radial-gradient(circle at 50% 45%, rgba(251, 191, 36, 0.1) 0%, transparent 60%);
        }
        body.realm-nebula .mandala-outer {
            color: rgba(192, 132, 252, 0.65);
        }
        body.realm-nebula .mandala-inner {
            color: rgba(251, 191, 36, 0.55);
        }

        /* 第9〜13門：天蓋の神域 */
        body.realm-sanctuary .bg-abyss,
        body.realm-sanctuary {
            background: radial-gradient(circle at 50% 35%, #2d210a 0%, #140d05 55%, #060402 100%);
        }
        body.realm-sanctuary .aurora-layer {
            opacity: 1;
            background:
                radial-gradient(circle at 50% 38%, rgba(253, 224, 71, 0.28) 0%, rgba(245, 158, 11, 0.12) 38%, transparent 70%),
                conic-gradient(from 0deg at 50% 38%, transparent 0deg, rgba(254, 240, 138, 0.12) 25deg, transparent 50deg, rgba(253, 186, 116, 0.1) 110deg, transparent 150deg, rgba(254, 240, 138, 0.12) 220deg, transparent 270deg, rgba(253, 186, 116, 0.1) 320deg, transparent 360deg);
        }
        body.realm-sanctuary .mandala-outer {
            color: rgba(253, 224, 71, 0.8);
            filter: drop-shadow(0 0 14px rgba(251, 191, 36, 0.35));
        }
        body.realm-sanctuary .mandala-inner {
            color: rgba(255, 255, 255, 0.7);
            filter: drop-shadow(0 0 12px rgba(253, 224, 71, 0.45));
        }

        @keyframes spinSlow {
            from { transform: translate(-50%, -50%) rotate(0deg); }
            to { transform: translate(-50%, -50%) rotate(360deg); }
        }
        @keyframes spinReverse {
            from { transform: translate(-50%, -50%) rotate(360deg); }
            to { transform: translate(-50%, -50%) rotate(0deg); }
        }
        @keyframes emblemSpinSlow {
            from { transform: rotate(0deg); }
            to { transform: rotate(360deg); }
        }
        @keyframes emblemSpinReverse {
            from { transform: rotate(360deg); }
            to { transform: rotate(0deg); }
        }
        @keyframes mysticPulse {
            0%, 100% { opacity: 0.65; filter: drop-shadow(0 0 8px currentColor); }
            50% { opacity: 1; filter: drop-shadow(0 0 18px currentColor); }
        }

        .emblem-ring-cw {
            transform-origin: center;
            animation: emblemSpinSlow 28s linear infinite;
        }
        .emblem-ring-ccw {
            transform-origin: center;
            animation: emblemSpinReverse 20s linear infinite;
        }
        .emblem-core-glow {
            animation: mysticPulse 3.6s ease-in-out infinite;
        }

        .mandala-outer {
            animation: spinSlow 95s linear infinite;
            transition: animation-duration 0.6s ease;
        }
        .mandala-inner {
            animation: spinReverse 65s linear infinite;
            transition: animation-duration 0.6s ease;
        }

        body.tension-mid .mandala-outer { animation-duration: 38s; }
        body.tension-mid .mandala-inner { animation-duration: 24s; }
        body.tension-high .mandala-outer { animation-duration: 14s; }
        body.tension-high .mandala-inner { animation-duration: 9s; }

        @keyframes rainbowFrame {
            0%   { box-shadow: inset 0 0 28px rgba(0, 210, 255, 0.55); }
            25%  { box-shadow: inset 0 0 32px rgba(0, 255, 157, 0.6); }
            50%  { box-shadow: inset 0 0 36px rgba(251, 191, 36, 0.65); }
            75%  { box-shadow: inset 0 0 36px rgba(244, 63, 94, 0.65); }
            100% { box-shadow: inset 0 0 28px rgba(168, 85, 247, 0.65); }
        }
        body.fever-tier-1 { box-shadow: inset 0 0 26px rgba(0, 210, 255, 0.35); }
        body.fever-tier-2 { box-shadow: inset 0 0 38px rgba(251, 191, 36, 0.45); }
        body.fever-tier-3 { animation: rainbowFrame 1.6s linear infinite; }

        .gate-container {
            perspective: 1200px;
        }

        .gate-frame {
            position: relative;
            transition: transform 0.32s cubic-bezier(0.22, 1, 0.36, 1), box-shadow 0.32s ease, border-color 0.32s ease;
            transform-style: preserve-3d;
        }

        .gate-frame:hover:not(.disabled) {
            transform: translateY(-6px) scale(1.02);
        }

        .gate-frame:active:not(.disabled) {
            transform: translateY(-1px) scale(0.985);
        }

        .gate-blue {
            background: linear-gradient(180deg, rgba(6, 26, 48, 0.92) 0%, rgba(3, 12, 24, 0.98) 100%);
            border: 1.5px solid rgba(0, 210, 255, 0.35);
            box-shadow: 0 12px 35px -8px rgba(0, 0, 0, 0.85), inset 0 0 24px rgba(0, 210, 255, 0.14);
        }
        .gate-blue:hover:not(.disabled) {
            border-color: rgba(0, 210, 255, 0.85);
            box-shadow: 0 16px 45px -6px rgba(0, 210, 255, 0.35), inset 0 0 35px rgba(0, 210, 255, 0.25);
        }

        .gate-green {
            background: linear-gradient(180deg, rgba(5, 34, 28, 0.92) 0%, rgba(2, 16, 13, 0.98) 100%);
            border: 1.5px solid rgba(0, 255, 157, 0.35);
            box-shadow: 0 12px 35px -8px rgba(0, 0, 0, 0.85), inset 0 0 24px rgba(0, 255, 157, 0.14);
        }
        .gate-green:hover:not(.disabled) {
            border-color: rgba(0, 255, 157, 0.85);
            box-shadow: 0 16px 45px -6px rgba(0, 255, 157, 0.35), inset 0 0 35px rgba(0, 255, 157, 0.25);
        }

        .door-leaf-left {
            transform-origin: left center;
            transition: transform 0.35s cubic-bezier(0.25, 1, 0.5, 1);
        }
        .door-leaf-right {
            transform-origin: right center;
            transition: transform 0.35s cubic-bezier(0.25, 1, 0.5, 1);
        }

        .gate-open .door-leaf-left {
            transform: rotateY(-78deg);
        }
        .gate-open .door-leaf-right {
            transform: rotateY(78deg);
        }
        .gate-open .gate-emblem {
            opacity: 0;
            transform: scale(0.85);
        }

        .gate-inner-light {
            opacity: 0;
            transition: opacity 0.25s ease;
        }
        .gate-open .gate-inner-light {
            opacity: 1;
        }

        @keyframes voidResetFade {
            0% { opacity: 1; filter: blur(0px); transform: scale(1); }
            45% { opacity: 0.38; filter: blur(3px); transform: scale(0.985); }
            100% { opacity: 1; filter: blur(0px); transform: scale(1); }
        }
        .void-reset-anim {
            animation: voidResetFade 0.42s cubic-bezier(0.22, 1, 0.36, 1);
        }

        .oracle-blessed {
            border-color: #fbbf24 !important;
            box-shadow: 0 0 34px rgba(251, 191, 36, 0.55), inset 0 0 26px rgba(251, 191, 36, 0.3) !important;
        }

        #particleCanvas, #burstCanvas {
            position: fixed;
            inset: 0;
            pointer-events: none;
        }
        #particleCanvas { z-index: 1; }
        #burstCanvas { z-index: 35; }
    </style>
</head>
<body class="bg-abyss min-h-screen flex flex-col justify-between relative selection:bg-cyan-500/30">

    <!-- 背景パーティクル＆突破バースト用キャンバス -->
    <canvas id="particleCanvas"></canvas>
    <canvas id="burstCanvas"></canvas>

    <!-- 昇天オーロラ＆後光レイヤー -->
    <div id="auroraLayer" class="aurora-layer"></div>

    <!-- 背景回転曼荼羅 -->
    <div id="mandalaWrapper" class="fixed inset-0 pointer-events-none overflow-hidden z-0 flex items-center justify-center opacity-20 transition-opacity duration-1000">
        <svg class="mandala-outer absolute top-1/2 left-1/2 w-[780px] h-[780px] md:w-[1040px] md:h-[1040px] text-cyan-400/50 transition-colors duration-1000" viewBox="0 0 400 400" fill="none" stroke="currentColor">
            <polygon points="200,12 388,200 200,388 12,200" stroke-width="0.6"/>
            <polygon points="67,67 333,67 333,333 67,333" stroke-width="0.6"/>
            <polygon points="200,26 350,113 350,287 200,374 50,287 50,113" stroke-width="0.5"/>
            <polygon points="200,374 350,287 350,113 200,26 50,113 50,287" stroke-width="0.5" transform="rotate(30 200 200)"/>
        </svg>
        <svg class="mandala-inner absolute top-1/2 left-1/2 w-[480px] h-[480px] md:w-[640px] md:h-[640px] text-emerald-400/45" viewBox="0 0 400 400" fill="none" stroke="currentColor">
            <circle cx="200" cy="200" r="158" stroke-width="0.7" stroke-dasharray="2 6"/>
            <circle cx="200" cy="200" r="108" stroke-width="0.8"/>
            <polygon points="200,42 336,278 64,278" stroke-width="0.6"/>
            <polygon points="200,358 336,122 64,122" stroke-width="0.6"/>
        </svg>
    </div>

    <!-- フラッシュ演出用オーバーレイ -->
    <div id="errorFlash" class="fixed inset-0 pointer-events-none z-40 opacity-0 transition-opacity duration-200 bg-indigo-950/60"></div>
    <div id="sakibareFlash" class="fixed inset-0 pointer-events-none z-40 opacity-0 transition-opacity duration-150 bg-gradient-to-tr from-rose-500/35 via-amber-300/25 to-cyan-400/35"></div>
    <div id="blackoutOverlay" class="fixed inset-0 pointer-events-none z-40 hidden bg-black/95"></div>

    <!-- ログイン・新規登録画面（認証モーダル） -->
    <section id="authScreen" class="hidden fixed inset-0 z-50 flex flex-col items-center justify-center px-4 bg-slate-950/95 backdrop-blur-lg transition-opacity duration-300">
        <div class="w-full max-w-sm rounded-3xl bg-slate-900/95 border border-cyan-500/40 p-6 shadow-[0_0_50px_rgba(0,210,255,0.2)] font-ui">
            <div class="flex items-center justify-between mb-4">
                <div class="flex items-center gap-2">
                    <span class="text-lg">🔮</span>
                    <span class="font-bold text-sm tracking-wider text-cyan-200">魂の刻印（ログイン）</span>
                </div>
                <button id="closeAuthBtn" type="button" class="text-slate-400 hover:text-white text-lg px-2 cursor-pointer">✕</button>
            </div>

            <!-- ログイン / 新規登録 タブ切替 -->
            <div class="grid grid-cols-2 gap-1.5 p-1 rounded-xl bg-slate-950/90 border border-slate-800 mb-4 text-xs">
                <button id="authTabLogin" type="button" class="py-2 rounded-lg bg-cyan-600/90 text-white font-bold cursor-pointer transition-all">
                    ログイン
                </button>
                <button id="authTabRegister" type="button" class="py-2 rounded-lg text-slate-400 hover:text-slate-200 font-semibold cursor-pointer transition-all">
                    新規刻印登録
                </button>
            </div>

            <form id="authForm" class="space-y-3.5">
                <div>
                    <label for="authUsernameInput" class="block text-[11px] text-slate-400 mb-1">挑戦者名（ユーザーID）</label>
                    <input id="authUsernameInput" type="text" maxlength="16" autocomplete="username" placeholder="例: 運命の旅人" class="w-full px-3.5 py-2.5 rounded-xl bg-slate-950 border border-slate-700/80 focus:border-cyan-400 focus:outline-none text-sm text-slate-100 placeholder-slate-600">
                </div>
                <div>
                    <label for="authPasswordInput" class="block text-[11px] text-slate-400 mb-1">合言葉（パスワード）</label>
                    <input id="authPasswordInput" type="password" maxlength="32" autocomplete="current-password" placeholder="4文字以上の合言葉" class="w-full px-3.5 py-2.5 rounded-xl bg-slate-950 border border-slate-700/80 focus:border-cyan-400 focus:outline-none text-sm text-slate-100 placeholder-slate-600">
                </div>

                <!-- エラー・完了メッセージ表示領域（alert不使用） -->
                <div id="authFeedbackMsg" class="hidden text-xs px-3 py-2 rounded-lg border"></div>

                <button id="authSubmitBtn" type="submit" class="w-full py-3 rounded-xl bg-gradient-to-r from-cyan-500 to-emerald-500 hover:from-cyan-400 hover:to-emerald-400 text-slate-950 font-extrabold text-sm tracking-wider cursor-pointer transition-all shadow-lg">
                    この魂でログイン
                </button>
            </form>

            <div class="mt-4 pt-3 border-t border-slate-800/80 text-center">
                <button id="guestLoginBtn" type="button" class="text-xs text-slate-400 hover:text-cyan-300 underline underline-offset-4 cursor-pointer transition-colors">
                    ゲスト（未ログイン）のまま続ける
                </button>
            </div>
        </div>
    </section>

    <!-- ホーム画面（タイトルオーバーレイ） -->
    <section id="homeScreen" class="fixed inset-0 z-30 flex flex-col items-center justify-center px-4 text-center bg-abyss/92 backdrop-blur-md transition-opacity duration-500">
        <!-- ホーム右上：アカウント状態バー -->
        <div class="absolute top-4 right-4 z-10 flex items-center gap-2 font-ui text-xs">
            <div id="homeAccountBadge" class="px-3 py-1.5 rounded-xl bg-slate-900/90 border border-slate-700/80 text-slate-300 flex items-center gap-1.5">
                <span id="homeAccountIcon">👤</span>
                <span id="homeAccountName" class="font-semibold">ゲスト挑戦者</span>
            </div>
            <button id="homeAuthActionBtn" type="button" class="px-3 py-1.5 rounded-xl bg-cyan-950/90 border border-cyan-500/60 hover:border-cyan-300 text-cyan-200 font-bold cursor-pointer transition-colors">
                ログイン / 登録
            </button>
        </div>

        <div class="max-w-lg w-full flex flex-col items-center">
            <!-- オリジナルロゴマーク＆タイトルロゴデザイン (SVG) -->
            <div class="relative w-full max-w-[360px] sm:max-w-[420px] mb-4 flex flex-col items-center">
                <div class="absolute top-6 w-44 h-44 rounded-full bg-gradient-to-tr from-cyan-500/20 via-amber-400/10 to-emerald-500/20 blur-2xl pointer-events-none"></div>

                <svg class="w-full h-auto drop-shadow-[0_0_24px_rgba(0,210,255,0.28)]" viewBox="0 0 420 275" fill="none" xmlns="http://www.w3.org/2000/svg">
                    <defs>
                        <!-- グラデーション定義 -->
                        <linearGradient id="logoBlueGrad" x1="0%" y1="0%" x2="100%" y2="100%">
                            <stop offset="0%" stop-color="#38bdf8"/>
                            <stop offset="100%" stop-color="#0284c7"/>
                        </linearGradient>
                        <linearGradient id="logoGreenGrad" x1="100%" y1="0%" x2="0%" y2="100%">
                            <stop offset="0%" stop-color="#34d399"/>
                            <stop offset="100%" stop-color="#059669"/>
                        </linearGradient>
                        <linearGradient id="logoGoldGrad" x1="0%" y1="0%" x2="100%" y2="0%">
                            <stop offset="0%" stop-color="#fde68a"/>
                            <stop offset="50%" stop-color="#f59e0b"/>
                            <stop offset="100%" stop-color="#fde68a"/>
                        </linearGradient>
                        <linearGradient id="logoTitleTextGrad" x1="0%" y1="0%" x2="100%" y2="0%">
                            <stop offset="0%" stop-color="#67e8f9"/>
                            <stop offset="35%" stop-color="#f8fafc"/>
                            <stop offset="50%" stop-color="#fde68a"/>
                            <stop offset="65%" stop-color="#f8fafc"/>
                            <stop offset="100%" stop-color="#6ee7b7"/>
                        </linearGradient>
                        <clipPath id="leftHalfClip">
                            <rect x="0" y="0" width="210" height="200"/>
                        </clipPath>
                        <clipPath id="rightHalfClip">
                            <rect x="210" y="0" width="210" height="200"/>
                        </clipPath>
                    </defs>

                    <!-- 外周の回転星辰リング -->
                    <g class="emblem-ring-cw" style="transform-origin: 210px 92px;">
                        <circle cx="210" cy="92" r="76" stroke="url(#logoGoldGrad)" stroke-width="0.9" stroke-dasharray="3 5" opacity="0.65"/>
                        <circle cx="210" cy="92" r="68" stroke="#94a3b8" stroke-width="0.5" opacity="0.35"/>
                        <!-- 13の階門を示す13個の星点 -->
                        <circle cx="210" cy="16" r="2.2" fill="#fde68a"/>
                        <circle cx="245" cy="24" r="1.5" fill="#bae6fd"/>
                        <circle cx="273" cy="48" r="1.5" fill="#bae6fd"/>
                        <circle cx="285" cy="83" r="1.5" fill="#bae6fd"/>
                        <circle cx="281" cy="119" r="1.5" fill="#bae6fd"/>
                        <circle cx="261" cy="150" r="1.5" fill="#bae6fd"/>
                        <circle cx="229" cy="166" r="1.5" fill="#bae6fd"/>
                        <circle cx="191" cy="166" r="1.5" fill="#a7f3d0"/>
                        <circle cx="159" cy="150" r="1.5" fill="#a7f3d0"/>
                        <circle cx="139" cy="119" r="1.5" fill="#a7f3d0"/>
                        <circle cx="135" cy="83" r="1.5" fill="#a7f3d0"/>
                        <circle cx="147" cy="48" r="1.5" fill="#a7f3d0"/>
                        <circle cx="175" cy="24" r="1.5" fill="#a7f3d0"/>
                    </g>

                    <!-- 内側の逆回転魔法陣 -->
                    <g class="emblem-ring-ccw" style="transform-origin: 210px 92px;">
                        <polygon points="210,34 260,121 160,121" stroke="#38bdf8" stroke-width="0.85" opacity="0.55"/>
                        <polygon points="210,150 260,63 160,63" stroke="#34d399" stroke-width="0.85" opacity="0.55"/>
                    </g>

                    <!-- 左半分の蒼穹の門アーチ -->
                    <g clip-path="url(#leftHalfClip)">
                        <path d="M 168,144 L 168,84 C 168,54 188,38 210,38 C 232,38 252,54 252,84 L 252,144 Z" fill="url(#logoBlueGrad)" fill-opacity="0.18" stroke="url(#logoBlueGrad)" stroke-width="2"/>
                        <path d="M 176,144 L 176,86 C 176,62 192,48 210,48" stroke="#7dd3fc" stroke-width="1" stroke-dasharray="3 2"/>
                    </g>

                    <!-- 右半分の翡翠の門アーチ -->
                    <g clip-path="url(#rightHalfClip)">
                        <path d="M 168,144 L 168,84 C 168,54 188,38 210,38 C 232,38 252,54 252,84 L 252,144 Z" fill="url(#logoGreenGrad)" fill-opacity="0.18" stroke="url(#logoGreenGrad)" stroke-width="2"/>
                        <path d="M 244,144 L 244,86 C 244,62 228,48 210,48" stroke="#6ee7b7" stroke-width="1" stroke-dasharray="3 2"/>
                    </g>

                    <!-- 中央の境界線と運命の鍵穴（キーホール） -->
                    <line x1="210" y1="24" x2="210" y2="156" stroke="url(#logoGoldGrad)" stroke-width="1.4"/>
                    <circle cx="210" cy="84" r="9" fill="#050812" stroke="url(#logoGoldGrad)" stroke-width="2"/>
                    <path d="M 206,91 L 214,91 L 217,114 L 203,114 Z" fill="#050812" stroke="url(#logoGoldGrad)" stroke-width="1.6"/>
                    <circle cx="210" cy="84" r="3" fill="#fef08a"/>

                    <!-- 台座ライン -->
                    <line x1="152" y1="144" x2="268" y2="144" stroke="url(#logoGoldGrad)" stroke-width="1.5"/>
                    <polygon points="210,139 215,144 210,149 205,144" fill="#fde68a"/>

                    <!-- 英文サブタイトル -->
                    <text x="210" y="182" text-anchor="middle" fill="#94a3b8" font-family="'Cinzel', serif" font-size="9.5" font-weight="700" letter-spacing="5">
                        THIRTEEN GATES OF DESTINY
                    </text>

                    <!-- メインロゴタイプ：1 / 8192 -->
                    <text x="210" y="232" text-anchor="middle" fill="url(#logoTitleTextGrad)" font-family="'Cinzel', serif" font-size="52" font-weight="800" letter-spacing="4">
                        1 / 8192
                    </text>

                    <!-- タイトル下の装飾ラインと和名ロゴ -->
                    <line x1="56" y1="246" x2="142" y2="246" stroke="url(#logoBlueGrad)" stroke-width="1" opacity="0.75"/>
                    <line x1="278" y1="246" x2="364" y2="246" stroke="url(#logoGreenGrad)" stroke-width="1" opacity="0.75"/>
                    <text x="210" y="264" text-anchor="middle" fill="#f1f5f9" font-family="'Noto Serif JP', serif" font-size="16" font-weight="900" letter-spacing="6">
                        運命の十三階門
                    </text>
                </svg>
            </div>

            <p class="text-xs sm:text-sm text-slate-400 leading-relaxed max-w-xs">
                二分の一の選択を十三度重ね、<br>
                深淵の果てに眠る奇跡の扉へ辿り着け。
            </p>

            <!-- ホーム戦績サマリー -->
            <div class="grid grid-cols-2 gap-3 w-full max-w-xs mt-6 mb-7 font-ui">
                <div class="px-3 py-2.5 rounded-xl bg-slate-900/80 border border-slate-800/90">
                    <div class="text-[10px] text-slate-400">最高到達記録</div>
                    <div id="homeBestDisplay" class="text-sm sm:text-base font-bold text-amber-300 font-cinzel mt-0.5">0 / 13</div>
                </div>
                <div class="px-3 py-2.5 rounded-xl bg-slate-900/80 border border-slate-800/90">
                    <div class="text-[10px] text-slate-400">累計挑戦回数</div>
                    <div id="homeAttemptsDisplay" class="text-sm sm:text-base font-bold text-slate-200 font-cinzel mt-0.5">1 回目</div>
                </div>
            </div>

            <!-- スタート＆サブメニューボタン -->
            <button id="startGameBtn" type="button" class="w-full max-w-xs py-3.5 px-6 rounded-2xl bg-gradient-to-r from-cyan-500/90 via-teal-400/90 to-emerald-500/90 hover:from-cyan-400 hover:to-emerald-400 text-slate-950 font-extrabold text-base tracking-[0.2em] shadow-[0_0_30px_rgba(0,210,255,0.4)] hover:shadow-[0_0_40px_rgba(0,255,157,0.6)] active:scale-98 transition-all cursor-pointer">
                試練に挑む
            </button>

            <div class="flex items-center gap-3 mt-4 font-ui text-xs">
                <button id="homeOmikujiBtn" type="button" class="px-4 py-2 rounded-xl bg-slate-900/90 border border-amber-500/50 hover:border-amber-300 text-amber-200 cursor-pointer transition-colors">
                    ⛩️ 運試しおみくじ
                </button>
                <button id="homeStatsBtn" type="button" class="px-4 py-2 rounded-xl bg-slate-900/90 border border-slate-700/80 hover:border-cyan-400/60 text-slate-300 cursor-pointer transition-colors">
                    📊 統計・記録
                </button>
            </div>
        </div>
    </section>

    <!-- ヘッダー：最小限の数値と操作アイコン -->
    <header class="relative z-10 w-full max-w-5xl mx-auto px-4 pt-3 pb-2">
        <div class="flex flex-wrap items-center justify-between gap-2 pb-2.5 border-b border-slate-800/70">
            <div class="flex items-center gap-2 sm:gap-3">
                <button id="backToHomeBtn" type="button" class="px-2.5 py-1.5 rounded-lg bg-slate-900/80 border border-slate-700/70 hover:border-cyan-400/60 text-slate-300 hover:text-white transition-colors cursor-pointer text-xs" title="ホーム画面へ戻る">
                    🏠
                </button>
                <div>
                    <h1 class="font-cinzel font-extrabold text-xl sm:text-2xl tracking-widest text-transparent bg-clip-text bg-gradient-to-r from-cyan-300 via-slate-100 to-emerald-300">
                        1 / 8192
                    </h1>
                    <p class="text-[10px] sm:text-xs text-slate-400 tracking-wider">運命の十三階門</p>
                </div>
                <span class="px-2.5 py-0.5 rounded-full bg-slate-900/80 border border-slate-700/70 font-cinzel text-xs sm:text-sm font-bold text-cyan-300">
                    1 / <span id="probDenominatorDisplay">1</span>
                </span>
            </div>

            <div class="flex items-center gap-1.5 sm:gap-2 font-ui text-xs">
                <button id="headerAccountBtn" type="button" class="px-2.5 py-1.5 rounded-lg bg-slate-900/80 border border-slate-700/70 hover:border-cyan-400/60 text-slate-200 transition-colors cursor-pointer flex items-center gap-1" title="アカウント切替・ログイン">
                    <span>👤</span>
                    <span id="headerAccountName" class="max-w-[76px] truncate text-[11px]">ゲスト</span>
                </button>
                <div class="px-2.5 py-1 rounded-lg bg-slate-900/75 border border-slate-800/80 text-right">
                    <div class="text-[9px] text-slate-400">最高到達</div>
                    <div class="text-amber-300 font-cinzel font-bold"><span id="bestRecordDisplay">0</span> / 13</div>
                </div>
                <div class="px-2.5 py-1 rounded-lg bg-slate-900/75 border border-slate-800/80 text-right">
                    <div class="text-[9px] text-slate-400">挑戦回数</div>
                    <div class="text-slate-200 font-cinzel font-bold"><span id="attemptsDisplay">1</span> 回目</div>
                </div>

                <button id="openSocialModalBtn" type="button" class="px-2.5 py-1.5 rounded-lg bg-slate-900/80 border border-slate-700/70 hover:border-cyan-400/60 text-slate-200 transition-colors cursor-pointer flex items-center gap-1" title="統計・記録">
                    <span>📊</span>
                    <span class="hidden sm:inline text-xs">統計</span>
                </button>
                <button id="soundToggleBtn" type="button" class="px-2.5 py-1.5 rounded-lg bg-slate-900/80 border border-slate-700/70 hover:border-cyan-400/60 text-slate-200 transition-colors cursor-pointer" title="音声切替">
                    <span id="soundIcon">🔊</span>
                </button>
            </div>
        </div>

        <!-- 13段階プログレスバー -->
        <div class="pt-2">
            <div class="flex justify-between items-center text-[10px] text-slate-400 mb-1 font-ui px-0.5">
                <span>START (1/1)</span>
                <span id="stageHeaderLabel" class="text-cyan-300 font-semibold tracking-wider">第 1 の門</span>
                <span>GOAL (1/8,192)</span>
            </div>
            <div id="stepIndicators" class="grid grid-cols-13 gap-1 sm:gap-1.5" style="grid-template-columns: repeat(13, minmax(0, 1fr));"></div>
        </div>
    </header>

    <!-- メインステージ：階層案内と2つの門 -->
    <main id="mainStageArea" class="relative z-10 flex-1 flex flex-col items-center justify-center w-full max-w-4xl mx-auto px-4 py-2">
        <div class="text-center mb-4 sm:mb-6">
            <div class="inline-block px-3 py-0.5 rounded-full bg-slate-900/80 border border-slate-700/60 text-[10px] text-slate-400 tracking-widest font-cinzel mb-1">
                STAGE <span id="stageNumBadge">1</span> / 13
            </div>
            <h2 id="stageTitleDisplay" class="text-lg sm:text-2xl font-bold tracking-widest text-slate-100">
                第壱の門・始まりの二択
            </h2>
            <p id="promptMessageDisplay" class="mt-1 text-xs sm:text-sm text-slate-400 tracking-wider">
                直感を信じ、いずれかの扉を開けよ
            </p>
        </div>

        <div class="gate-container w-full max-w-xl grid grid-cols-2 gap-4 sm:gap-8">
            <!-- 左：蒼穹の門 -->
            <div class="flex flex-col items-center">
                <button id="blueGateBtn" type="button" class="gate-frame gate-blue w-full aspect-[3/4] max-h-[340px] rounded-t-full rounded-b-xl relative overflow-hidden cursor-pointer flex flex-col items-center justify-center group focus:outline-none">
                    <div class="gate-inner-light absolute inset-0 bg-gradient-to-t from-cyan-400 via-white to-cyan-200 flex items-center justify-center">
                        <div class="w-24 h-24 rounded-full bg-white blur-xl opacity-90"></div>
                    </div>

                    <!-- 左扉パネル：古代星図レリーフ彫刻 -->
                    <div class="door-leaf-left absolute inset-y-0 left-0 w-1/2 bg-gradient-to-r from-[#041426] via-[#072340] to-[#0a3359] border-r border-cyan-400/40 z-10 overflow-hidden">
                        <svg class="absolute inset-0 w-full h-full text-cyan-400/20 pointer-events-none" viewBox="0 0 100 260" preserveAspectRatio="none" fill="none" stroke="currentColor">
                            <path d="M 10,252 L 10,85 Q 10,22 92,12" stroke-width="1.2"/>
                            <path d="M 20,244 L 20,90 Q 20,35 92,24" stroke-width="0.7" stroke-dasharray="3 3"/>
                            <line x1="10" y1="130" x2="95" y2="130" stroke-width="0.6" stroke-dasharray="2 4"/>
                            <circle cx="95" cy="130" r="28" stroke-width="0.8"/>
                            <circle cx="95" cy="130" r="44" stroke-width="0.5" stroke-dasharray="2 3"/>
                        </svg>
                        <div class="absolute right-2 top-1/2 -translate-y-1/2 w-2 h-14 rounded-full bg-gradient-to-b from-cyan-300/60 via-cyan-100/80 to-cyan-400/60 shadow-[0_0_12px_rgba(0,210,255,0.6)] group-hover:scale-y-110 transition-transform"></div>
                    </div>

                    <!-- 右扉パネル：古代星図レリーフ彫刻 -->
                    <div class="door-leaf-right absolute inset-y-0 right-0 w-1/2 bg-gradient-to-l from-[#041426] via-[#072340] to-[#0a3359] border-l border-cyan-400/40 z-10 overflow-hidden">
                        <svg class="absolute inset-0 w-full h-full text-cyan-400/20 pointer-events-none" viewBox="0 0 100 260" preserveAspectRatio="none" fill="none" stroke="currentColor">
                            <path d="M 90,252 L 90,85 Q 90,22 8,12" stroke-width="1.2"/>
                            <path d="M 80,244 L 80,90 Q 80,35 8,24" stroke-width="0.7" stroke-dasharray="3 3"/>
                            <line x1="5" y1="130" x2="90" y2="130" stroke-width="0.6" stroke-dasharray="2 4"/>
                            <circle cx="5" cy="130" r="28" stroke-width="0.8"/>
                            <circle cx="5" cy="130" r="44" stroke-width="0.5" stroke-dasharray="2 3"/>
                        </svg>
                        <div class="absolute left-2 top-1/2 -translate-y-1/2 w-2 h-14 rounded-full bg-gradient-to-b from-cyan-300/60 via-cyan-100/80 to-cyan-400/60 shadow-[0_0_12px_rgba(0,210,255,0.6)] group-hover:scale-y-110 transition-transform"></div>
                    </div>

                    <!-- 外枠アーチ光輪 -->
                    <div class="absolute inset-1.5 rounded-t-full rounded-b-lg border border-cyan-300/20 pointer-events-none z-15"></div>

                    <!-- 中央の神秘紋章（天球と星辰の魔法陣） -->
                    <div class="gate-emblem relative z-20 pointer-events-none flex flex-col items-center transition-opacity duration-200 px-2">
                        <div class="relative w-20 h-20 sm:w-24 sm:h-24 rounded-full border border-cyan-300/50 flex items-center justify-center bg-slate-950/75 backdrop-blur-md shadow-[0_0_28px_rgba(0,210,255,0.4)] group-hover:scale-110 transition-transform duration-300">
                            <div class="absolute inset-1 rounded-full bg-cyan-400/10 blur-sm"></div>
                            <svg class="w-16 h-16 sm:w-20 sm:h-20 text-cyan-300 emblem-core-glow" viewBox="0 0 100 100" fill="none" stroke="currentColor">
                                <g class="emblem-ring-cw">
                                    <circle cx="50" cy="50" r="44" stroke-width="1" stroke-dasharray="4 3"/>
                                    <polygon points="50,8 86,71 14,71" stroke-width="1.1"/>
                                    <polygon points="50,92 86,29 14,29" stroke-width="1.1"/>
                                </g>
                                <g class="emblem-ring-ccw">
                                    <circle cx="50" cy="50" r="28" stroke-width="1.2"/>
                                    <polygon points="50,22 78,50 50,78 22,50" stroke-width="1"/>
                                </g>
                                <circle cx="50" cy="50" r="8" fill="currentColor" fill-opacity="0.3" stroke-width="1.4"/>
                                <circle cx="50" cy="50" r="3" fill="#ffffff" stroke="none"/>
                            </svg>
                        </div>
                        <div class="mt-3.5 text-center">
                            <div class="text-sm sm:text-lg font-bold tracking-widest text-cyan-200 group-hover:text-white transition-colors drop-shadow-[0_2px_8px_rgba(0,210,255,0.5)]">
                                蒼穹の門
                            </div>
                            <div class="text-[9px] sm:text-[11px] font-cinzel tracking-[0.22em] text-cyan-400/85 mt-0.5">
                                BLUE GATE
                            </div>
                            <div class="hidden sm:inline-block mt-2 px-2 py-0.5 rounded bg-cyan-950/80 border border-cyan-500/30 text-[10px] text-cyan-300/80 font-ui">
                                [ ← / A ]
                            </div>
                        </div>
                    </div>

                    <div id="blueOracleBadge" class="hidden absolute top-4 z-30 px-2.5 py-1 rounded-full bg-amber-400/95 text-slate-950 font-bold text-xs flex items-center gap-1 shadow-lg font-ui">
                        <span>⛩️</span><span>神託</span>
                    </div>
                </button>
            </div>

            <!-- 右：翡翠の門 -->
            <div class="flex flex-col items-center">
                <button id="greenGateBtn" type="button" class="gate-frame gate-green w-full aspect-[3/4] max-h-[340px] rounded-t-full rounded-b-xl relative overflow-hidden cursor-pointer flex flex-col items-center justify-center group focus:outline-none">
                    <div class="gate-inner-light absolute inset-0 bg-gradient-to-t from-emerald-400 via-white to-emerald-200 flex items-center justify-center">
                        <div class="w-24 h-24 rounded-full bg-white blur-xl opacity-90"></div>
                    </div>

                    <!-- 左扉パネル：古代結界レリーフ彫刻 -->
                    <div class="door-leaf-left absolute inset-y-0 left-0 w-1/2 bg-gradient-to-r from-[#031915] via-[#062e26] to-[#094236] border-r border-emerald-400/40 z-10 overflow-hidden">
                        <svg class="absolute inset-0 w-full h-full text-emerald-400/20 pointer-events-none" viewBox="0 0 100 260" preserveAspectRatio="none" fill="none" stroke="currentColor">
                            <path d="M 10,252 L 10,85 Q 10,22 92,12" stroke-width="1.2"/>
                            <path d="M 20,244 L 20,90 Q 20,35 92,24" stroke-width="0.7" stroke-dasharray="3 3"/>
                            <path d="M 25,210 L 65,130 L 25,50" stroke-width="0.7"/>
                            <circle cx="95" cy="130" r="28" stroke-width="0.8"/>
                            <circle cx="95" cy="130" r="44" stroke-width="0.5" stroke-dasharray="2 3"/>
                        </svg>
                        <div class="absolute right-2 top-1/2 -translate-y-1/2 w-2 h-14 rounded-full bg-gradient-to-b from-emerald-300/60 via-emerald-100/80 to-emerald-400/60 shadow-[0_0_12px_rgba(0,255,157,0.6)] group-hover:scale-y-110 transition-transform"></div>
                    </div>

                    <!-- 右扉パネル：古代結界レリーフ彫刻 -->
                    <div class="door-leaf-right absolute inset-y-0 right-0 w-1/2 bg-gradient-to-l from-[#031915] via-[#062e26] to-[#094236] border-l border-emerald-400/40 z-10 overflow-hidden">
                        <svg class="absolute inset-0 w-full h-full text-emerald-400/20 pointer-events-none" viewBox="0 0 100 260" preserveAspectRatio="none" fill="none" stroke="currentColor">
                            <path d="M 90,252 L 90,85 Q 90,22 8,12" stroke-width="1.2"/>
                            <path d="M 80,244 L 80,90 Q 80,35 8,24" stroke-width="0.7" stroke-dasharray="3 3"/>
                            <path d="M 75,210 L 35,130 L 75,50" stroke-width="0.7"/>
                            <circle cx="5" cy="130" r="28" stroke-width="0.8"/>
                            <circle cx="5" cy="130" r="44" stroke-width="0.5" stroke-dasharray="2 3"/>
                        </svg>
                        <div class="absolute left-2 top-1/2 -translate-y-1/2 w-2 h-14 rounded-full bg-gradient-to-b from-emerald-300/60 via-emerald-100/80 to-emerald-400/60 shadow-[0_0_12px_rgba(0,255,157,0.6)] group-hover:scale-y-110 transition-transform"></div>
                    </div>

                    <!-- 外枠アーチ光輪 -->
                    <div class="absolute inset-1.5 rounded-t-full rounded-b-lg border border-emerald-300/20 pointer-events-none z-15"></div>

                    <!-- 中央の神秘紋章（八芒星と生命の結界陣） -->
                    <div class="gate-emblem relative z-20 pointer-events-none flex flex-col items-center transition-opacity duration-200 px-2">
                        <div class="relative w-20 h-20 sm:w-24 sm:h-24 rounded-full border border-emerald-300/50 flex items-center justify-center bg-slate-950/75 backdrop-blur-md shadow-[0_0_28px_rgba(0,255,157,0.4)] group-hover:scale-110 transition-transform duration-300">
                            <div class="absolute inset-1 rounded-full bg-emerald-400/10 blur-sm"></div>
                            <svg class="w-16 h-16 sm:w-20 sm:h-20 text-emerald-300 emblem-core-glow" viewBox="0 0 100 100" fill="none" stroke="currentColor">
                                <g class="emblem-ring-ccw">
                                    <circle cx="50" cy="50" r="44" stroke-width="1" stroke-dasharray="2 4"/>
                                    <rect x="20" y="20" width="60" height="60" stroke-width="1.1"/>
                                    <rect x="20" y="20" width="60" height="60" transform="rotate(45 50 50)" stroke-width="1.1"/>
                                </g>
                                <g class="emblem-ring-cw">
                                    <circle cx="50" cy="50" r="26" stroke-width="1.2"/>
                                    <polygon points="50,24 72,63 28,63" stroke-width="1"/>
                                </g>
                                <circle cx="50" cy="50" r="8" fill="currentColor" fill-opacity="0.3" stroke-width="1.4"/>
                                <circle cx="50" cy="50" r="3" fill="#ffffff" stroke="none"/>
                            </svg>
                        </div>
                        <div class="mt-3.5 text-center">
                            <div class="text-sm sm:text-lg font-bold tracking-widest text-emerald-200 group-hover:text-white transition-colors drop-shadow-[0_2px_8px_rgba(0,255,157,0.5)]">
                                翡翠の門
                            </div>
                            <div class="text-[9px] sm:text-[11px] font-cinzel tracking-[0.22em] text-emerald-400/85 mt-0.5">
                                GREEN GATE
                            </div>
                            <div class="hidden sm:inline-block mt-2 px-2 py-0.5 rounded bg-emerald-950/80 border border-emerald-500/30 text-[10px] text-emerald-300/80 font-ui">
                                [ → / D ]
                            </div>
                        </div>
                    </div>

                    <div id="greenOracleBadge" class="hidden absolute top-4 z-30 px-2.5 py-1 rounded-full bg-amber-400/95 text-slate-950 font-bold text-xs flex items-center gap-1 shadow-lg font-ui">
                        <span>⛩️</span><span>神託</span>
                    </div>
                </button>
            </div>
        </div>
    </main>

    <!-- ながら刺激ワイプ（4モード切替・タップ対応） -->
    <div id="nagaraWipeContainer" class="hidden fixed bottom-16 right-3 z-30 w-28 h-28 sm:w-32 sm:h-32 rounded-2xl bg-slate-950/90 border border-fuchsia-500/50 shadow-[0_0_24px_rgba(217,70,239,0.3)] overflow-hidden cursor-pointer active:scale-95 transition-transform">
        <canvas id="nagaraCanvas" class="w-full h-full block"></canvas>
        <div id="nagaraModeLabel" class="absolute top-1.5 left-2 text-[9px] font-cinzel font-bold text-fuchsia-300/90 pointer-events-none">
            1/4 GROW
        </div>
    </div>

    <!-- フッター：正解履歴と操作ボタン -->
    <footer class="relative z-10 w-full max-w-5xl mx-auto px-4 pb-3 pt-2">
        <div class="flex flex-wrap items-center justify-between gap-2 bg-slate-950/60 border border-slate-800/70 rounded-xl px-3 py-2 font-ui">
            <div class="flex items-center gap-2">
                <span class="text-[11px] text-slate-400">直近正解:</span>
                <div id="recentHistoryBar" class="flex items-center gap-1.5 min-h-[18px]">
                    <span class="text-[11px] text-slate-500">--</span>
                </div>
            </div>

            <div class="flex items-center gap-1.5 ml-auto text-xs">
                <button id="turboToggleBtn" type="button" class="px-2.5 py-1.5 rounded-lg bg-slate-900/90 border border-slate-700/70 text-slate-400 cursor-pointer transition-all">⚡ 爆速</button>
                <button id="sakibareToggleBtn" type="button" class="px-2.5 py-1.5 rounded-lg bg-slate-900/90 border border-rose-500/60 text-rose-200 cursor-pointer transition-all">🎰 先バレ</button>
                <button id="nagaraToggleBtn" type="button" class="px-2.5 py-1.5 rounded-lg bg-slate-900/90 border border-slate-700/70 text-slate-400 cursor-pointer transition-all">🎱 ながら</button>
                <button id="omikujiBtn" type="button" class="px-3 py-1.5 rounded-lg bg-gradient-to-r from-amber-950/90 to-slate-900/90 border border-amber-500/60 hover:border-amber-300 text-amber-200 font-bold cursor-pointer transition-all">⛩️ 運試し</button>
            </div>
        </div>
    </footer>

    <!-- 2択おみくじモーダル -->
    <div id="omikujiModal" class="hidden fixed inset-0 z-50 bg-slate-950/85 backdrop-blur-md items-center justify-center p-4">
        <div class="w-full max-w-xs rounded-2xl bg-slate-900 border border-amber-500/50 p-5 text-center shadow-2xl">
            <div class="text-xs text-amber-300/80 font-ui mb-2">⛩️ 二択神託 (#<span id="omikujiDrawCount">1</span>)</div>
            <div id="omikujiResultBox" class="my-4 py-5 px-4 rounded-xl border bg-slate-950/80 flex flex-col items-center justify-center">
                <div id="omikujiGateIcon" class="text-4xl mb-2">🔵</div>
                <div id="omikujiGateName" class="text-xl font-bold tracking-wider text-cyan-200">蒼穹の門</div>
            </div>
            <div class="flex flex-col gap-2">
                <button id="omikujiApplyGateBtn" type="button" class="w-full py-2.5 rounded-xl bg-cyan-600 hover:bg-cyan-500 text-white font-bold text-sm cursor-pointer transition-colors">
                    この門を開く
                </button>
                <div class="grid grid-cols-2 gap-2">
                    <button id="omikujiRedrawBtn" type="button" class="py-2 rounded-xl bg-amber-600/90 hover:bg-amber-500 text-white font-bold text-xs cursor-pointer transition-colors">
                        🎋 引き直す
                    </button>
                    <button id="omikujiCloseBtn" type="button" class="py-2 rounded-xl bg-slate-800 hover:bg-slate-700 text-slate-300 text-xs cursor-pointer transition-colors">
                        閉じる
                    </button>
                </div>
            </div>
        </div>
    </div>

    <!-- 統計＆戦績モーダル -->
    <div id="socialModal" class="hidden fixed inset-0 z-50 bg-slate-950/85 backdrop-blur-md items-center justify-center p-4">
        <div class="w-full max-w-md rounded-2xl bg-slate-900 border border-slate-700/80 p-5 shadow-2xl max-h-[85vh] overflow-y-auto font-ui">
            <div class="flex items-center justify-between pb-3 border-b border-slate-800">
                <span class="text-sm font-bold text-cyan-300">📊 確率統計・記録</span>
                <button id="closeSocialModalBtn" type="button" class="text-slate-400 hover:text-white text-lg px-2 cursor-pointer">✕</button>
            </div>

            <div class="grid grid-cols-2 gap-2.5 my-4 text-center">
                <div class="p-3 rounded-xl bg-slate-950/80 border border-slate-800">
                    <div class="text-[11px] text-slate-400">最高到達記録</div>
                    <div id="statModalBest" class="text-base font-bold text-amber-300 font-cinzel mt-0.5">0門 (1/1)</div>
                </div>
                <div class="p-3 rounded-xl bg-slate-950/80 border border-slate-800">
                    <div class="text-[11px] text-slate-400">実測的中率 (理論50%)</div>
                    <div id="statModalWinRate" class="text-base font-bold text-cyan-300 font-cinzel mt-0.5">0.00%</div>
                </div>
                <div class="p-3 rounded-xl bg-slate-950/80 border border-slate-800">
                    <div class="text-[11px] text-slate-400">累計挑戦 / 選択扉</div>
                    <div id="statModalCounts" class="text-sm font-bold text-slate-200 mt-0.5">0回 / 0扉</div>
                </div>
                <div class="p-3 rounded-xl bg-slate-950/80 border border-slate-800">
                    <div class="text-[11px] text-slate-400">蒼穹 🔵 / 翡翠 🟢</div>
                    <div id="statModalGateRatio" class="text-sm font-bold text-slate-200 mt-0.5">50% / 50%</div>
                </div>
            </div>

            <div class="mb-4">
                <div class="text-xs text-slate-400 mb-2">階層別 突破回数分布</div>
                <div id="stageDistributionList" class="space-y-1.5"></div>
            </div>

            <button id="resetStatsBtn" type="button" class="w-full py-2 rounded-xl bg-rose-950/60 hover:bg-rose-900/70 border border-rose-500/40 text-rose-300 text-xs cursor-pointer transition-colors">
                戦績データを初期化
            </button>
        </div>
    </div>

    <!-- 1/8192 完全制覇モーダル -->
    <div id="victoryModal" class="hidden fixed inset-0 z-50 bg-slate-950/90 backdrop-blur-lg items-center justify-center p-4">
        <div class="w-full max-w-sm rounded-3xl bg-gradient-to-b from-slate-900 to-slate-950 border-2 border-amber-400/80 p-6 text-center shadow-[0_0_60px_rgba(251,191,36,0.45)]">
            <div class="text-4xl mb-2">👑</div>
            <div class="font-cinzel text-3xl font-black text-transparent bg-clip-text bg-gradient-to-r from-cyan-300 via-amber-200 to-emerald-300 mb-4">
                1 / 8,192
            </div>
            <div class="grid grid-cols-2 gap-2 mb-5 font-ui text-xs">
                <div class="p-2.5 rounded-xl bg-slate-950/80 border border-slate-800">
                    <div class="text-slate-400">挑戦回数</div>
                    <div id="modalAttempts" class="text-amber-300 font-bold mt-0.5">1 回</div>
                </div>
                <div class="p-2.5 rounded-xl bg-slate-950/80 border border-slate-800">
                    <div class="text-slate-400">総選択扉</div>
                    <div id="modalTotalPicks" class="text-cyan-300 font-bold mt-0.5">13 扉</div>
                </div>
            </div>
            <button id="playAgainBtn" type="button" class="w-full py-3 rounded-xl bg-gradient-to-r from-cyan-500 to-emerald-500 text-slate-950 font-bold text-sm cursor-pointer">
                もう一度挑戦する
            </button>
        </div>
    </div>

    <script>
        (function () {
            const MAX_STAGE = 13;
            const ACCOUNTS_STORAGE_KEY = 'gate_1_8192_accounts_v1';
            const SESSION_STORAGE_KEY = 'gate_1_8192_session_v1';
            const GUEST_STORAGE_KEY = 'gate_1_8192_save_v3';

            const STAGE_TITLES = [
                '第壱の門・始まりの二択',
                '第弐の門・静寂の分岐',
                '第参の門・深淵の誘い',
                '第肆の門・揺らぐ天秤',
                '第伍の門・星雲の回廊',
                '第六の門・紫紺の試練',
                '第漆の門・運命の交差点',
                '第捌の門・天蓋への階',
                '第玖の門・神域の入口',
                '第拾の門・千分の一の奇跡',
                '第拾壱の門・黄金の聖域',
                '第拾弐の門・最終試練の前夜',
                '第拾参の門・1/8192 運命の極致'
            ];

            const state = {
                currentStage: 0,
                bestStage: 0,
                attempts: 1,
                totalPicks: 0,
                totalWins: 0,
                bluePicks: 0,
                greenPicks: 0,
                stageReachCounts: new Array(MAX_STAGE + 1).fill(0),
                recentHistory: [],
                correctGate: 'blue',
                isLocked: false,
                isMuted: false,
                turboMode: false,
                sakibareMode: true,
                nagaraMode: false,
                nagaraVariant: 0,
                omikujiCount: 0,
                lastOmikujiGate: null,
                currentUser: null,
                authMode: 'login'
            };

            const els = {
                authScreen: document.getElementById('authScreen'),
                closeAuthBtn: document.getElementById('closeAuthBtn'),
                authTabLogin: document.getElementById('authTabLogin'),
                authTabRegister: document.getElementById('authTabRegister'),
                authForm: document.getElementById('authForm'),
                authUsernameInput: document.getElementById('authUsernameInput'),
                authPasswordInput: document.getElementById('authPasswordInput'),
                authFeedbackMsg: document.getElementById('authFeedbackMsg'),
                authSubmitBtn: document.getElementById('authSubmitBtn'),
                guestLoginBtn: document.getElementById('guestLoginBtn'),
                homeAccountBadge: document.getElementById('homeAccountBadge'),
                homeAccountIcon: document.getElementById('homeAccountIcon'),
                homeAccountName: document.getElementById('homeAccountName'),
                homeAuthActionBtn: document.getElementById('homeAuthActionBtn'),
                headerAccountBtn: document.getElementById('headerAccountBtn'),
                headerAccountName: document.getElementById('headerAccountName'),
                homeScreen: document.getElementById('homeScreen'),
                homeBestDisplay: document.getElementById('homeBestDisplay'),
                homeAttemptsDisplay: document.getElementById('homeAttemptsDisplay'),
                startGameBtn: document.getElementById('startGameBtn'),
                backToHomeBtn: document.getElementById('backToHomeBtn'),
                homeOmikujiBtn: document.getElementById('homeOmikujiBtn'),
                homeStatsBtn: document.getElementById('homeStatsBtn'),
                mandalaWrapper: document.getElementById('mandalaWrapper'),
                errorFlash: document.getElementById('errorFlash'),
                sakibareFlash: document.getElementById('sakibareFlash'),
                blackoutOverlay: document.getElementById('blackoutOverlay'),
                probDenominatorDisplay: document.getElementById('probDenominatorDisplay'),
                bestRecordDisplay: document.getElementById('bestRecordDisplay'),
                attemptsDisplay: document.getElementById('attemptsDisplay'),
                openSocialModalBtn: document.getElementById('openSocialModalBtn'),
                soundToggleBtn: document.getElementById('soundToggleBtn'),
                soundIcon: document.getElementById('soundIcon'),
                stageHeaderLabel: document.getElementById('stageHeaderLabel'),
                stepIndicators: document.getElementById('stepIndicators'),
                mainStageArea: document.getElementById('mainStageArea'),
                stageNumBadge: document.getElementById('stageNumBadge'),
                stageTitleDisplay: document.getElementById('stageTitleDisplay'),
                promptMessageDisplay: document.getElementById('promptMessageDisplay'),
                blueGateBtn: document.getElementById('blueGateBtn'),
                greenGateBtn: document.getElementById('greenGateBtn'),
                blueOracleBadge: document.getElementById('blueOracleBadge'),
                greenOracleBadge: document.getElementById('greenOracleBadge'),
                nagaraWipeContainer: document.getElementById('nagaraWipeContainer'),
                nagaraCanvas: document.getElementById('nagaraCanvas'),
                nagaraModeLabel: document.getElementById('nagaraModeLabel'),
                recentHistoryBar: document.getElementById('recentHistoryBar'),
                turboToggleBtn: document.getElementById('turboToggleBtn'),
                sakibareToggleBtn: document.getElementById('sakibareToggleBtn'),
                nagaraToggleBtn: document.getElementById('nagaraToggleBtn'),
                omikujiBtn: document.getElementById('omikujiBtn'),
                omikujiModal: document.getElementById('omikujiModal'),
                omikujiDrawCount: document.getElementById('omikujiDrawCount'),
                omikujiResultBox: document.getElementById('omikujiResultBox'),
                omikujiGateIcon: document.getElementById('omikujiGateIcon'),
                omikujiGateName: document.getElementById('omikujiGateName'),
                omikujiApplyGateBtn: document.getElementById('omikujiApplyGateBtn'),
                omikujiRedrawBtn: document.getElementById('omikujiRedrawBtn'),
                omikujiCloseBtn: document.getElementById('omikujiCloseBtn'),
                socialModal: document.getElementById('socialModal'),
                closeSocialModalBtn: document.getElementById('closeSocialModalBtn'),
                statModalBest: document.getElementById('statModalBest'),
                statModalWinRate: document.getElementById('statModalWinRate'),
                statModalCounts: document.getElementById('statModalCounts'),
                statModalGateRatio: document.getElementById('statModalGateRatio'),
                stageDistributionList: document.getElementById('stageDistributionList'),
                resetStatsBtn: document.getElementById('resetStatsBtn'),
                victoryModal: document.getElementById('victoryModal'),
                modalAttempts: document.getElementById('modalAttempts'),
                modalTotalPicks: document.getElementById('modalTotalPicks'),
                playAgainBtn: document.getElementById('playAgainBtn')
            };

            // --- アカウント管理＆ローカルストレージ保存・読込 ---
            function getAllAccounts() {
                try {
                    const raw = localStorage.getItem(ACCOUNTS_STORAGE_KEY);
                    return raw ? JSON.parse(raw) : {};
                } catch (e) {
                    return {};
                }
            }

            function saveAllAccounts(accounts) {
                try {
                    localStorage.setItem(ACCOUNTS_STORAGE_KEY, JSON.stringify(accounts));
                } catch (e) {}
            }

            function buildSerializableStats() {
                return {
                    bestStage: state.bestStage,
                    attempts: state.attempts,
                    totalPicks: state.totalPicks,
                    totalWins: state.totalWins,
                    bluePicks: state.bluePicks,
                    greenPicks: state.greenPicks,
                    stageReachCounts: state.stageReachCounts,
                    isMuted: state.isMuted,
                    turboMode: state.turboMode,
                    sakibareMode: state.sakibareMode,
                    nagaraMode: state.nagaraMode,
                    nagaraVariant: state.nagaraVariant,
                    omikujiCount: state.omikujiCount
                };
            }

            function applyStatsData(data) {
                state.currentStage = 0;
                state.bestStage = typeof data?.bestStage === 'number' ? data.bestStage : 0;
                state.attempts = typeof data?.attempts === 'number' ? Math.max(1, data.attempts) : 1;
                state.totalPicks = typeof data?.totalPicks === 'number' ? data.totalPicks : 0;
                state.totalWins = typeof data?.totalWins === 'number' ? data.totalWins : 0;
                state.bluePicks = typeof data?.bluePicks === 'number' ? data.bluePicks : 0;
                state.greenPicks = typeof data?.greenPicks === 'number' ? data.greenPicks : 0;
                state.stageReachCounts = (Array.isArray(data?.stageReachCounts) && data.stageReachCounts.length === MAX_STAGE + 1)
                    ? data.stageReachCounts
                    : new Array(MAX_STAGE + 1).fill(0);
                state.isMuted = typeof data?.isMuted === 'boolean' ? data.isMuted : false;
                state.turboMode = typeof data?.turboMode === 'boolean' ? data.turboMode : false;
                state.sakibareMode = typeof data?.sakibareMode === 'boolean' ? data.sakibareMode : true;
                state.nagaraMode = typeof data?.nagaraMode === 'boolean' ? data.nagaraMode : false;
                state.nagaraVariant = typeof data?.nagaraVariant === 'number' ? data.nagaraVariant % 4 : 0;
                state.omikujiCount = typeof data?.omikujiCount === 'number' ? data.omikujiCount : 0;
                state.recentHistory = [];
                state.lastOmikujiGate = null;
            }

            function savePersistentData() {
                try {
                    const stats = buildSerializableStats();
                    if (state.currentUser) {
                        const accounts = getAllAccounts();
                        if (accounts[state.currentUser]) {
                            accounts[state.currentUser].stats = stats;
                            saveAllAccounts(accounts);
                        }
                    } else {
                        localStorage.setItem(GUEST_STORAGE_KEY, JSON.stringify(stats));
                    }
                } catch (e) {}
            }

            function loadPersistentData() {
                try {
                    const savedUser = localStorage.getItem(SESSION_STORAGE_KEY);
                    const accounts = getAllAccounts();
                    if (savedUser && accounts[savedUser]) {
                        state.currentUser = savedUser;
                        applyStatsData(accounts[savedUser].stats);
                        return;
                    }
                    state.currentUser = null;
                    const rawGuest = localStorage.getItem(GUEST_STORAGE_KEY);
                    applyStatsData(rawGuest ? JSON.parse(rawGuest) : null);
                } catch (e) {
                    state.currentUser = null;
                    applyStatsData(null);
                }
            }

            function updateAccountUI() {
                if (state.currentUser) {
                    els.homeAccountIcon.textContent = '👑';
                    els.homeAccountName.textContent = state.currentUser;
                    els.homeAccountBadge.className = 'px-3 py-1.5 rounded-xl bg-amber-950/70 border border-amber-500/50 text-amber-200 flex items-center gap-1.5';
                    els.homeAuthActionBtn.textContent = 'ログアウト';
                    els.homeAuthActionBtn.className = 'px-3 py-1.5 rounded-xl bg-slate-900/90 border border-slate-700/80 hover:border-rose-400/60 text-slate-300 hover:text-rose-200 font-semibold cursor-pointer transition-colors';
                    els.headerAccountName.textContent = state.currentUser;
                    els.headerAccountBtn.className = 'px-2.5 py-1.5 rounded-lg bg-amber-950/60 border border-amber-500/40 hover:border-amber-300 text-amber-200 transition-colors cursor-pointer flex items-center gap-1';
                } else {
                    els.homeAccountIcon.textContent = '👤';
                    els.homeAccountName.textContent = 'ゲスト挑戦者';
                    els.homeAccountBadge.className = 'px-3 py-1.5 rounded-xl bg-slate-900/90 border border-slate-700/80 text-slate-300 flex items-center gap-1.5';
                    els.homeAuthActionBtn.textContent = 'ログイン / 登録';
                    els.homeAuthActionBtn.className = 'px-3 py-1.5 rounded-xl bg-cyan-950/90 border border-cyan-500/60 hover:border-cyan-300 text-cyan-200 font-bold cursor-pointer transition-colors';
                    els.headerAccountName.textContent = 'ゲスト';
                    els.headerAccountBtn.className = 'px-2.5 py-1.5 rounded-lg bg-slate-900/80 border border-slate-700/70 hover:border-cyan-400/60 text-slate-200 transition-colors cursor-pointer flex items-center gap-1';
                }
            }

            function setAuthMode(mode) {
                state.authMode = mode;
                els.authFeedbackMsg.classList.add('hidden');
                if (mode === 'login') {
                    els.authTabLogin.className = 'py-2 rounded-lg bg-cyan-600/90 text-white font-bold cursor-pointer transition-all';
                    els.authTabRegister.className = 'py-2 rounded-lg text-slate-400 hover:text-slate-200 font-semibold cursor-pointer transition-all';
                    els.authSubmitBtn.textContent = 'この魂でログイン';
                } else {
                    els.authTabRegister.className = 'py-2 rounded-lg bg-emerald-600/90 text-white font-bold cursor-pointer transition-all';
                    els.authTabLogin.className = 'py-2 rounded-lg text-slate-400 hover:text-slate-200 font-semibold cursor-pointer transition-all';
                    els.authSubmitBtn.textContent = '新しく魂を刻んで開始';
                }
            }

            function showAuthFeedback(msg, isError) {
                els.authFeedbackMsg.textContent = msg;
                els.authFeedbackMsg.className = isError
                    ? 'text-xs px-3 py-2 rounded-lg border border-rose-500/50 bg-rose-950/60 text-rose-200'
                    : 'text-xs px-3 py-2 rounded-lg border border-emerald-500/50 bg-emerald-950/60 text-emerald-200';
            }

            function openAuthModal(defaultMode = 'login') {
                setAuthMode(defaultMode);
                els.authUsernameInput.value = '';
                els.authPasswordInput.value = '';
                els.authScreen.classList.remove('hidden');
            }

            function closeAuthModal() {
                els.authScreen.classList.add('hidden');
            }

            function logoutUser() {
                savePersistentData();
                state.currentUser = null;
                try {
                    localStorage.removeItem(SESSION_STORAGE_KEY);
                } catch (e) {}
                loadPersistentData();
                updateAccountUI();
                syncToggleButtons();
                prepareRound();
            }

            // --- サウンドエンジン (Web Audio API) ---
            const audio = {
                ctx: null,
                ensure() {
                    if (!this.ctx) {
                        const AudioCtx = window.AudioContext || window.webkitAudioContext;
                        if (AudioCtx) this.ctx = new AudioCtx();
                    }
                    if (this.ctx && this.ctx.state === 'suspended') {
                        this.ctx.resume().catch(() => {});
                    }
                },
                playSuccess(stage) {
                    if (state.isMuted) return;
                    this.ensure();
                    if (!this.ctx) return;
                    const now = this.ctx.currentTime;
                    const baseFreq = 330 * Math.pow(1.06, stage);
                    [1, 1.5].forEach((mult, idx) => {
                        const osc = this.ctx.createOscillator();
                        const gain = this.ctx.createGain();
                        osc.type = 'sine';
                        osc.frequency.setValueAtTime(baseFreq * mult, now + idx * 0.03);
                        gain.gain.setValueAtTime(0.08, now + idx * 0.03);
                        gain.gain.exponentialRampToValueAtTime(0.001, now + 0.28 + idx * 0.03);
                        osc.connect(gain);
                        gain.connect(this.ctx.destination);
                        osc.start(now + idx * 0.03);
                        osc.stop(now + 0.3 + idx * 0.03);
                    });
                },
                playSakibare() {
                    if (state.isMuted) return;
                    this.ensure();
                    if (!this.ctx) return;
                    const now = this.ctx.currentTime;
                    const osc = this.ctx.createOscillator();
                    const gain = this.ctx.createGain();
                    osc.type = 'triangle';
                    osc.frequency.setValueAtTime(1480, now);
                    osc.frequency.exponentialRampToValueAtTime(2200, now + 0.14);
                    gain.gain.setValueAtTime(0.14, now);
                    gain.gain.exponentialRampToValueAtTime(0.001, now + 0.28);
                    osc.connect(gain);
                    gain.connect(this.ctx.destination);
                    osc.start(now);
                    osc.stop(now + 0.3);
                },
                playFail() {
                    if (state.isMuted) return;
                    this.ensure();
                    if (!this.ctx) return;
                    const now = this.ctx.currentTime;
                    const osc = this.ctx.createOscillator();
                    const gain = this.ctx.createGain();
                    osc.type = 'sine';
                    osc.frequency.setValueAtTime(190, now);
                    osc.frequency.exponentialRampToValueAtTime(75, now + 0.26);
                    gain.gain.setValueAtTime(0.1, now);
                    gain.gain.exponentialRampToValueAtTime(0.001, now + 0.28);
                    osc.connect(gain);
                    gain.connect(this.ctx.destination);
                    osc.start(now);
                    osc.stop(now + 0.3);
                },
                playVictory() {
                    if (state.isMuted) return;
                    this.ensure();
                    if (!this.ctx) return;
                    const now = this.ctx.currentTime;
                    [523.25, 659.25, 783.99, 1046.5].forEach((freq, i) => {
                        const osc = this.ctx.createOscillator();
                        const gain = this.ctx.createGain();
                        osc.type = 'triangle';
                        osc.frequency.setValueAtTime(freq, now + i * 0.08);
                        gain.gain.setValueAtTime(0.12, now + i * 0.08);
                        gain.gain.exponentialRampToValueAtTime(0.001, now + i * 0.08 + 0.6);
                        osc.connect(gain);
                        gain.connect(this.ctx.destination);
                        osc.start(now + i * 0.08);
                        osc.stop(now + i * 0.08 + 0.65);
                    });
                }
            };

            // --- 背景パーティクル＆突破バースト演出 ---
            let spawnBurstFn = null;

            function initParticles() {
                const canvas = document.getElementById('particleCanvas');
                if (!canvas) return;
                const ctx = canvas.getContext('2d');
                let w = (canvas.width = window.innerWidth);
                let h = (canvas.height = window.innerHeight);
                window.addEventListener('resize', () => {
                    w = canvas.width = window.innerWidth;
                    h = canvas.height = window.innerHeight;
                });

                const dots = Array.from({ length: 45 }, () => ({
                    x: Math.random() * w,
                    y: Math.random() * h,
                    r: Math.random() * 1.8 + 0.5,
                    vx: (Math.random() - 0.5) * 0.35,
                    vy: -Math.random() * 0.45 - 0.1,
                    hue: Math.random() < 0.5 ? 190 : 155
                }));

                function tick() {
                    ctx.clearRect(0, 0, w, h);
                    const isSanctuary = state.currentStage >= 8;
                    const isNebula = state.currentStage >= 4 && state.currentStage < 8;
                    const speedMult = isSanctuary ? 2.4 : isNebula ? 1.5 : 1.0;

                    dots.forEach((d) => {
                        d.x += d.vx * speedMult;
                        d.y += d.vy * speedMult;
                        if (d.y < -10) d.y = h + 10;
                        if (d.x < -10) d.x = w + 10;
                        if (d.x > w + 10) d.x = -10;

                        let renderHue = d.hue;
                        let renderLight = 70;
                        let renderAlpha = 0.35;
                        let renderRadius = d.r;

                        if (isSanctuary) {
                            renderHue = d.hue === 190 ? 45 : 36;
                            renderLight = 78;
                            renderAlpha = 0.62;
                            renderRadius = d.r * 1.35;
                        } else if (isNebula) {
                            renderHue = d.hue === 190 ? 275 : 315;
                            renderLight = 72;
                            renderAlpha = 0.48;
                            renderRadius = d.r * 1.15;
                        }

                        ctx.beginPath();
                        ctx.arc(d.x, d.y, renderRadius, 0, Math.PI * 2);
                        ctx.fillStyle = `hsla(${renderHue}, 95%, ${renderLight}%, ${renderAlpha})`;
                        ctx.fill();
                    });
                    requestAnimationFrame(tick);
                }
                tick();
            }

            function initBurstCanvas() {
                const canvas = document.getElementById('burstCanvas');
                if (!canvas) return;
                const ctx = canvas.getContext('2d');
                let w = (canvas.width = window.innerWidth);
                let h = (canvas.height = window.innerHeight);
                window.addEventListener('resize', () => {
                    w = canvas.width = window.innerWidth;
                    h = canvas.height = window.innerHeight;
                });

                let particles = [];
                spawnBurstFn = function (x, y, hue) {
                    for (let i = 0; i < 26; i++) {
                        const ang = (Math.PI * 2 * i) / 26 + Math.random() * 0.2;
                        const spd = 2.2 + Math.random() * 4.5;
                        particles.push({
                            x,
                            y,
                            vx: Math.cos(ang) * spd,
                            vy: Math.sin(ang) * spd,
                            life: 1,
                            hue
                        });
                    }
                };

                function tick() {
                    ctx.clearRect(0, 0, w, h);
                    particles = particles.filter((p) => p.life > 0.02);
                    particles.forEach((p) => {
                        p.x += p.vx;
                        p.y += p.vy;
                        p.vx *= 0.94;
                        p.vy *= 0.94;
                        p.life *= 0.92;
                        ctx.beginPath();
                        ctx.arc(p.x, p.y, 2.8 * p.life, 0, Math.PI * 2);
                        ctx.fillStyle = `hsla(${p.hue}, 100%, 68%, ${p.life})`;
                        ctx.fill();
                    });
                    requestAnimationFrame(tick);
                }
                tick();
            }

            // --- 13ステッププログレスバー初期化 ---
            function initStepIndicators() {
                els.stepIndicators.innerHTML = '';
                for (let i = 0; i < MAX_STAGE; i++) {
                    const div = document.createElement('div');
                    div.className = 'h-1.5 sm:h-2 rounded-full bg-slate-800/90 transition-all duration-300';
                    els.stepIndicators.appendChild(div);
                }
            }

            function updateUI() {
                const denom = Math.pow(2, state.currentStage);
                const nextStageNum = Math.min(state.currentStage + 1, MAX_STAGE);
                els.probDenominatorDisplay.textContent = denom.toLocaleString();
                els.bestRecordDisplay.textContent = state.bestStage;
                els.attemptsDisplay.textContent = state.attempts.toLocaleString();
                if (els.homeBestDisplay) els.homeBestDisplay.textContent = `${state.bestStage} / 13`;
                if (els.homeAttemptsDisplay) els.homeAttemptsDisplay.textContent = `${state.attempts.toLocaleString()} 回目`;
                els.stageHeaderLabel.textContent = `第 ${nextStageNum} の門`;
                els.stageNumBadge.textContent = nextStageNum;
                els.stageTitleDisplay.textContent = STAGE_TITLES[nextStageNum - 1] || `第 ${nextStageNum} の門`;

                document.body.classList.remove('tension-mid', 'tension-high', 'fever-tier-1', 'fever-tier-2', 'fever-tier-3', 'realm-nebula', 'realm-sanctuary');
                if (state.currentStage >= 8) {
                    document.body.classList.add('realm-sanctuary');
                    if (els.mandalaWrapper) els.mandalaWrapper.style.opacity = '0.38';
                } else if (state.currentStage >= 4) {
                    document.body.classList.add('realm-nebula');
                    if (els.mandalaWrapper) els.mandalaWrapper.style.opacity = '0.28';
                } else {
                    if (els.mandalaWrapper) els.mandalaWrapper.style.opacity = '0.20';
                }

                if (state.currentStage >= 10) document.body.classList.add('tension-high');
                else if (state.currentStage >= 7) document.body.classList.add('tension-mid');

                if (state.currentStage >= 9) document.body.classList.add('fever-tier-3');
                else if (state.currentStage >= 5) document.body.classList.add('fever-tier-2');
                else if (state.currentStage >= 3) document.body.classList.add('fever-tier-1');

                const steps = els.stepIndicators.children;
                for (let i = 0; i < MAX_STAGE; i++) {
                    const step = steps[i];
                    if (!step) continue;
                    if (i < state.currentStage) {
                        step.className = 'h-1.5 sm:h-2 rounded-full bg-gradient-to-r from-cyan-400 to-emerald-400 shadow-[0_0_8px_rgba(0,255,157,0.6)] transition-all duration-300';
                    } else if (i === state.currentStage) {
                        step.className = 'h-1.5 sm:h-2 rounded-full bg-amber-300/90 animate-pulse transition-all duration-300';
                    } else {
                        step.className = 'h-1.5 sm:h-2 rounded-full bg-slate-800/90 transition-all duration-300';
                    }
                }

                // 神託バッジ表示
                els.blueGateBtn.classList.toggle('oracle-blessed', state.lastOmikujiGate === 'blue');
                els.greenGateBtn.classList.toggle('oracle-blessed', state.lastOmikujiGate === 'green');
                els.blueOracleBadge.classList.toggle('hidden', state.lastOmikujiGate !== 'blue');
                els.greenOracleBadge.classList.toggle('hidden', state.lastOmikujiGate !== 'green');

                // 直近正解履歴
                if (state.recentHistory.length === 0) {
                    els.recentHistoryBar.innerHTML = '<span class="text-[11px] text-slate-500">--</span>';
                } else {
                    els.recentHistoryBar.innerHTML = state.recentHistory
                        .map((g) => `<span class="text-xs leading-none">${g === 'blue' ? '🔵' : '🟢'}</span>`)
                        .join('');
                }
            }

            function prepareRound() {
                state.correctGate = Math.random() < 0.5 ? 'blue' : 'green';
                state.isLocked = false;
                els.blueGateBtn.classList.remove('gate-open', 'disabled');
                els.greenGateBtn.classList.remove('gate-open', 'disabled');
                updateUI();
            }

            function triggerSakibareEffect() {
                audio.playSakibare();
                els.sakibareFlash.style.opacity = '1';
                setTimeout(() => {
                    els.sakibareFlash.style.opacity = '0';
                }, 220);
            }

            function handleGateChoice(chosenGate) {
                if (state.isLocked) return;
                state.isLocked = true;
                els.blueGateBtn.classList.add('disabled');
                els.greenGateBtn.classList.add('disabled');

                const isCorrect = chosenGate === state.correctGate;
                const actualCorrect = state.correctGate;

                state.totalPicks++;
                if (chosenGate === 'blue') state.bluePicks++;
                else state.greenPicks++;

                state.recentHistory.push(actualCorrect);
                if (state.recentHistory.length > 10) state.recentHistory.shift();

                state.lastOmikujiGate = null;

                const targetBtn = chosenGate === 'blue' ? els.blueGateBtn : els.greenGateBtn;
                targetBtn.classList.add('gate-open');

                const rect = targetBtn.getBoundingClientRect();
                const cx = rect.left + rect.width / 2;
                const cy = rect.top + rect.height / 2;

                const stepDelay = state.turboMode ? 75 : 340;

                if (isCorrect) {
                    state.totalWins++;
                    state.currentStage++;
                    state.stageReachCounts[state.currentStage] = (state.stageReachCounts[state.currentStage] || 0) + 1;
                    if (state.currentStage > state.bestStage) {
                        state.bestStage = state.currentStage;
                    }
                    savePersistentData();

                    if (state.sakibareMode && Math.random() < 0.24) {
                        triggerSakibareEffect();
                    }

                    if (spawnBurstFn) {
                        spawnBurstFn(cx, cy, chosenGate === 'blue' ? 190 : 150);
                    }

                    if (state.currentStage >= MAX_STAGE) {
                        audio.playVictory();
                        updateUI();
                        setTimeout(() => {
                            els.modalAttempts.textContent = `${state.attempts.toLocaleString()} 回`;
                            els.modalTotalPicks.textContent = `${state.totalPicks.toLocaleString()} 扉`;
                            els.victoryModal.classList.remove('hidden');
                            els.victoryModal.classList.add('flex');
                        }, 420);
                        return;
                    }

                    audio.playSuccess(state.currentStage);
                    updateUI();
                    setTimeout(prepareRound, stepDelay);
                } else {
                    audio.playFail();
                    els.errorFlash.style.opacity = '1';
                    els.mainStageArea.classList.remove('void-reset-anim');
                    void els.mainStageArea.offsetWidth;
                    els.mainStageArea.classList.add('void-reset-anim');

                    setTimeout(() => {
                        els.errorFlash.style.opacity = '0';
                    }, Math.min(260, stepDelay + 120));

                    state.currentStage = 0;
                    state.attempts++;
                    savePersistentData();
                    updateUI();

                    setTimeout(prepareRound, stepDelay + 80);
                }
            }

            // --- 2択おみくじ ---
            function drawTwoGateOmikuji() {
                state.omikujiCount++;
                const pick = Math.random() < 0.5 ? 'blue' : 'green';
                state.lastOmikujiGate = pick;
                savePersistentData();
                updateUI();

                els.omikujiDrawCount.textContent = state.omikujiCount.toLocaleString();
                if (pick === 'blue') {
                    els.omikujiResultBox.className = 'my-4 py-5 px-4 rounded-xl border border-cyan-500/60 bg-cyan-950/30 flex flex-col items-center justify-center';
                    els.omikujiGateIcon.textContent = '🔵';
                    els.omikujiGateName.textContent = '蒼穹の門';
                    els.omikujiGateName.className = 'text-xl font-bold tracking-wider text-cyan-200';
                    els.omikujiApplyGateBtn.className = 'w-full py-2.5 rounded-xl bg-cyan-600 hover:bg-cyan-500 text-white font-bold text-sm cursor-pointer transition-colors';
                } else {
                    els.omikujiResultBox.className = 'my-4 py-5 px-4 rounded-xl border border-emerald-500/60 bg-emerald-950/30 flex flex-col items-center justify-center';
                    els.omikujiGateIcon.textContent = '🟢';
                    els.omikujiGateName.textContent = '翡翠の門';
                    els.omikujiGateName.className = 'text-xl font-bold tracking-wider text-emerald-200';
                    els.omikujiApplyGateBtn.className = 'w-full py-2.5 rounded-xl bg-emerald-600 hover:bg-emerald-500 text-white font-bold text-sm cursor-pointer transition-colors';
                }

                els.omikujiModal.classList.remove('hidden');
                els.omikujiModal.classList.add('flex');
            }

            // --- 統計モーダル描画 ---
            function renderStatsModal() {
                const bestDenom = Math.pow(2, state.bestStage).toLocaleString();
                els.statModalBest.textContent = `${state.bestStage}門 (1/${bestDenom})`;

                const winRate = state.totalPicks > 0 ? ((state.totalWins / state.totalPicks) * 100).toFixed(2) : '0.00';
                els.statModalWinRate.textContent = `${winRate}%`;
                els.statModalCounts.textContent = `${state.attempts.toLocaleString()}回 / ${state.totalPicks.toLocaleString()}扉`;

                const bluePct = state.totalPicks > 0 ? Math.round((state.bluePicks / state.totalPicks) * 100) : 50;
                const greenPct = 100 - bluePct;
                els.statModalGateRatio.textContent = `${bluePct}% / ${greenPct}%`;

                const maxCount = Math.max(1, ...state.stageReachCounts.slice(1));
                let html = '';
                for (let s = 1; s <= MAX_STAGE; s++) {
                    const cnt = state.stageReachCounts[s] || 0;
                    const widthPct = Math.round((cnt / maxCount) * 100);
                    html += `
                        <div class="flex items-center gap-2 text-[11px]">
                            <span class="w-12 text-slate-400 font-cinzel">第${s}門</span>
                            <div class="flex-1 h-2 rounded-full bg-slate-800 overflow-hidden">
                                <div class="h-full bg-gradient-to-r from-cyan-400 to-emerald-400" style="width: ${widthPct}%"></div>
                            </div>
                            <span class="w-10 text-right text-slate-300 font-cinzel">${cnt}</span>
                        </div>
                    `;
                }
                els.stageDistributionList.innerHTML = html;
            }

            // --- ながら刺激ワイプ（4モード） ---
            const NAGARA_LABELS = ['1/4 GROW', '2/4 RUN', '3/4 BUBBLE', '4/4 HYPNO'];

            function syncNagaraUI() {
                els.nagaraModeLabel.textContent = NAGARA_LABELS[state.nagaraVariant % 4];
                if (state.nagaraMode) {
                    els.nagaraWipeContainer.classList.remove('hidden');
                    els.nagaraToggleBtn.className = 'px-2.5 py-1.5 rounded-lg bg-fuchsia-950/80 border border-fuchsia-500/70 text-fuchsia-200 cursor-pointer transition-all';
                } else {
                    els.nagaraWipeContainer.classList.add('hidden');
                    els.nagaraToggleBtn.className = 'px-2.5 py-1.5 rounded-lg bg-slate-900/90 border border-slate-700/70 text-slate-400 cursor-pointer transition-all';
                }
            }

            function initNagaraWipe() {
                const canvas = els.nagaraCanvas;
                if (!canvas) return;
                canvas.width = 140;
                canvas.height = 140;
                const ctx = canvas.getContext('2d');

                const ball = { x: 70, y: 70, vx: 2.6, vy: 2.1, r: 9, hue: 190 };
                let trail = [];
                let sparks = [];
                let obstacles = [];
                let runnerLane = 1;
                let runnerY = 0;
                let runnerVy = 0;
                let bubbles = [];
                let spinAngle = 0;

                els.nagaraWipeContainer.addEventListener('click', () => {
                    state.nagaraVariant = (state.nagaraVariant + 1) % 4;
                    syncNagaraUI();
                    savePersistentData();
                });

                function loop() {
                    if (state.nagaraMode) {
                        ctx.fillStyle = 'rgba(2, 6, 23, 0.28)';
                        ctx.fillRect(0, 0, 140, 140);

                        if (state.nagaraVariant === 0) {
                            // 1/4 GROW-BALL
                            ball.x += ball.vx;
                            ball.y += ball.vy;
                            let bounced = false;
                            if (ball.x - ball.r < 4) { ball.x = 4 + ball.r; ball.vx *= -1; bounced = true; }
                            if (ball.x + ball.r > 136) { ball.x = 136 - ball.r; ball.vx *= -1; bounced = true; }
                            if (ball.y - ball.r < 4) { ball.y = 4 + ball.r; ball.vy *= -1; bounced = true; }
                            if (ball.y + ball.r > 136) { ball.y = 136 - ball.r; ball.vy *= -1; bounced = true; }

                            if (bounced) {
                                ball.hue = (ball.hue + 32) % 360;
                                ball.r += 2.2;
                                for (let i = 0; i < 6; i++) {
                                    sparks.push({
                                        x: ball.x,
                                        y: ball.y,
                                        vx: (Math.random() - 0.5) * 4,
                                        vy: (Math.random() - 0.5) * 4,
                                        life: 1,
                                        hue: ball.hue
                                    });
                                }
                                if (ball.r > 42) {
                                    ball.r = 9;
                                    for (let i = 0; i < 18; i++) {
                                        const a = (Math.PI * 2 * i) / 18;
                                        sparks.push({ x: ball.x, y: ball.y, vx: Math.cos(a) * 4.5, vy: Math.sin(a) * 4.5, life: 1, hue: ball.hue });
                                    }
                                }
                            }

                            trail.push({ x: ball.x, y: ball.y, r: ball.r, hue: ball.hue });
                            if (trail.length > 8) trail.shift();
                            trail.forEach((t, idx) => {
                                ctx.beginPath();
                                ctx.arc(t.x, t.y, t.r * ((idx + 1) / trail.length) * 0.85, 0, Math.PI * 2);
                                ctx.fillStyle = `hsla(${t.hue}, 95%, 60%, 0.16)`;
                                ctx.fill();
                            });

                            ctx.beginPath();
                            ctx.arc(ball.x, ball.y, ball.r, 0, Math.PI * 2);
                            ctx.fillStyle = `hsl(${ball.hue}, 95%, 62%)`;
                            ctx.fill();

                            sparks = sparks.filter((s) => s.life > 0.05);
                            sparks.forEach((s) => {
                                s.x += s.vx;
                                s.y += s.vy;
                                s.life *= 0.9;
                                ctx.fillStyle = `hsla(${s.hue}, 100%, 70%, ${s.life})`;
                                ctx.fillRect(s.x, s.y, 2.5, 2.5);
                            });
                        } else if (state.nagaraVariant === 1) {
                            // 2/4 NEON-RUN
                            const lanes = [35, 70, 105];
                            const spd = 2.8 + state.currentStage * 0.25;
                            ctx.strokeStyle = 'rgba(56, 189, 248, 0.25)';
                            ctx.lineWidth = 1;
                            [52, 88].forEach((lx) => {
                                ctx.beginPath();
                                ctx.moveTo(lx, 0);
                                ctx.lineTo(lx, 140);
                                ctx.stroke();
                            });

                            if (Math.random() < 0.045) {
                                obstacles.push({
                                    lane: Math.floor(Math.random() * 3),
                                    y: -12,
                                    isCoin: Math.random() < 0.45
                                });
                            }

                            obstacles.forEach((o) => {
                                o.y += spd;
                                if (!o.isCoin && o.y > 75 && o.y < 105 && o.lane === runnerLane) {
                                    runnerLane = (runnerLane + 1 + Math.floor(Math.random() * 2)) % 3;
                                    if (runnerY === 0) runnerVy = -4.5;
                                }
                            });
                            obstacles = obstacles.filter((o) => o.y < 155);

                            runnerY += runnerVy;
                            if (runnerY < 0) runnerVy += 0.35;
                            else { runnerY = 0; runnerVy = 0; }

                            obstacles.forEach((o) => {
                                const ox = lanes[o.lane];
                                if (o.isCoin) {
                                    ctx.beginPath();
                                    ctx.arc(ox, o.y, 5, 0, Math.PI * 2);
                                    ctx.fillStyle = '#fbbf24';
                                    ctx.fill();
                                } else {
                                    ctx.fillStyle = '#f43f5e';
                                    ctx.fillRect(ox - 9, o.y - 6, 18, 12);
                                }
                            });

                            const rx = lanes[runnerLane];
                            ctx.beginPath();
                            ctx.arc(rx, 114 + runnerY * 0.4, 8, 0, Math.PI * 2);
                            ctx.fillStyle = '#22d3ee';
                            ctx.fill();
                        } else if (state.nagaraVariant === 2) {
                            // 3/4 BUBBLE-POP
                            if (bubbles.length < 14 && Math.random() < 0.14) {
                                bubbles.push({
                                    x: 18 + Math.random() * 104,
                                    y: 22 + Math.random() * 100,
                                    r: 2,
                                    maxR: 12 + Math.random() * 14,
                                    hue: Math.floor(Math.random() * 360)
                                });
                            }
                            bubbles.forEach((b) => {
                                b.r += 0.45;
                                ctx.beginPath();
                                ctx.arc(b.x, b.y, b.r, 0, Math.PI * 2);
                                ctx.strokeStyle = `hsla(${b.hue}, 95%, 65%, 0.85)`;
                                ctx.lineWidth = 2;
                                ctx.stroke();
                                if (b.r >= b.maxR) {
                                    for (let i = 0; i < 8; i++) {
                                        const a = (Math.PI * 2 * i) / 8;
                                        sparks.push({ x: b.x, y: b.y, vx: Math.cos(a) * 3, vy: Math.sin(a) * 3, life: 1, hue: b.hue });
                                    }
                                }
                            });
                            bubbles = bubbles.filter((b) => b.r < b.maxR);

                            sparks = sparks.filter((s) => s.life > 0.05);
                            sparks.forEach((s) => {
                                s.x += s.vx;
                                s.y += s.vy;
                                s.life *= 0.88;
                                ctx.fillStyle = `hsla(${s.hue}, 100%, 70%, ${s.life})`;
                                ctx.fillRect(s.x, s.y, 2, 2);
                            });
                        } else {
                            // 4/4 HYPNO-SPIN
                            spinAngle += 0.04 + state.currentStage * 0.015;
                            ctx.save();
                            ctx.translate(70, 70);
                            for (let i = 0; i < 6; i++) {
                                ctx.rotate(spinAngle * 0.25 + (Math.PI / 3) * i);
                                ctx.strokeStyle = `hsla(${(spinAngle * 60 + i * 55) % 360}, 95%, 65%, 0.75)`;
                                ctx.lineWidth = 1.6;
                                ctx.strokeRect(-26 + i * 3, -26 + i * 3, 52 - i * 6, 52 - i * 6);
                            }
                            ctx.restore();
                        }
                    }
                    requestAnimationFrame(loop);
                }
                loop();
            }

            // --- トグル表示同期 ---
            function syncToggleButtons() {
                els.soundIcon.textContent = state.isMuted ? '🔇' : '🔊';

                els.turboToggleBtn.className = state.turboMode
                    ? 'px-2.5 py-1.5 rounded-lg bg-amber-950/80 border border-amber-500/70 text-amber-200 cursor-pointer transition-all'
                    : 'px-2.5 py-1.5 rounded-lg bg-slate-900/90 border border-slate-700/70 text-slate-400 cursor-pointer transition-all';

                els.sakibareToggleBtn.className = state.sakibareMode
                    ? 'px-2.5 py-1.5 rounded-lg bg-rose-950/80 border border-rose-500/70 text-rose-200 cursor-pointer transition-all'
                    : 'px-2.5 py-1.5 rounded-lg bg-slate-900/90 border border-slate-700/70 text-slate-400 cursor-pointer transition-all';

                syncNagaraUI();
            }

            // --- コントロール初期化 ---
            function initGameControls() {
                // ログイン・新規登録コントロール
                els.homeAuthActionBtn.addEventListener('click', () => {
                    if (state.currentUser) {
                        logoutUser();
                    } else {
                        openAuthModal('login');
                    }
                });
                els.headerAccountBtn.addEventListener('click', () => {
                    openAuthModal('login');
                });
                els.closeAuthBtn.addEventListener('click', closeAuthModal);
                els.authTabLogin.addEventListener('click', () => setAuthMode('login'));
                els.authTabRegister.addEventListener('click', () => setAuthMode('register'));
                els.guestLoginBtn.addEventListener('click', () => {
                    if (state.currentUser) {
                        logoutUser();
                    }
                    closeAuthModal();
                });

                els.authForm.addEventListener('submit', (e) => {
                    e.preventDefault();
                    const username = els.authUsernameInput.value.trim();
                    const password = els.authPasswordInput.value;

                    if (username.length < 2) {
                        showAuthFeedback('挑戦者名は2文字以上で入力してください。', true);
                        return;
                    }
                    if (password.length < 4) {
                        showAuthFeedback('合言葉は4文字以上で入力してください。', true);
                        return;
                    }

                    const accounts = getAllAccounts();
                    if (state.authMode === 'register') {
                        if (accounts[username]) {
                            showAuthFeedback('その挑戦者名は既に刻印されています。別の名前をお選びください。', true);
                            return;
                        }
                        // 新規登録時は現在のゲスト戦績を引き継いでアカウント作成
                        accounts[username] = {
                            password: password,
                            createdAt: Date.now(),
                            stats: buildSerializableStats()
                        };
                        saveAllAccounts(accounts);
                        state.currentUser = username;
                        try { localStorage.setItem(SESSION_STORAGE_KEY, username); } catch (err) {}
                        updateAccountUI();
                        showAuthFeedback(`「${username}」の魂を刻印しました！`, false);
                        setTimeout(() => {
                            closeAuthModal();
                            updateUI();
                        }, 550);
                    } else {
                        const account = accounts[username];
                        if (!account || account.password !== password) {
                            showAuthFeedback('挑戦者名または合言葉が一致しません。', true);
                            return;
                        }
                        state.currentUser = username;
                        try { localStorage.setItem(SESSION_STORAGE_KEY, username); } catch (err) {}
                        applyStatsData(account.stats);
                        updateAccountUI();
                        syncToggleButtons();
                        prepareRound();
                        showAuthFeedback(`おかえりなさい、${username}！`, false);
                        setTimeout(() => {
                            closeAuthModal();
                        }, 500);
                    }
                });

                els.startGameBtn.addEventListener('click', () => {
                    audio.ensure();
                    els.homeScreen.classList.add('opacity-0', 'pointer-events-none');
                    setTimeout(() => {
                        els.homeScreen.classList.add('hidden');
                    }, 450);
                });

                els.backToHomeBtn.addEventListener('click', () => {
                    updateUI();
                    els.homeScreen.classList.remove('hidden');
                    requestAnimationFrame(() => {
                        els.homeScreen.classList.remove('opacity-0', 'pointer-events-none');
                    });
                });

                els.homeOmikujiBtn.addEventListener('click', drawTwoGateOmikuji);
                els.homeStatsBtn.addEventListener('click', () => {
                    renderStatsModal();
                    els.socialModal.classList.remove('hidden');
                    els.socialModal.classList.add('flex');
                });

                els.blueGateBtn.addEventListener('click', () => handleGateChoice('blue'));
                els.greenGateBtn.addEventListener('click', () => handleGateChoice('green'));

                // キーボード操作 (←/A で青、→/D で緑)
                window.addEventListener('keydown', (e) => {
                    if (
                        !els.authScreen.classList.contains('hidden') ||
                        !els.homeScreen.classList.contains('hidden') ||
                        !els.omikujiModal.classList.contains('hidden') ||
                        !els.socialModal.classList.contains('hidden') ||
                        !els.victoryModal.classList.contains('hidden')
                    ) {
                        return;
                    }
                    if (e.key === 'ArrowLeft' || e.key === 'a' || e.key === 'A') {
                        handleGateChoice('blue');
                    } else if (e.key === 'ArrowRight' || e.key === 'd' || e.key === 'D') {
                        handleGateChoice('green');
                    }
                });

                // スマホ左右スワイプ操作
                let touchStartX = null;
                let touchStartY = null;
                els.mainStageArea.addEventListener('touchstart', (e) => {
                    if (e.touches && e.touches.length === 1) {
                        touchStartX = e.touches[0].clientX;
                        touchStartY = e.touches[0].clientY;
                    }
                }, { passive: true });

                els.mainStageArea.addEventListener('touchend', (e) => {
                    if (touchStartX === null || !e.changedTouches || e.changedTouches.length === 0) return;
                    const dx = e.changedTouches[0].clientX - touchStartX;
                    const dy = e.changedTouches[0].clientY - touchStartY;
                    touchStartX = null;
                    touchStartY = null;
                    if (Math.abs(dx) > 48 && Math.abs(dx) > Math.abs(dy) * 1.4) {
                        handleGateChoice(dx < 0 ? 'blue' : 'green');
                    }
                }, { passive: true });

                // サウンド切替
                els.soundToggleBtn.addEventListener('click', () => {
                    state.isMuted = !state.isMuted;
                    syncToggleButtons();
                    savePersistentData();
                });

                // 爆速モード切替
                els.turboToggleBtn.addEventListener('click', () => {
                    state.turboMode = !state.turboMode;
                    syncToggleButtons();
                    savePersistentData();
                });

                // 先バレモード切替
                els.sakibareToggleBtn.addEventListener('click', () => {
                    state.sakibareMode = !state.sakibareMode;
                    syncToggleButtons();
                    savePersistentData();
                });

                // ながらワイプ切替
                els.nagaraToggleBtn.addEventListener('click', () => {
                    state.nagaraMode = !state.nagaraMode;
                    syncToggleButtons();
                    savePersistentData();
                });

                // おみくじモーダル
                els.omikujiBtn.addEventListener('click', drawTwoGateOmikuji);
                els.omikujiRedrawBtn.addEventListener('click', drawTwoGateOmikuji);
                els.omikujiCloseBtn.addEventListener('click', () => {
                    els.omikujiModal.classList.add('hidden');
                    els.omikujiModal.classList.remove('flex');
                });
                els.omikujiApplyGateBtn.addEventListener('click', () => {
                    const chosen = state.lastOmikujiGate;
                    els.omikujiModal.classList.add('hidden');
                    els.omikujiModal.classList.remove('flex');
                    if (!els.homeScreen.classList.contains('hidden')) {
                        els.homeScreen.classList.add('opacity-0', 'pointer-events-none');
                        setTimeout(() => els.homeScreen.classList.add('hidden'), 350);
                    }
                    if (chosen === 'blue' || chosen === 'green') {
                        handleGateChoice(chosen);
                    }
                });

                // 統計モーダル
                els.openSocialModalBtn.addEventListener('click', () => {
                    renderStatsModal();
                    els.socialModal.classList.remove('hidden');
                    els.socialModal.classList.add('flex');
                });
                els.closeSocialModalBtn.addEventListener('click', () => {
                    els.socialModal.classList.add('hidden');
                    els.socialModal.classList.remove('flex');
                });
                els.resetStatsBtn.addEventListener('click', () => {
                    state.bestStage = 0;
                    state.attempts = 1;
                    state.totalPicks = 0;
                    state.totalWins = 0;
                    state.bluePicks = 0;
                    state.greenPicks = 0;
                    state.stageReachCounts = new Array(MAX_STAGE + 1).fill(0);
                    state.recentHistory = [];
                    savePersistentData();
                    updateUI();
                    renderStatsModal();
                });

                // 1/8192 完全制覇後の再挑戦
                els.playAgainBtn.addEventListener('click', () => {
                    els.victoryModal.classList.add('hidden');
                    els.victoryModal.classList.remove('flex');
                    state.currentStage = 0;
                    state.attempts++;
                    savePersistentData();
                    prepareRound();
                });
            }

            // --- 起動処理 ---
            loadPersistentData();
            updateAccountUI();
            initStepIndicators();
            initParticles();
            initBurstCanvas();
            initNagaraWipe();
            initGameControls();
            syncToggleButtons();
            prepareRound();
        })();
    </script>
</body>
</html>
