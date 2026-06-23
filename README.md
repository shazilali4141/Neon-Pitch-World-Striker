# Neon-Pitch-World-Striker
Neon Pitch: World Striker is a fast-paced, 1v1 online arcade soccer game combining the physics of air hockey with the strategy of foosball. Represent your nation, dominate the glowing neon pitch, customize your striker, and climb the global leaderboards in intense 2-minute real-time matches!
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Global Goal: 1v1 Table Soccer</title>
    <style>
        :root {
            --bg-dark: #0B0C10;
            --slate: #1F2833;
            --cyan: #66FCF1;
            --mint: #45A29E;
            --gold: #FFD700;
        }

        body {
            margin: 0;
            padding: 0;
            background-color: var(--bg-dark);
            color: #fff;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: center;
            min-height: 100vh;
            overflow: hidden;
        }

        /* Glassmorphism Header */
        header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            width: 800px;
            max-width: 95vw;
            padding: 15px 25px;
            margin-bottom: 15px;
            background: rgba(31, 40, 51, 0.6);
            backdrop-filter: blur(10px);
            border: 1px solid rgba(102, 252, 241, 0.2);
            border-radius: 16px;
            box-shadow: 0 4px 30px rgba(0, 0, 0, 0.5);
        }

        .score-board {
            font-size: 24px;
            font-weight: bold;
            letter-spacing: 2px;
            color: var(--cyan);
        }

        .currency-display {
            font-size: 16px;
            color: var(--gold);
        }

        /* Game Arena Canvas Container */
        #game-container {
            position: relative;
            box-shadow: 0 0 30px rgba(102, 252, 241, 0.3);
            border-radius: 12px;
            overflow: hidden;
        }

        canvas {
            background: var(--slate);
            display: block;
            border: 4px solid var(--mint);
            border-radius: 12px;
        }
    </style>
