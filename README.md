<!DOCTYPE html>
<html>
<head>
    <title>LED Slot Machine</title>
    <style>
        body { background: #000; color: #0f0; font-family: monospace; text-align: center; }
        #reels { display: flex; justify-content: center; margin: 20px; }
        .reel { width: 100px; height: 100px; border: 2px solid #0f0; margin: 0 5px; background: #111; 
                display: flex; align-items: center; justify-content: center; font-size: 40px; overflow: hidden; }
        .spin { animation: spin 2s linear infinite; }
        @keyframes spin { 0% { transform: translateY(0); } 100% { transform: translateY(-600px); } } /* 6 symbols cycle */
        #coins { font-size: 24px; margin: 10px; }
        button { font-size: 20px; padding: 10px 20px; background: #0f0; color: #000; border: none; cursor: pointer; }
    </style>
</head>
<body>
    <h1>LED TV Slot Machine</h1>
    <div id="coins">Coins: 1000</div>
    <div id="reels">
        <div class="reel" id="reel1"></div>
        <div class="reel" id="reel2"></div>
        <div class="reel" id="reel3"></div>
        <!-- Add more for 6 reels -->
    </div>
    <button onclick="spin()">SPIN</button>
    <p>Press ENTER to spin</p>

    <script>
        const symbols = ['🌸', '🕉️', '10', '7️⃣', '🌺', '❤️']; // Lotus, Ganesha(approx),10,7,Flower,Hearts
        let coins = 1000;
        const reels = ['reel1', 'reel2', 'reel3']; // Expand to 6

        function spin() {
            document.querySelector('#coins').textContent = `Coins: ${coins -= 10}`; // Bet 10
            const audio = new Audio('spin.mp3'); // Add your music file
            audio.loop = true; audio.play();
            
            reels.forEach(id => {
                const reel = document.getElementById(id);
                reel.classList.add('spin');
                setTimeout(() => {
                    const rand = symbols[Math.floor(Math.random() * symbols.length)];
                    reel.textContent = rand;
                    reel.classList.remove('spin');
                }, 2000);
            });
            
            setTimeout(checkWin, 2200);
            audio.pause();
        }

        function checkWin() {
            // Simplified: Check if all reels match (expand for rows)
            const reelVals = reels.map(id => document.getElementById(id).textContent);
            if (reelVals.every(v => v === reelVals[0])) {
                coins += 500; // Win payout
                document.querySelector('#coins').textContent = `Coins: ${coins} WIN!`;
                new Audio('win.mp3').play(); // Add win sound
            }
        }

        document.addEventListener('keydown', e => { if (e.key === 'Enter') spin(); });
    </script>
</body>
</html># Slots
game  time
