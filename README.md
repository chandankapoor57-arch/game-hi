<!DOCTYPE html>
<html>
<head>
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Star Catcher</title>
  <style>
    body { margin: 0; background: #111; display: flex; justify-content: center; align-items: center; height: 100vh; color: white; font-family: sans-serif; overflow: hidden; }
    canvas { background: #1e1e2e; border: 2px solid #fff; touch-action: none; }
  </style>
</head>
<body>
  <canvas id="game" width="400" height="500"></canvas>
  <script>
    const c = document.getElementById("game"), ctx = c.getContext("2d");
    let paddleX = 160, score = 0, star = { x: Math.random() * 380, y: 0, speed: 3 };

    function move(clientX) {
      const rect = c.getBoundingClientRect();
      paddleX = clientX - rect.left - 40;
    }
    c.addEventListener("mousemove", e => move(e.clientX));
    c.addEventListener("touchmove", e => { e.preventDefault(); move(e.touches[0].clientX); });

    function loop() {
      ctx.clearRect(0, 0, c.width, c.height);
      ctx.fillStyle = "#00ffcc";
      ctx.fillRect(paddleX, 460, 80, 15);

      ctx.fillStyle = "#ffdd00";
      ctx.beginPath();
      ctx.arc(star.x, star.y, 10, 0, Math.PI * 2);
      ctx.fill();

      star.y += star.speed;
      if (star.y > 450 && star.x > paddleX && star.x < paddleX + 80) {
        score++;
        star = { x: Math.random() * 380, y: 0, speed: star.speed + 0.2 };
      } else if (star.y > 500) {
        score = 0;
        star = { x: Math.random() * 380, y: 0, speed: 3 };
      }

      ctx.fillStyle = "#fff";
      ctx.font = "20px sans-serif";
      ctx.fillText("Score: " + score, 15, 30);
      requestAnimationFrame(loop);
    }
    loop();
  </script>
</body>
</html>