</head>
<body>

    <header>
        <div class="score-board">
            <span id="player-score">0</span> : <span id="ai-score">0</span>
        </div>
        <div class="currency-display">
            Credits: <span id="credits-val">150</span> | Gold: <span id="gold-val">10</span>
        </div>
    </header>

    <div id="game-container">
        <canvas id="gameCanvas" width="800" height="500"></canvas>
    </div>

    <script>
        const canvas = document.getElementById('gameCanvas');
        const ctx = canvas.getContext('2d');

        // Score Trackers
        let playerScore = 0;
        let aiScore = 0;

        // Physics Configuration
        const friction = 0.992;
        
        // Game Entities
        const ball = {
            x: canvas.width / 2,
            y: canvas.height / 2,
            radius: 15,
            vx: 0,
            vy: 0,
            color: '#FFFFFF'
        };

        const player = {
            x: 150,
            y: canvas.height / 2,
            radius: 30,
            color: '#66FCF1', // Cyan
            isDragging: false
        };

        const ai = {
            x: canvas.width - 150,
            y: canvas.height / 2,
            radius: 30,
            color: '#FF4136', // Neon Red for opponent
            speed: 4.5 // Medium difficulty preset
        };

        const goals = {
            width: 20,
            height: 160,
            y: (canvas.height - 160) / 2
        };

        // Event Listeners for Player Control (Mouse/Touch)
        canvas.addEventListener('mousedown', (e) => {
            const rect = canvas.getBoundingClientRect();
            const mouseX = e.clientX - rect.left;
            const mouseY = e.clientY - rect.top;
            
            // Check if clicking inside player mallet
            const dist = Math.hypot(mouseX - player.x, mouseY - player.y);
            if (dist < player.radius) {
                player.isDragging = true;
            }
        });

        canvas.addEventListener('mousemove', (e) => {
            if (!player.isDragging) return;
            const rect = canvas.getBoundingClientRect();
            let mouseX = e.clientX - rect.left;
            let mouseY = e.clientY - rect.top;

            // Enforce Pitch Boundaries (Keep player on their left half)
            if (mouseX < player.radius) mouseX = player.radius;
            if (mouseX > canvas.width / 2 - player.radius) mouseX = canvas.width / 2 - player.radius;
            if (mouseY < player.radius) mouseY = player.radius;
            if (mouseY > canvas.height - player.radius) mouseY = canvas.height - player.radius;

            player.x = mouseX;
            player.y = mouseY;
        });

        window.addEventListener('mouseup', () => { player.isDragging = false; });

        // Circle Collisions Handling
        function handleCollision(circle1, circle2, isDynamic) {
            const dx = circle2.x - circle1.x;
            const dy = circle2.y - circle1.y;
            const distance = Math.hypot(dx, dy);
            const minDist = circle1.radius + circle2.radius;

            if (distance < minDist) {
                // Overlap resolution
                const overlap = minDist - distance;
                const nx = dx / distance;
                const ny = dy / distance;

                if (isDynamic) {
                    // Push the ball out of the paddle
                    circle2.x += nx * overlap;
                    circle2.y += ny * overlap;

                    // Calculate elastic vector rebound
                    const kx = circle1.vx || 0;
                    const ky = circle1.vy || 0;
                    
                    circle2.vx = (circle2.vx - kx) * -1.2 + (player.isDragging ? (nx * 5) : 0);
                    circle2.vy = (circle2.vy - ky) * -1.2 + (player.isDragging ? (ny * 5) : 0);
                }
            }
        }

        function resetPitch() {
            ball.x = canvas.width / 2;
            ball.y = canvas.height / 2;
            ball.vx = 0;
            ball.vy = 0;
            player.x = 150;
            player.y = canvas.height / 2;
            ai.x = canvas.width - 150;
            ai.y = canvas.height / 2;
        }

        // Main Game Loop
        function update() {
            // 1. Move Ball with Friction
            ball.vx *= friction;
            ball.vy *= friction;
            ball.x += ball.vx;
            ball.y += ball.vy;

            // 2. AI Logic (Simple Tracking - Medium Difficulty)
            if (ball.x > canvas.width / 2) {
                if (ai.y < ball.y - 10) ai.y += ai.speed;
                else if (ai.y > ball.y + 10) ai.y -= ai.speed;
                
                // AI forward aggression
                if (ball.x > ai.x - 100 && ai.x > canvas.width / 2 + ai.radius) {
                     ai.x -= ai.speed * 0.5;
                }
            } else {
                // Return to home base position
                if (ai.x < canvas.width - 150) ai.x += ai.speed * 0.5;
                if (ai.y < canvas.height / 2) ai.y += ai.speed * 0.5;
                if (ai.y > canvas.height / 2) ai.y -= ai.speed * 0.5;
            }

            // 3. Process Mallet-to-Ball Collisions
            handleCollision(player, ball, true);
            handleCollision(ai, ball, true);

            // 4. Wall & Goal Boundary Checking
            // Top/Bottom wall bounce
            if (ball.y - ball.radius < 0) { ball.y = ball.radius; ball.vy *= -1; }
            if (ball.y + ball.radius > canvas.height) { ball.y = canvas.height - ball.radius; ball.vy *= -1; }

            // Left/Right goals check
            if (ball.y > goals.y && ball.y < goals.y + goals.height) {
                if (ball.x - ball.radius < 0) {
                    aiScore++;
                    document.getElementById('ai-score').innerText = aiScore;
                    resetPitch();
                } else if (ball.x + ball.radius > canvas.width) {
                    playerScore++;
                    document.getElementById('player-score').innerText = playerScore;
                    resetPitch();
                }
            } else {
                // Left/Right solid wall bounce
                if (ball.x - ball.radius < 0) { ball.x = ball.radius; ball.vx *= -1; }
                if (ball.x + ball.radius > canvas.width) { ball.x = canvas.width - ball.radius; ball.vx *= -1; }
            }

            render();
            requestAnimationFrame(update);
        }

        // Render Graphics
        function render() {
            ctx.clearRect(0, 0, canvas.width, canvas.height);

            // Draw Center Line & Circle
            ctx.strokeStyle = 'rgba(102, 252, 241, 0.2)';
            ctx.lineWidth = 4;
            ctx.beginPath();
            ctx.arc(canvas.width / 2, canvas.height / 2, 80, 0, Math.PI * 2);
            ctx.moveTo(canvas.width / 2, 0);
            ctx.lineTo(canvas.width / 2, canvas.height);
            ctx.stroke();

            // Draw Neon Goals
            ctx.fillStyle = 'rgba(102, 252, 241, 0.1)';
            ctx.fillRect(0, goals.y, goals.width, goals.height);
            ctx.fillRect(canvas.width - goals.width, goals.y, goals.width, goals.height);
            ctx.strokeStyle = varName('--cyan');
            ctx.strokeRect(0, goals.y, goals.width, goals.height);
            ctx.strokeRect(canvas.width - goals.width, goals.y, goals.width, goals.height);

            // Draw Player Pucks
            drawCircle(player.x, player.y, player.radius, player.color, true);
            drawCircle(ai.x, ai.y, ai.radius, ai.color, true);

            // Draw Soccer Ball
            drawCircle(ball.x, ball.y, ball.radius, ball.color, false, '#000');
        }

        function drawCircle(x, y, r, fill, glow, stroke = null) {
            ctx.save();
            ctx.beginPath();
            ctx.arc(x, y, r, 0, Math.PI * 2);
            if (glow) {
                ctx.shadowBlur = 15;
                ctx.shadowColor = fill;
            }
            ctx.fillStyle = fill;
            ctx.fill();
            if (stroke) {
                ctx.strokeStyle = stroke;
                ctx.lineWidth = 2;
                ctx.stroke();
            }
            ctx.restore();
        }

        function varName(name) {
            return getComputedStyle(document.documentElement).getPropertyValue(name).trim();
        }

        // Start the engine
        resetPitch();
        update();
    </script>
</body>
</html>
