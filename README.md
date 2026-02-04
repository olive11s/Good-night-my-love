# Good-night-my-love
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>Sweet Dreams Giselle ❤️</title>
    <style>
        * { margin: 0; padding: 0; box-sizing: border-box; -webkit-tap-highlight-color: transparent; }
        html, body { width: 100%; height: 100%; overflow: hidden; background: #0c1445; }
        body { font-family: -apple-system, system-ui, sans-serif; }

        /* POV Bed Scenery */
        #background {
            position: fixed; inset: 0;
            background: linear-gradient(to bottom, #020111 0%, #191621 100%);
            z-index: -2; transition: background 3s ease;
        }

        .bed-sheets {
            position: absolute; bottom: -20px; width: 120%; left: -10%; height: 35%;
            background: #f0f0f0; border-radius: 50% 50% 0 0;
            box-shadow: inset 0 20px 50px rgba(0,0,0,0.1); z-index: 10;
        }

        .pillow {
            position: absolute; bottom: 12%; left: 50%; transform: translateX(-50%); 
            width: 90%; height: 22%; background: #ffffff; border-radius: 40px; 
            z-index: 9; box-shadow: 0 10px 40px rgba(0,0,0,0.4);
        }

        .moon {
            position: absolute; top: -100px; right: 12%; width: 70px; height: 70px;
            background: #fdfae1; border-radius: 50%;
            box-shadow: 0 0 40px #fdfae1; z-index: 1;
            transition: top 4s cubic-bezier(0.175, 0.885, 0.32, 1.275);
        }

        /* Game UI */
        #overlay {
            position: fixed; inset: 0; background: rgba(0,0,0,0.9);
            z-index: 100; display: flex; flex-direction: column;
            justify-content: center; align-items: center; color: white; text-align: center;
        }

        #ui { position: absolute; top: 8%; width: 100%; text-align: center; z-index: 20; color: white; }
        .score-box { background: rgba(255,255,255,0.15); padding: 10px 20px; border-radius: 20px; backdrop-filter: blur(8px); border: 1px solid rgba(255,255,255,0.2); }

        /* Game Elements */
        .item {
            position: absolute; font-size: 50px; z-index: 15;
            user-select: none; cursor: pointer; will-change: transform;
        }

        #finalMessage {
            display: none; position: relative; background: rgba(255, 255, 255, 0.98);
            margin: 0 20px; padding: 35px 25px; border-radius: 30px;
            text-align: center; z-index: 50; color: #2c3e50;
            box-shadow: 0 20px 60px rgba(0,0,0,0.6);
            animation: popIn 0.8s forwards;
        }
        @keyframes popIn { from { transform: scale(0.8); opacity: 0; } to { transform: scale(1); opacity: 1; } }
    </style>
</head>
<body>

<div id="background"></div>
<div class="moon" id="moon"></div>
<div class="pillow"></div>
<div class="bed-sheets"></div>

<div id="overlay">
    <h1 style="color: #a29bfe; font-size: 28px;">Good Night, Giselle ❤️</h1>
    <p style="margin: 15px 20px; line-height: 1.4;">Tuck yourself in and count 10 sheep to start dreaming...</p>
    <p style="font-size: 13px; opacity: 0.7; color: #fab1a0;">(Careful! Wolves & Stars take points and speed things up!)</p>
    <button onclick="startGame()" style="padding: 18px 40px; font-size: 1.1rem; border-radius: 50px; border: none; background: #6c5ce7; color: white; margin-top: 25px; font-weight: bold; box-shadow: 0 5px 15px rgba(108, 92, 231, 0.4);">Ready for bed 💤</button>
</div>

<div id="ui">
    <div class="score-box">Sheep: <span id="score">0</span> / 10</div>
</div>

<div id="finalMessage">
    <h1 style="color: #6c5ce7; margin-bottom: 15px;">Sweet Dreams! 🌙</h1>
    <p style="font-size: 1.1rem; line-height: 1.6; margin-bottom: 10px;">
        I’m happy you had a wonderful day today! 
    </p>
    <p style="font-size: 1.1rem; line-height: 1.6;">
        Sending you tons of hugs and kisses to keep you warm and help you sleep wonderfully, baby.
    </p>
    <div style="font-size: 2.8rem; margin-top: 20px;">😴 💋 🤗</div>
</div>

<audio id="music" loop><source src="https://www.bensound.com/bensound-music/bensound-lullaby.mp3" type="audio/mpeg"></audio>

<script>
    let score = 0;
    let currentSpeed = 3.5;
    const scoreEl = document.getElementById('score');
    const moon = document.getElementById('moon');
    const finalMessage = document.getElementById('finalMessage');
    const music = document.getElementById('music');

    function startGame() {
        document.getElementById('overlay').style.display = 'none';
        music.volume = 0.3;
        music.play().catch(() => {});
        spawnLoop();
    }

    function spawnLoop() {
        if (score < 10) {
            spawnItem();
            // Spawning gets more frequent as she nears 10
            let interval = Math.max(700, 1800 - (score * 120));
            setTimeout(spawnLoop, interval);
        }
    }

    function spawnItem() {
        const item = document.createElement('div');
        item.className = 'item';
        
        const rand = Math.random();
        let type = 'sheep';
        if (rand > 0.75) type = 'wolf';
        else if (rand > 0.55) type = 'star';

        item.innerHTML = (type === 'sheep') ? '🐑' : (type === 'wolf' ? '🐺' : '⭐');

        let xPos = -100;
        let yPos = Math.random() * 40 + 15; 
        item.style.top = yPos + '%';
        item.style.left = xPos + 'px';

        item.onclick = (e) => {
            e.stopPropagation();
            if (type === 'sheep') {
                score++;
                currentSpeed += 1.2; 
            } else {
                // Penalty: Lose a point and speed up a lot
                score = Math.max(0, score - 1);
                currentSpeed += 3.5;
                item.style.filter = "grayscale(1) contrast(2)";
            }
            scoreEl.innerText = score;
            
            item.style.transform = "scale(0.2)";
            item.style.transition = "transform 0.2s";
            setTimeout(() => item.remove(), 200);

            if (score >= 10) win();
        };

        document.body.appendChild(item);

        function move() {
            xPos += currentSpeed;
            item.style.left = xPos + 'px';
            if (xPos < window.innerWidth + 100 && item.parentNode) {
                requestAnimationFrame(move);
            } else {
                if (item.parentNode) item.remove();
            }
        }
        move();
    }

    function win() {
        document.getElementById('ui').style.display = 'none';
        finalMessage.style.display = 'block';
        moon.style.top = '12%'; 
        document.getElementById('background').style.background = '#010108'; 
        document.querySelectorAll('.item').forEach(i => i.remove());
    }
</script>
</body>
</html>
