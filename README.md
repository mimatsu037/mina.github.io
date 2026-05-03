# mina.github.io
<!DOCTYPE html>
<html lang="ja">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>AI冒頭フックの作り方 - スマホ最適化ガイド</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <script src="https://unpkg.com/lucide@latest"></script>
    <link href="https://fonts.googleapis.com/css2?family=Noto+Sans+JP:wght@400;500;700;900&display=swap" rel="stylesheet">
    <style>
        body {
            font-family: 'Noto Sans JP', sans-serif;
            background-color: #f8fafc;
            color: #1e293b;
            line-height: 1.6;
        }
        .glass-card {
            background: rgba(255, 255, 255, 0.9);
            backdrop-filter: blur(8px);
            border: 1px solid rgba(226, 232, 240, 0.8);
        }
        /* タップターゲットを大きく確保 */
        .touch-target {
            min-height: 48px;
            min-width: 48px;
        }
        /* 動画・画像コンテナのレスポンシブ対応 */
        .media-container {
            position: relative;
            width: 100%;
            background: #000;
            border-radius: 1rem;
            overflow: hidden;
            box-shadow: 0 4px 12px rgba(0,0,0,0.1);
        }
        .iframe-wrapper {
            position: relative;
            padding-top: 177.77%; /* 9:16 aspect ratio */
            width: 100%;
        }
        .iframe-wrapper-landscape {
            position: relative;
            padding-top: 56.25%; /* 16:9 aspect ratio */
            width: 100%;
        }
        .media-container iframe {
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            border: none;
        }
        /* プロンプトエリアの折り返し設定 */
        .prompt-box {
            word-break: break-word;
            white-space: pre-wrap;
        }
    </style>
