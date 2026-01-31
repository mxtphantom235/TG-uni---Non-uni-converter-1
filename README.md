<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Telugu Unicode to Anu Converter</title>
    <style>
        :root {
            --primary: #2563eb;
            --bg-gradient: linear-gradient(135deg, #1e1b4b 0%, #312e81 100%);
            --glass: rgba(255, 255, 255, 0.1);
        }

        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            background: var(--bg-gradient);
            color: white;
            min-height: 100vh;
            margin: 0;
            display: flex;
            flex-direction: column;
            align-items: center;
        }

        header {
            width: 100%;
            padding: 15px 30px;
            background: rgba(0, 0, 0, 0.2);
            display: flex;
            justify-content: space-between;
            align-items: center;
            box-sizing: border-box;
        }

        .dev-name {
            font-weight: bold;
            color: #fbbf24;
            letter-spacing: 1px;
        }

        .container {
            width: 90%;
            max-width: 1100px;
            margin-top: 50px;
            display: grid;
            grid-template-columns: 1fr auto 1fr;
            gap: 20px;
            align-items: center;
        }

        textarea {
            width: 100%;
            height: 400px;
            background: var(--glass);
            border: 1px solid rgba(255,255,255,0.2);
            border-radius: 12px;
            color: white;
            padding: 20px;
            font-size: 18px;
            resize: none;
            box-sizing: border-box;
        }

        textarea::placeholder { color: #cbd5e1; }

        .btn-convert {
            background: var(--primary);
            color: white;
            border: none;
            padding: 15px 30px;
            border-radius: 8px;
            font-weight: bold;
            cursor: pointer;
            transition: transform 0.2s;
            text-transform: uppercase;
        }

        .btn-convert:hover { transform: scale(1.05); background: #1d4ed8; }

        @media (max-width: 768px) {
            .container { grid-template-columns: 1fr; }
            .btn-convert { width: 100%; }
        }
    </style>
</head>
<body>

<header>
    <div class="logo">Telugu2Anu Pro</div>
    <div class="dev-name">Developer: SHIVA</div>
</header>

<div class="container">
    <textarea id="unicodeInput" placeholder="తెలుగు అక్షరాలు ఇక్కడ పెట్టండి... (Paste Unicode here)"></textarea>
    
    <button class="btn-convert" onclick="convertToAnu()">CONVERT</button>
    
    <textarea id="anuOutput" placeholder="అను స్క్రిప్ట్ అక్షరాలు ఇక్కడ కనిపిస్తాయి... (Output for Photoshop)" readonly></textarea>
</div>

<script>
    function convertToAnu() {
        let text = document.getElementById('unicodeInput').value;
        
        // This is a simplified mapping logic. 
        // Real Anu Script conversion requires a massive lookup table for "vattulu" and "gunintalu".
        let converted = text
            .replace(/అ/g, "A")
            .replace(/ఆ/g, "Aa")
            .replace(/క/g, "ka")
            .replace(/గ/g, "ga");
            // NOTE: You must populate the full Anu Script mapping array here.
            // Anu script uses ASCII codes to represent Telugu shapes.

        document.getElementById('anuOutput').value = converted;
        
        if(text === "") alert("Please enter some Telugu text!");
    }
</script>

</body>
</html>
