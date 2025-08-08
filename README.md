<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
  <title>Gene Beats - DNA to Music</title>
  <script src="https://cdnjs.cloudflare.com/ajax/libs/tone/14.8.49/Tone.min.js"></script>
  <style>
    /* === Reset & Basic Styling === */
    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
    }

    body {
      font-family: 'Segoe UI', sans-serif;
      overflow: hidden;
      color: white;
      text-align: center;
    }

    /* === Animated Neon Gradient Background === */
    body::before {
      content: "";
      position: fixed;
      top: 0; left: 0;
      width: 100%; height: 100%;
      background: linear-gradient(-45deg, #0fffc1, #3b9eff, #9f44d3, #00f5ff);
      background-size: 600% 600%;
      animation: neonBackground 15s ease infinite;
      z-index: -3;
    }

    @keyframes neonBackground {
      0% { background-position: 0% 50%; }
      50% { background-position: 100% 50%; }
      100% { background-position: 0% 50%; }
    }

    /* === Frosted Glass Effect === */
    input, button, #tempoSlider, #dnaOutput {
      backdrop-filter: blur(10px);
      background: rgba(0,0,0,0.5);
      border-radius: 10px;
      border: 1px solid rgba(255,255,255,0.3);
      color: #0fffc1;
      box-shadow: 0 0 10px #0fffc1;
    }

    h1 {
      margin-top: 20px;
      font-size: 3em;
      color: #00f5ff;
      text-shadow: 0 0 20px #00f5ff, 0 0 30px #00bcd4;
    }

    p {
      font-size: 1.1em;
      margin-bottom: 20px;
      text-shadow: 0 0 10px #ffffffaa;
    }

    input {
      padding: 10px 20px;
      font-size: 16px;
      width: 250px;
    }

    button {
      padding: 10px 20px;
      font-size: 16px;
      margin: 10px;
      cursor: pointer;
    }

    button.stop {
      background-color: rgba(255, 0, 0, 0.7);
      color: white;
    }

    #tempoSlider {
      width: 200px;
      margin-top: 10px;
    }

    #dnaCanvas {
      position: fixed;
      top: 0;
      left: 0;
      z-index: -1;
    }

    .note {
      position: absolute;
      font-size: 24px;
      animation: floatUp 3s linear infinite;
      text-shadow: 0 0 10px yellow;
    }

    @keyframes floatUp {
      0% { transform: translateY(0) scale(1); opacity: 1; }
      100% { transform: translateY(-200px) scale(1.5); opacity: 0; }
    }

    #dnaOutput {
      position: fixed;
      bottom: 20px;
      left: 50%;
      transform: translateX(-50%);
      padding: 10px 20px;
      font-size: 18px;
      text-shadow: 0 0 10px lime;
    }

    label {
      font-size: 16px;
      color: #ffffffcc;
    }

  </style>
</head>
<body>

  <h1>🧬 Gene Beats</h1>
  <p>Type your name to hear your unique DNA music</p>
  <input id="nameInput" placeholder="Enter your name">
  <button onclick="startMusic()">▶ Start</button>
  <button class="stop" onclick="stopMusic()">⏹ Stop</button>
  <br>
  <label for="tempoSlider">Tempo: </label>
  <input type="range" min="60" max="180" value="120" id="tempoSlider">

  <canvas id="dnaCanvas"></canvas>
  <div id="dnaOutput"></div>

  <script>
    // === DNA Animation Setup ===
    const canvas = document.getElementById("dnaCanvas");
    const ctx = canvas.getContext("2d");
    canvas.width = window.innerWidth;
    canvas.height = window.innerHeight;

    let angle = 0;
    function drawDNA() {
      ctx.clearRect(0, 0, canvas.width, canvas.height);
      angle += 0.05;
      for (let i = 0; i < canvas.height; i += 20) {
        let x1 = canvas.width / 2 + Math.sin(angle + i * 0.1) * 100;
        let x2 = canvas.width / 2 - Math.sin(angle + i * 0.1) * 100;

        ctx.beginPath();
        ctx.arc(x1, i, 5, 0, Math.PI * 2);
        ctx.fillStyle = "#0fffc1";
        ctx.shadowBlur = 20;
        ctx.shadowColor = "#0fffc1";
        ctx.fill();

        ctx.beginPath();
        ctx.arc(x2, i, 5, 0, Math.PI * 2);
        ctx.fillStyle = "#9f44d3";
        ctx.shadowBlur = 20;
        ctx.shadowColor = "#9f44d3";
        ctx.fill();

        ctx.beginPath();
        ctx.moveTo(x1, i);
        ctx.lineTo(x2, i);
        ctx.strokeStyle = "#ffffffcc";
        ctx.shadowBlur = 0;
        ctx.stroke();
      }
      requestAnimationFrame(drawDNA);
    }
    drawDNA();

    // === Convert Name → DNA
    function generateDNAFromName(name) {
      const bases = ["A", "T", "G", "C"];
      let dna = "";
      for (let char of name.toUpperCase()) {
        let code = char.charCodeAt(0);
        dna += bases[code % 4];
      }
      return dna;
    }

    function dnaToNotes(dna) {
      const mapping = { "A": "C4", "T": "E4", "G": "G4", "C": "A4" };
      return dna.split("").map(base => mapping[base]);
    }

    // === Synth Setup
    let synth = new Tone.PolySynth(Tone.Synth).toDestination();
    let playing = false;
    let currentNotes = [];

    document.getElementById("tempoSlider").addEventListener("input", e => {
      Tone.Transport.bpm.value = e.target.value;
    });

    async function startMusic() {
      const name = document.getElementById("nameInput").value;
      if (!name) {
        alert("Please enter a name!");
        return;
      }

      const dna = generateDNAFromName(name);
      currentNotes = dnaToNotes(dna);
      document.getElementById("dnaOutput").innerText = `DNA: ${dna}`;

      Tone.Transport.cancel();
      let index = 0;
      Tone.Transport.scheduleRepeat((time) => {
        let note = currentNotes[index % currentNotes.length];
        let harmony = Tone.Frequency(note).transpose(4).toNote();
        synth.triggerAttackRelease([note, harmony], "8n", time);
        createFlyingNote();
        index++;
      }, "8n");

      if (!playing) {
        await Tone.start();
        Tone.Transport.bpm.value = document.getElementById("tempoSlider").value;
        Tone.Transport.start();
        playing = true;
      }
    }

    function stopMusic() {
      Tone.Transport.stop();
      Tone.Transport.cancel();
      synth.releaseAll();
      playing = false;
    }

    function createFlyingNote() {
      const noteElement = document.createElement("div");
      noteElement.className = "note";
      noteElement.innerText = "🎵";
      noteElement.style.left = Math.random() * window.innerWidth + "px";
      noteElement.style.top = window.innerHeight + "px";
      document.body.appendChild(noteElement);
      setTimeout(() => noteElement.remove(), 3000);
    }
  </script>

</body>
</html>