</head>
<body class="pb-20">

    <!-- Top Navigation / Progress -->
    <nav class="sticky top-0 z-50 bg-white/80 backdrop-blur-md border-b border-slate-200 px-4 py-3">
        <div class="max-w-md mx-auto flex justify-between items-center">
            <span class="font-black text-indigo-600 flex items-center gap-1">
                <i data-lucide="sparkles" class="w-5 h-5"></i> AI HOOK GUIDE
            </span>
            <span class="text-xs font-bold text-slate-400">by みな🌼</span>
        </div>
    </nav>

    <main class="max-w-md mx-auto px-4 pt-6 space-y-8">

        <!-- Main Header -->
        <header class="text-center space-y-4">
            <h1 class="text-2xl font-black leading-tight text-slate-900">
                リールの再生数を爆増させる<br>
                <span class="text-indigo-600">「AI冒頭フック」</span>の作り方
            </h1>
            
            <div class="bg-indigo-50 border border-indigo-100 p-4 rounded-2xl text-left">
                <p class="text-sm font-bold text-indigo-900 mb-2">💡 伸びない原因は「冒頭3秒」にあり！</p>
                <p class="text-xs text-indigo-700">内容以前に「指を止める」違和感をAIで作ります。</p>
            </div>

            <!-- Main Preview Video -->
            <div class="media-container mt-6">
                <div class="iframe-wrapper">
                    <iframe src="https://drive.google.com/file/d/16DLWA8oVw1gN-X4yeXzQ-GhfMHlUpGuO/preview"></iframe>
                </div>
            </div>
        </header>

        <!-- Method 1 -->
        <section class="space-y-6">
            <div class="flex items-center gap-3">
                <span class="bg-indigo-600 text-white text-xs font-black px-3 py-1 rounded-full">01</span>
                <h2 class="text-xl font-black">EARTH ZOOM OUT フック</h2>
            </div>
            
            <p class="text-sm text-slate-600">自分の写真から地球まで一気に引いていく、一瞬で目を奪う演出です。</p>

            <!-- Tool Link 1 -->
            <div class="bg-white p-5 rounded-3xl shadow-sm border border-slate-100">
                <div class="flex items-center justify-between mb-4">
                    <span class="text-xs font-bold text-slate-400">使用ツール</span>
                    <span class="text-lg font-black text-indigo-600">Higgsfield</span>
                </div>
                <a href="https://higgsfield.ai/?im_ref=yOwxS7TLmxycTzTWo7V8rx-5UkpQG5Sg00000w0&sharedid=&irpid=5322425&irgwc=1&afsrc=1" 
                   target="_blank" rel="noopener noreferrer"
                   class="touch-target w-full flex items-center justify-center gap-2 bg-indigo-600 hover:bg-indigo-700 text-white font-bold rounded-2xl shadow-lg shadow-indigo-200 transition-all active:scale-95">
                    <i data-lucide="external-link" class="w-5 h-5"></i>
                    Higgsfieldを開く
                </a>
                <p class="text-[10px] text-center text-slate-400 mt-3">※1日1回10credit無料でもらえます✨</p>
            </div>

            <!-- Steps for Method 1 -->
            <div class="space-y-10 pl-2 border-l-2 border-indigo-100 ml-3">
                <div class="relative pl-6">
                    <span class="absolute -left-[13px] top-0 w-6 h-6 bg-indigo-600 text-white text-[10px] flex items-center justify-center rounded-full font-bold">1</span>
                    <h3 class="font-bold text-slate-800">緑のボタンをタップ</h3>
                    <div class="media-container mt-3">
                        <div class="iframe-wrapper-landscape">
                            <iframe src="https://drive.google.com/file/d/1uu_VtdGsAGK0Cpt23SG2muF58kZTywhA/preview"></iframe>
                        </div>
                    </div>
                </div>

                <div class="relative pl-6">
                    <span class="absolute -left-[13px] top-0 w-6 h-6 bg-indigo-600 text-white text-[10px] flex items-center justify-center rounded-full font-bold">2</span>
                    <h3 class="font-bold text-slate-800">Create Videoを選択</h3>
                    <div class="media-container mt-3">
                        <div class="iframe-wrapper-landscape">
                            <iframe src="https://drive.google.com/file/d/1CgpJeaMmE8YSbc4mBmHxMkeepV2_wbBM/preview"></iframe>
                        </div>
                    </div>
                </div>

                <div class="relative pl-6">
                    <span class="absolute -left-[13px] top-0 w-6 h-6 bg-indigo-600 text-white text-[10px] flex items-center justify-center rounded-full font-bold">3</span>
                    <h3 class="font-bold text-slate-800">Modelを「Higgsfield」に</h3>
                    <div class="media-container mt-3">
                        <div class="iframe-wrapper-landscape">
                            <iframe src="https://drive.google.com/file/d/1sRnbjRo6JPKj2flNVRZj92kLf1S0eDa1/preview"></iframe>
                        </div>
                    </div>
                </div>

                <div class="relative pl-6">
                    <span class="absolute -left-[13px] top-0 w-6 h-6 bg-indigo-600 text-white text-[10px] flex items-center justify-center rounded-full font-bold">4</span>
                    <h3 class="font-bold text-slate-800">Effectで「EARTH ZOOM OUT」を選択</h3>
                    <div class="grid grid-cols-2 gap-2 mt-3">
                        <div class="media-container"><div class="iframe-wrapper-landscape"><iframe src="https://drive.google.com/file/d/1dylutLQF1Fkv74nxjhIxz0XlJofA8iQv/preview"></iframe></div></div>
                        <div class="media-container"><div class="iframe-wrapper-landscape"><iframe src="https://drive.google.com/file/d/1BzCL0ILy3ntmeVSIJgOAcO1lgYMkVOg4/preview"></iframe></div></div>
                    </div>
                </div>

                <div class="relative pl-6">
                    <span class="absolute -left-[13px] top-0 w-6 h-6 bg-indigo-600 text-white text-[10px] flex items-center justify-center rounded-full font-bold">5</span>
                    <h3 class="font-bold text-slate-800">画像UP & プロンプト入力</h3>
                    <div class="media-container mt-3">
                        <div class="iframe-wrapper-landscape">
                            <iframe src="https://drive.google.com/file/d/1HDb2P2fyvNu8b-bmnAAWhyQHsz02XP2Z/preview"></iframe>
                        </div>
                    </div>
                </div>
            </div>

            <!-- Prompt Card -->
            <div class="bg-slate-900 rounded-3xl p-6 space-y-4">
                <div class="flex items-center justify-between">
                    <span class="text-indigo-400 font-bold text-xs">ZOOM OUT PROMPT</span>
                    <button onclick="copyToClipboard(this, 'prompt-1')" class="bg-white/10 hover:bg-white/20 text-white text-xs px-3 py-2 rounded-xl flex items-center gap-2">
                        <i data-lucide="copy" class="w-4 h-4"></i> コピー
                    </button>
                </div>
                <div id="prompt-1" class="prompt-box text-slate-300 text-xs font-mono leading-relaxed bg-black/30 p-4 rounded-xl border border-white/5">The scene begins with a woman standing in a bright, modern living room, adorned with lush green plants. The camera suddenly smooths and accelerates upward, swiftly pulling away from her as she smiles. It streaks past the windows, revealing a bustling cityscape outside, then transitions into the open sky, passing through layers of clouds. The expansive view continues, showing the curvature of the Earth, inducing a feeling of awe and insignificance. Lens distortions and a gentle glow play with the lighting, creating a surreal, dreamlike atmosphere as the woman shrinks into a tiny figure, finally vanishing within the vastness of the globe.</div>
            </div>
        </section>

        <!-- Method 2 -->
        <section class="space-y-6 pt-4">
            <div class="flex items-center gap-3">
                <span class="bg-teal-600 text-white text-xs font-black px-3 py-1 rounded-full">02</span>
                <h2 class="text-xl font-black">煙になって瞬間移動フック</h2>
            </div>

            <div class="bg-teal-50 border border-teal-100 p-4 rounded-2xl space-y-2">
                <div class="flex justify-between text-xs"><span class="text-teal-800 font-bold">モデル</span><span class="text-teal-600">Kling</span></div>
                <div class="flex justify-between text-xs"><span class="text-teal-800 font-bold">エフェクト</span><span class="text-teal-600">AIR BENDING</span></div>
            </div>

            <div class="grid grid-cols-1 gap-4">
                <div class="media-container">
                    <div class="iframe-wrapper-landscape">
                        <iframe src="https://drive.google.com/file/d/1ylxK0LUua6SSWHf4SF0J3zMv9ilNqm58/preview"></iframe>
                    </div>
                </div>
                <div class="media-container">
                    <div class="iframe-wrapper-landscape">
                        <iframe src="https://drive.google.com/file/d/1ABIktg4A8OYmJ88bfJJdAv0aKUWmBTp3/preview"></iframe>
                    </div>
                </div>
            </div>
        </section>

        <!-- Method 3 -->
        <section class="space-y-6 pt-4">
            <div class="flex items-center gap-3">
                <span class="bg-rose-600 text-white text-xs font-black px-3 py-1 rounded-full">03</span>
                <h2 class="text-xl font-black">壁が壊れるフック</h2>
            </div>
            
            <p class="text-sm text-slate-600">Geminiの動画生成機能「Veo 3.1」を使って、リアルな物理演算演出を作ります。</p>

            <!-- Tool Link 2 -->
            <div class="bg-white p-5 rounded-3xl shadow-sm border border-slate-100">
                <div class="flex items-center justify-between mb-4">
                    <span class="text-xs font-bold text-slate-400">使用ツール</span>
                    <span class="text-lg font-black text-blue-600">Google Gemini</span>
                </div>
                <a href="https://gemini.google.com/" 
                   target="_blank" rel="noopener noreferrer"
                   class="touch-target w-full flex items-center justify-center gap-2 bg-blue-500 hover:bg-blue-600 text-white font-bold rounded-2xl shadow-lg shadow-blue-200 transition-all active:scale-95">
                    <i data-lucide="sparkles" class="w-5 h-5"></i>
                    Geminiを開く
                </a>
            </div>

            <div class="grid grid-cols-1 gap-4">
                <div class="media-container">
                    <div class="iframe-wrapper-landscape">
                        <iframe src="https://drive.google.com/file/d/15FoLgVRGLqfs5cCn4KCXocNvvzqWe8nR/preview"></iframe>
                    </div>
                </div>
                <div class="media-container">
                    <div class="iframe-wrapper-landscape">
                        <iframe src="https://drive.google.com/file/d/1N_phwT7jMjq4ykZFqVkPIWj27e7Beofq/preview"></iframe>
                    </div>
                </div>
            </div>

            <div class="bg-slate-900 rounded-3xl p-6 space-y-4">
                <div class="flex items-center justify-between">
                    <span class="text-rose-400 font-bold text-xs">WALL BREAK PROMPT</span>
                    <button onclick="copyToClipboard(this, 'prompt-3')" class="bg-white/10 hover:bg-white/20 text-white text-xs px-3 py-2 rounded-xl flex items-center gap-2">
                        <i data-lucide="copy" class="w-4 h-4"></i> コピー
                    </button>
                </div>
                <div id="prompt-3" class="prompt-box text-slate-300 text-xs font-sans leading-relaxed bg-black/30 p-4 rounded-xl border border-white/5">
                    向かって右側の壁がガラガラと崩れるシーンを生成。左側女性の手の横から崩れさせてください。<br><br>
                    【重要】<br>
                    ・元写真の光・背景の室内・家具は維持<br>
                    ・女性は驚かず、平然としている<br>
                    ・粉塵や破片の物理演算もリアルに
                </div>
            </div>
        </section>

        <!-- Final Message -->
        <footer class="bg-indigo-600 rounded-[2.5rem] p-8 text-center text-white space-y-4">
            <i data-lucide="heart" class="w-10 h-10 mx-auto text-pink-300 fill-pink-300"></i>
            <h2 class="text-xl font-black italic">冒頭3秒で世界を変えよう！</h2>
            <p class="text-sm opacity-90">AIを味方につけて、<br>あなたのリールを次のステージへ。応援しています！</p>
        </footer>

    </main>

    <!-- Bottom Copy Alert -->
    <div id="toast" class="fixed bottom-6 left-1/2 -translate-x-1/2 bg-slate-800 text-white px-6 py-3 rounded-full text-sm font-bold shadow-2xl opacity-0 transition-opacity pointer-events-none z-[100]">
        コピーしました！
    </div>

    <script>
        lucide.createIcons();

        function copyToClipboard(button, elementId) {
            const textToCopy = document.getElementById(elementId).innerText;
            const textArea = document.createElement("textarea");
            textArea.value = textToCopy;
            document.body.appendChild(textArea);
            textArea.select();
            
            try {
                document.execCommand('copy');
                showToast();
            } catch (err) {
                console.error('Copy failed', err);
            }
            
            document.body.removeChild(textArea);
        }

        function showToast() {
            const toast = document.getElementById('toast');
            toast.style.opacity = '1';
            setTimeout(() => {
                toast.style.opacity = '0';
            }, 2000);
        }
    </script>
</body>
</html>
