<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>For My Favorite Person</title>
    <style>
        body { background-color: #fff5f5; font-family: sans-serif; height: 100vh; margin: 0; overflow: hidden; display: flex; align-items: center; justify-content: center; }
        .card { background: white; padding: 40px; border-radius: 20px; box-shadow: 0 10px 30px rgba(0,0,0,0.1); text-align: center; z-index: 10; border: 2px solid #ffccd5; }
        h1 { color: #ff4d6d; }
        button { background: #ff4d6d; color: white; border: none; padding: 15px 30px; border-radius: 50px; cursor: pointer; font-size: 1.1rem; }
        #hidden-content { display: none; }
        .falling-heart { position: absolute; top: -10%; color: #ff4d6d; animation: fall linear forwards; pointer-events: none; }
        @keyframes fall { to { transform: translateY(110vh) rotate(360deg); } }
    </style>
</head>
<body>

    <audio id="myAudio">
        <source src="https://www.soundhelix.com/examples/mp3/SoundHelix-Song-2.mp3" type="audio/mpeg">
    </audio>

    <div class="card">
        <div id="start-screen">
            <h1>I have a surprise...</h1>
            <button onclick="launch()">Open Message</button>
        </div>

        <div id="hidden-content">
            <h1>❤️ I Love You ❤️</h1>
            <p>You are the best thing that ever happened to me.</p>
        </div>
    </div>

    <script>
        function launch() {
            // Play Audio
            var audio = document.getElementById("myAudio");
            audio.play().catch(function(error) {
                console.log("Audio play failed: ", error);
            });

            // Show Message
            document.getElementById("start-screen").style.display = "none";
            document.getElementById("hidden-content").style.display = "block";

            // Start Hearts
            setInterval(function() {
                var heart = document.createElement("div");
                heart.className = "falling-heart";
                heart.innerHTML = "❤️";
                heart.style.left = Math.random() * 100 + "vw";
                heart.style.animationDuration = (Math.random() * 3 + 2) + "s";
                document.body.appendChild(heart);
                setTimeout(() => heart.remove(), 5000);
            }, 300);
        }
    </script>
</body>
</html>
