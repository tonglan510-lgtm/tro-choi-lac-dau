a<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Numbers 1-20 Head Tilt Quiz</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <script src="https://cdn.jsdelivr.net/npm/canvas-confetti@1.6.0/dist/confetti.browser.min.js"></script>
    <!-- MediaPipe for Face Tracking -->
    <script src="https://cdn.jsdelivr.net/npm/@mediapipe/tasks-vision@0.10.3"></script>
    <link href="https://fonts.googleapis.com/css2?family=Fredoka+One&family=Quicksand:wght@500;700&display=swap" rel="stylesheet">
    <style>
        body {
            font-family: 'Quicksand', sans-serif;
            background: linear-gradient(135deg, #FFDEE9 0%, #B5FFFC 100%);
            overflow: hidden;
            touch-action: manipulation;
        }
        .title-font { font-family: 'Fredoka One', cursive; }
        .bounce { animation: bounce 2s infinite; }
        @keyframes bounce { 0%, 100% { transform: translateY(0); } 50% { transform: translateY(-10px); } }
        
        .card-enter { animation: slideIn 0.5s cubic-bezier(0.175, 0.885, 0.32, 1.275); }
        @keyframes slideIn { from { opacity: 0; transform: scale(0.8) translateY(50px); } to { opacity: 1; transform: scale(1) translateY(0); } }
        
        .shake { animation: shake 0.5s cubic-bezier(.36,.07,.19,.97) both; }
        @keyframes shake { 10%, 90% { transform: translate3d(-1px, 0, 0); } 20%, 80% { transform: translate3d(2px, 0, 0); } 30%, 50%, 70% { transform: translate3d(-4px, 0, 0); } 40%, 60% { transform: translate3d(4px, 0, 0); } }

        .tilt-left-active { transform: rotate(-10deg) scale(1.1); border-color: #fbbf24 !important; box-shadow: 0 0 40px #fbbf24; }
        .tilt-right-active { transform: rotate(10deg) scale(1.1); border-color: #a855f7 !important; box-shadow: 0 0 40px #a855f7; }
        
        #video-container {
            position: fixed;
            bottom: 20px;
            right: 20px;
            width: 140px;
            height: 100px;
            border-radius: 1rem;
            overflow: hidden;
            border: 4px solid white;
            box-shadow: 0 10px 20px rgba(0,0,0,0.2);
            z-index: 100;
            background: #000;
        }
        #webcam { transform: scaleX(-1); width: 100%; height: 100%; object-fit: cover; }
        
        .feedback-overlay {
            position: fixed; inset: 0; display: flex; align-items: center; justify-content: center;
            z-index: 200; pointer-events: none; opacity: 0; transition: opacity 0.3s;
        }
        .feedback-overlay.active { opacity: 1; }

        .custom-scroll::-webkit-scrollbar { width: 6px; }
        .custom-scroll::-webkit-scrollbar-thumb { background: #cbd5e1; border-radius: 10px; }

        .img-container {
            width: 200px;
            height: 200px;
            margin: 0 auto;
            display: flex;
            align-items: center;
            justify-content: center;
            overflow: hidden;
            border-radius: 1.5rem;
            background: #f8fafc;
        }
    </style>
</head>
<body class="h-screen flex flex-col items-center justify-center p-4">

    <!-- Camera Preview -->
    <div id="video-container">
        <video id="webcam" autoplay playsinline></video>
        <div id="tilt-indicator" class="absolute inset-0 border-4 border-transparent pointer-events-none transition-colors"></div>
    </div>

    <!-- UI Header -->
    <div class="fixed top-6 left-6 right-6 flex justify-between items-center z-40">
        <div class="bg-white/90 backdrop-blur px-6 py-2 rounded-full shadow-lg border-4 border-yellow-400">
            <span id="counter" class="text-2xl font-bold text-orange-500 tracking-tight">Question 1/20</span>
        </div>
        <button onclick="toggleEditor()" class="bg-white/90 p-3 rounded-full shadow-lg border-2 border-gray-200 hover:bg-gray-100 transition-colors">
            ⚙️ Editor
        </button>
        <div class="bg-white/90 backdrop-blur px-6 py-2 rounded-full shadow-lg border-4 border-green-400">
            <span id="score" class="text-2xl font-bold text-green-600">Score: 0</span>
        </div>
    </div>

    <!-- Main Game Area -->
    <main id="game-container" class="w-full max-w-2xl text-center card-enter transition-transform duration-300">
        <div id="question-box" class="bg-white rounded-[3rem] p-8 shadow-2xl border-8 border-white mb-8 relative">
            <div class="absolute -top-6 -right-6 text-4xl bounce">✨</div>
            
            <!-- Question Image -->
            <div class="img-container mb-4 shadow-inner border-2 border-dashed border-gray-200">
                <img id="question-img" src="" alt="Question" class="max-w-full max-h-full object-contain hidden">
                <span id="question-emoji" class="text-8xl">🔢</span>
            </div>

            <h2 id="question-text" class="text-4xl md:text-5xl title-font text-blue-600 mb-2">Number 5</h2>
            <p id="sub-text" class="text-xl text-gray-500 font-bold uppercase tracking-widest">How do you feel about this number?</p>
        </div>

        <!-- Consistent Icon Answers -->
        <div class="flex gap-8 justify-center items-center w-full">
            <div id="choice-0" class="flex-1 bg-white p-8 rounded-3xl shadow-xl border-8 border-transparent transition-all duration-300">
                <span class="block text-sm text-gray-400 mb-2 font-bold uppercase">Tilt Left</span>
                <span class="text-7xl md:text-8xl">😊</span>
                <p class="mt-2 font-bold text-green-500">HAPPY</p>
            </div>
            
            <div id="choice-1" class="flex-1 bg-white p-8 rounded-3xl shadow-xl border-8 border-transparent transition-all duration-300">
                <span class="block text-sm text-gray-400 mb-2 font-bold uppercase">Tilt Right</span>
                <span class="text-7xl md:text-8xl">☹️</span>
                <p class="mt-2 font-bold text-red-500">UPSET</p>
            </div>
        </div>
        <p class="mt-8 text-gray-600 font-bold animate-pulse">Tilt your head Left or Right to choose!</p>
    </main>

    <!-- Question Editor -->
    <div id="editor-modal" class="hidden fixed inset-0 bg-black/60 backdrop-blur-sm z-[150] flex items-center justify-center p-4">
        <div class="bg-white w-full max-w-2xl rounded-[2rem] p-8 shadow-2xl max-h-[80vh] flex flex-col">
            <h2 class="text-3xl title-font text-blue-600 mb-4">Edit Questions</h2>
            <div id="questions-list" class="flex-1 overflow-y-auto pr-4 custom-scroll">
                <!-- Rows injected by JS -->
            </div>
            <div class="flex gap-4 mt-6">
                <button onclick="saveQuestions()" class="flex-1 bg-green-500 text-white font-bold py-4 rounded-2xl hover:bg-green-600 transition-colors">SAVE & RESTART</button>
                <button onclick="toggleEditor()" class="px-8 bg-gray-200 font-bold rounded-2xl">CLOSE</button>
            </div>
        </div>
    </div>

    <!-- Feedback -->
    <div id="correct-overlay" class="feedback-overlay bg-green-500/20">
        <div class="bg-white p-12 rounded-[3rem] shadow-2xl border-8 border-green-500 scale-125">
            <h1 class="text-6xl title-font text-green-600">CHÍNH XÁC! 🌟</h1>
        </div>
    </div>

    <div id="wrong-overlay" class="feedback-overlay bg-red-500/20">
        <div class="bg-white p-12 rounded-[3rem] shadow-2xl border-8 border-red-500">
            <h1 class="text-4xl title-font text-red-600">HÃY CHỌN LẠI NÀO! ❤️</h1>
        </div>
    </div>

    <div id="finish-screen" class="hidden fixed inset-0 bg-white z-[200] flex flex-col items-center justify-center p-8 text-center">
        <h1 class="text-7xl title-font text-pink-500 mb-4">HOÀN THÀNH!</h1>
        <div class="text-9xl title-font text-yellow-400 mb-8" id="final-score-val">0/20</div>
        <button onclick="location.reload()" class="bg-blue-500 text-white text-3xl font-bold px-12 py-6 rounded-full shadow-2xl">CHƠI LẠI</button>
    </div>

    <script type="module">
        import { FaceLandmarker, FilesetResolver } from "https://cdn.jsdelivr.net/npm/@mediapipe/tasks-vision@0.10.3";

        let faceLandmarker;
        const video = document.getElementById("webcam");
        const tiltIndicator = document.getElementById("tilt-indicator");

        // --- Data Handling ---
        // Added 'img' and 'isEmoji' fields. 'correct' 0=Happy, 1=Upset
        let questions = JSON.parse(localStorage.getItem('quiz_questions_v2')) || [
            { q: "Is this number 1?", sub: "Look at the picture!", img: "1️⃣", isEmoji: true, correct: 0 },
            { q: "Is this number 5?", sub: "Does it look right?", img: "5️⃣", isEmoji: true, correct: 0 },
            { q: "Is this a 10?", sub: "Count the zeros!", img: "🔟", isEmoji: true, correct: 0 },
            { q: "Is this 20?", sub: "Check carefully!", img: "2️⃣", isEmoji: true, correct: 1 },
            { q: "Is this 15?", sub: "What do you think?", img: "1️⃣5️⃣", isEmoji: true, correct: 0 },
            // ... generating placeholders for the rest to reach 20
            ...Array.from({length: 15}, (_, i) => ({
                q: `Is this ${i+6}?`,
                sub: "Choose the happy icon for YES!",
                img: "🔢",
                isEmoji: true,
                correct: 0
            }))
        ];

        let currentQuestion = 0;
        let score = 0;
        let isProcessing = false;
        let tiltCooldown = false;

        // --- Editor ---
        window.toggleEditor = () => {
            const modal = document.getElementById('editor-modal');
            if (modal.classList.contains('hidden')) {
                renderEditor();
                modal.classList.remove('hidden');
            } else {
                modal.classList.add('hidden');
            }
        };

        function renderEditor() {
            const list = document.getElementById('questions-list');
            list.innerHTML = questions.map((item, i) => `
                <div class="mb-6 p-4 border-2 border-gray-100 rounded-2xl bg-gray-50">
                    <div class="flex gap-2 items-center mb-2">
                        <span class="font-bold text-blue-500">Q${i+1}:</span>
                        <input type="text" value="${item.q}" onchange="updateQData(${i}, 'q', this.value)" class="flex-1 p-2 border rounded-lg" placeholder="Question Title">
                    </div>
                    <div class="mb-2">
                        <input type="text" value="${item.sub}" onchange="updateQData(${i}, 'sub', this.value)" class="w-full p-2 border rounded-lg text-sm" placeholder="Sub-text/Instruction">
                    </div>
                    <div class="mb-2 flex gap-2">
                        <input type="text" value="${item.img}" onchange="updateQData(${i}, 'img', this.value)" class="flex-1 p-2 border rounded-lg text-sm font-mono" placeholder="Image URL or Emoji">
                        <button onclick="updateQData(${i}, 'isEmoji', ${!item.isEmoji})" class="px-3 rounded-lg text-xs ${item.isEmoji ? 'bg-purple-100 text-purple-600' : 'bg-blue-100 text-blue-600'}">
                            ${item.isEmoji ? 'Emoji Mode' : 'URL Mode'}
                        </button>
                    </div>
                    <div class="text-xs font-bold text-gray-500">Correct Answer: 
                        <button onclick="updateQData(${i}, 'correct', 0)" class="ml-2 px-3 py-1 ${item.correct === 0 ? 'bg-green-500 text-white' : 'bg-gray-200'} rounded-full">😊 Happy</button>
                        <button onclick="updateQData(${i}, 'correct', 1)" class="ml-2 px-3 py-1 ${item.correct === 1 ? 'bg-red-500 text-white' : 'bg-gray-200'} rounded-full">☹️ Upset</button>
                    </div>
                </div>
            `).join('');
        }

        window.updateQData = (index, field, value) => {
            questions[index][field] = value;
            renderEditor();
        };

        window.saveQuestions = () => {
            localStorage.setItem('quiz_questions_v2', JSON.stringify(questions));
            location.reload();
        };

        // --- Game Logic ---
        function loadQuestion() {
            const q = questions[currentQuestion];
            document.getElementById('counter').innerText = `Question ${currentQuestion + 1}/${questions.length}`;
            document.getElementById('question-text').innerText = q.q;
            document.getElementById('sub-text').innerText = q.sub;
            
            const imgEl = document.getElementById('question-img');
            const emojiEl = document.getElementById('question-emoji');

            if (q.isEmoji) {
                imgEl.classList.add('hidden');
                emojiEl.classList.remove('hidden');
                emojiEl.innerText = q.img;
            } else {
                emojiEl.classList.add('hidden');
                imgEl.classList.remove('hidden');
                imgEl.src = q.img;
                imgEl.onerror = () => { emojiEl.classList.remove('hidden'); emojiEl.innerText = '⚠️'; imgEl.classList.add('hidden'); };
            }
            
            const container = document.getElementById('game-container');
            container.classList.remove('card-enter');
            void container.offsetWidth;
            container.classList.add('card-enter');
            isProcessing = false;
        }

        function checkAnswer(index) {
            if (isProcessing || tiltCooldown) return;
            isProcessing = true;

            const q = questions[currentQuestion];
            const isCorrect = index === q.correct;

            if (isCorrect) {
                score++;
                document.getElementById('score').innerText = `Score: ${score}`;
                showFeedback('correct');
                confetti({ particleCount: 150, spread: 70, origin: { y: 0.6 } });
                
                setTimeout(() => {
                    currentQuestion++;
                    if (currentQuestion < questions.length) {
                        loadQuestion();
                    } else {
                        showFinish();
                    }
                }, 1500);
            } else {
                showFeedback('wrong');
                document.getElementById('game-container').classList.add('shake');
                setTimeout(() => {
                    document.getElementById('game-container').classList.remove('shake');
                    isProcessing = false;
                }, 1000);
            }
        }

        function showFeedback(type) {
            const overlay = document.getElementById(type + '-overlay');
            overlay.classList.add('active');
            setTimeout(() => overlay.classList.remove('active'), 1200);
        }

        function showFinish() {
            document.getElementById('final-score-val').innerText = `${score}/${questions.length}`;
            document.getElementById('finish-screen').classList.remove('hidden');
        }

        // --- Head Tracking ---
        async function initFaceTracking() {
            const filesetResolver = await FilesetResolver.forVisionTasks("https://cdn.jsdelivr.net/npm/@mediapipe/tasks-vision@0.10.3/wasm");
            faceLandmarker = await FaceLandmarker.createFromOptions(filesetResolver, {
                baseOptions: { modelAssetPath: "https://storage.googleapis.com/mediapipe-models/face_landmarker/face_landmarker/float16/1/face_landmarker.task", delegate: "GPU" },
                runningMode: "VIDEO",
                numFaces: 1
            });
            startWebcam();
        }

        async function startWebcam() {
            try {
                const stream = await navigator.mediaDevices.getUserMedia({ video: true });
                video.srcObject = stream;
                video.addEventListener("loadeddata", predictWebcam);
            } catch (err) { console.error("Camera access denied", err); }
        }

        async function predictWebcam() {
            if (!faceLandmarker) return;
            const results = faceLandmarker.detectForVideo(video, performance.now());
            const choice0 = document.getElementById('choice-0');
            const choice1 = document.getElementById('choice-1');
            const container = document.getElementById('game-container');

            if (results.faceLandmarks && results.faceLandmarks.length > 0) {
                const landmarks = results.faceLandmarks[0];
                const tilt = landmarks[33].y - landmarks[263].y;
                const threshold = 0.04;

                if (tilt > threshold) { // Right
                    tiltIndicator.style.borderColor = "#f43f5e";
                    choice1.classList.add('tilt-right-active');
                    choice0.classList.remove('tilt-left-active');
                    container.style.transform = "rotate(5deg)";
                    triggerAnswer(1);
                } else if (tilt < -threshold) { // Left
                    tiltIndicator.style.borderColor = "#22c55e";
                    choice0.classList.add('tilt-left-active');
                    choice1.classList.remove('tilt-right-active');
                    container.style.transform = "rotate(-5deg)";
                    triggerAnswer(0);
                } else {
                    tiltIndicator.style.borderColor = "transparent";
                    choice0.classList.remove('tilt-left-active');
                    choice1.classList.remove('tilt-right-active');
                    container.style.transform = "rotate(0deg)";
                    tiltCooldown = false;
                }
            }
            requestAnimationFrame(predictWebcam);
        }

        function triggerAnswer(idx) {
            if (!tiltCooldown && !isProcessing) {
                checkAnswer(idx);
                tiltCooldown = true;
            }
        }

        window.onload = () => { loadQuestion(); initFaceTracking(); };
    </script>
</body>
</html>
