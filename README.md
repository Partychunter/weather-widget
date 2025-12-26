# weather-widget
weather widget for the website
a website widget that displays currency rates and indices in blocks and displays history on a chart


the widget can be implemented as an iframe or by editing the code
```
html

<iframe src="sciezka/do/twojego/widgetu.html" 
        style="width: 100%; height: 500px; border: none;" 
        title="Opis widgetu">
</iframe>

```
## code:
```
<!DOCTYPE html>
<html lang="pl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Animowany Widżet Pogody - Gliwice</title>
    <style>
        :root {
            --font-main: 'Segoe UI', Roboto, Helvetica, Arial, sans-serif;
            --glass-bg: rgba(255, 255, 255, 0.2);
            --glass-border: rgba(255, 255, 255, 0.3);
            --text-color: #fff;
            --shadow: 0 8px 32px 0 rgba(31, 38, 135, 0.37);
        }

        body {
            display: flex;
            justify-content: center;
            align-items: center;
            min-height: 100vh;
            margin: 0;
            background: #333; /* Tło strony testowej */
            font-family: var(--font-main);
        }

        /* Główny kontener widżetu */
        #weather-widget {
            position: relative;
            width: 380px;
            min-height: 600px;
            border-radius: 20px;
            overflow: hidden;
            color: var(--text-color);
            box-shadow: var(--shadow);
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%); /* Domyślne tło */
            transition: background 1s ease;
        }

        /* Warstwa animacji (deszcz, śnieg) */
        .weather-bg-layer {
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            z-index: 0;
            pointer-events: none;
            overflow: hidden;
        }

        /* Treść nad tłem */
        .content-layer {
            position: relative;
            z-index: 1;
            padding: 20px;
            backdrop-filter: blur(2px);
            height: 100%;
            box-sizing: border-box;
            display: flex;
            flex-direction: column;
            gap: 20px;
        }

        /* Górna sekcja: Temp + Szczegóły */
        .top-section {
            display: flex;
            justify-content: space-between;
            align-items: flex-start;
        }

        .main-temp-box {
            flex: 1;
        }

        .location {
            font-size: 1.2rem;
            font-weight: 600;
            margin-bottom: 5px;
            text-transform: uppercase;
            letter-spacing: 1px;
        }

        .big-temp {
            font-size: 4.5rem;
            font-weight: bold;
            line-height: 1;
        }

        .condition-text {
            font-size: 1rem;
            opacity: 0.9;
            margin-top: 5px;
        }

        .details-box {
            flex: 1;
            text-align: right;
            font-size: 0.85rem;
            display: flex;
            flex-direction: column;
            gap: 6px;
            background: var(--glass-bg);
            padding: 10px;
            border-radius: 10px;
            border: 1px solid var(--glass-border);
        }

        .detail-item span {
            font-weight: bold;
        }

        /* Wykres 24h */
        .chart-section {
            background: var(--glass-bg);
            border-radius: 15px;
            padding: 10px;
            border: 1px solid var(--glass-border);
        }
        
        .chart-title {
            font-size: 0.8rem;
            margin-bottom: 5px;
            opacity: 0.8;
        }

        canvas#tempChart {
            width: 100%;
            height: 100px;
        }

        /* Prognoza 3 dni */
        .forecast-section {
            display: flex;
            justify-content: space-between;
            gap: 10px;
        }

        .day-card {
            flex: 1;
            background: var(--glass-bg);
            border-radius: 15px;
            padding: 10px 5px;
            text-align: center;
            border: 1px solid var(--glass-border);
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: space-between;
        }

        .day-name {
            font-size: 0.8rem;
            font-weight: bold;
            text-transform: uppercase;
        }

        .day-icon {
            width: 40px;
            height: 40px;
            margin: 5px 0;
        }
        
        .day-icon svg {
            width: 100%;
            height: 100%;
            fill: #fff;
        }

        .day-temps {
            font-size: 0.9rem;
        }
        
        .night-temp {
            font-size: 0.75rem;
            opacity: 0.7;
        }

        /* --- ANimation CSS --- */

        /* Słońce */
        .sun-anim {
            position: absolute;
            top: -50px;
            right: -50px;
            width: 150px;
            height: 150px;
            background: radial-gradient(circle, rgba(255,220,0,1) 0%, rgba(255,220,0,0) 70%);
            border-radius: 50%;
            animation: glow 5s infinite alternate;
            z-index: 0;
        }
        @keyframes glow { from { transform: scale(1); opacity: 0.8; } to { transform: scale(1.2); opacity: 1; } }

        /* Deszcz */
        .rain-drop {
            position: absolute;
            background: rgba(255, 255, 255, 0.6);
            width: 2px;
            height: 10px;
            top: -20px;
            animation: fall linear infinite;
        }
        @keyframes fall { to { transform: translateY(600px); } }

        /* Śnieg */
        .snowflake {
            position: absolute;
            color: #fff;
            top: -20px;
            animation: snow-fall linear infinite;
            font-size: 10px;
        }
        @keyframes snow-fall { 
            0% { transform: translateY(0) rotate(0deg); } 
            100% { transform: translateY(600px) rotate(360deg); } 
        }

        /* Chmury */
        .cloud {
            position: absolute;
            background: rgba(255,255,255,0.4);
            border-radius: 50px;
            animation: moveClouds linear infinite;
        }
        @keyframes moveClouds { from { transform: translateX(-150px); } to { transform: translateX(400px); } }

    </style>
</head>
<body>

<div id="weather-widget">
    <div class="weather-bg-layer" id="bg-layer">
        <!--animation layer put her -->
    </div>
    
    <div class="content-layer">
        <!-- Master section-->
        <div class="top-section">
            <div class="main-temp-box">
                <div class="location">Gliwice</div>
                <div class="big-temp" id="current-temp">--°</div>
                <div class="condition-text" id="weather-desc">Ładowanie...</div>
            </div>
            <div class="details-box">
                <div class="detail-item">Ciśnienie: <span id="pressure">-- hPa</span></div>
                <div class="detail-item">Wiatr: <span id="wind">-- km/h</span></div>
                <div class="detail-item">Opady: <span id="precip">-- mm</span></div>
                <div class="detail-item">Biometr: <span id="biomet">--</span></div>
            </div>
        </div>

        <!-- Wykres 24h -->
        <div class="chart-section">
            <div class="chart-title">Temperatura & Opady (24h)</div>
            <canvas id="tempChart"></canvas>
        </div>

        <!-- Prognoza 3 dni -->
        <div class="forecast-section" id="forecast-container">
            <!-- Generowane przez JS -->
        </div>
    </div>
</div>

<script>
    // Localization for wether 
    const LAT = 50.2976;
    const LON = 18.6766;

    // Maping cods WMO (Open-Meteo) on description, icons and bacgrands
    const weatherCodes = {
        0: { desc: "Bezchmurnie", type: "sunny", icon: "sun" },
        1: { desc: "Przeważnie słonecznie", type: "sunny", icon: "partly-cloudy" },
        2: { desc: "Częściowe zachmurzenie", type: "cloudy", icon: "partly-cloudy" },
        3: { desc: "Pochmurno", type: "cloudy", icon: "cloud" },
        45: { desc: "Mgła", type: "cloudy", icon: "cloud" },
        48: { desc: "Mgła osadzająca szadź", type: "cloudy", icon: "cloud" },
        51: { desc: "Mżawka", type: "rainy", icon: "rain" },
        53: { desc: "Umiarkowana mżawka", type: "rainy", icon: "rain" },
        55: { desc: "Gęsta mżawka", type: "rainy", icon: "rain" },
        61: { desc: "Słaby deszcz", type: "rainy", icon: "rain" },
        63: { desc: "Umiarkowany deszcz", type: "rainy", icon: "rain" },
        65: { desc: "Ulewny deszcz", type: "rainy", icon: "rain" },
        71: { desc: "Słaby śnieg", type: "snowy", icon: "snow" },
        73: { desc: "Śnieg", type: "snowy", icon: "snow" },
        75: { desc: "Silny śnieg", type: "snowy", icon: "snow" },
        80: { desc: "Przelotne opady", type: "rainy", icon: "rain" },
        81: { desc: "Ulewy", type: "rainy", icon: "rain" },
        82: { desc: "Gwałtowne ulewy", type: "rainy", icon: "rain" },
        95: { desc: "Burza", type: "storm", icon: "storm" },
        96: { desc: "Burza z gradem", type: "storm", icon: "storm" }
    };

    // SVG Ikons
    const iconsSVG = {
        sun: '<svg viewBox="0 0 24 24"><path d="M12 7c-2.76 0-5 2.24-5 5s2.24 5 5 5 5-2.24 5-5-2.24-5-5-5zm0 9c-2.21 0-4-1.79-4-4s1.79-4 4-4 4 1.79 4 4-1.79 4-4 4zM12 2V4M12 20V22M4.93 4.93L6.34 6.34M17.66 17.66L19.07 19.07M2 12H4M20 12H22M4.93 19.07L6.34 17.66M17.66 6.34L19.07 4.93" stroke="white" stroke-width="2" stroke-linecap="round"/></svg>',
        cloud: '<svg viewBox="0 0 24 24"><path d="M17.5,19c-3.037,0-5.5-2.463-5.5-5.5c0-0.134,0.005-0.267,0.014-0.399 C11.582,12.594,10.841,12,10,12c-2.209,0-4,1.791-4,4c0,2.209,1.791,4,4,4H17.5z M19,15c1.105,0,2,0.895,2,2s-0.895,2-2,2h-1.5 c0-1.381,0-2.5,0-2.5C17.5,15.671,18.171,15,19,15z M6,16c0-1.105,0.895-2,2-2c0.552,0,1,0.448,1,1v4H7C6.448,19,6,18.552,6,18 V16z" fill="white"/></svg>', // Uproszczona
        "partly-cloudy": '<svg viewBox="0 0 24 24"><circle cx="16" cy="8" r="3" fill="white" opacity="0.5"/><path d="M19 16c0-2.2-1.8-4-4-4-1 0-1.9.4-2.6 1-1.7-.6-3.4.6-3.4 2.4 0 1.8 1.5 3.3 3.3 3.3h6.7c1.1 0 2-.9 2-2s-.9-2-2-2z" fill="white"/></svg>',
        rain: '<svg viewBox="0 0 24 24"><path d="M19 16c0-2.2-1.8-4-4-4-1 0-1.9.4-2.6 1-1.7-.6-3.4.6-3.4 2.4 0 1.8 1.5 3.3 3.3 3.3h6.7c1.1 0 2-.9 2-2s-.9-2-2-2z" fill="white"/><path d="M8 20v2M12 20v2M16 20v2" stroke="white" stroke-width="2"/></svg>',
        snow: '<svg viewBox="0 0 24 24"><path d="M19 16c0-2.2-1.8-4-4-4-1 0-1.9.4-2.6 1-1.7-.6-3.4.6-3.4 2.4 0 1.8 1.5 3.3 3.3 3.3h6.7c1.1 0 2-.9 2-2s-.9-2-2-2z" fill="white"/><circle cx="8" cy="21" r="1" fill="white"/><circle cx="12" cy="22" r="1" fill="white"/><circle cx="16" cy="21" r="1" fill="white"/></svg>',
        storm: '<svg viewBox="0 0 24 24"><path d="M19 16c0-2.2-1.8-4-4-4-1 0-1.9.4-2.6 1-1.7-.6-3.4.6-3.4 2.4 0 1.8 1.5 3.3 3.3 3.3h6.7c1.1 0 2-.9 2-2s-.9-2-2-2z" fill="white"/><path d="M11 20l-2 3h3l-1 3" stroke="orange" stroke-width="2"/></svg>'
    };

    function getIcon(code) {
        const info = weatherCodes[code] || weatherCodes[0];
        return iconsSVG[info.icon] || iconsSVG['sun'];
    }

    function getWeatherDesc(code) {
        return weatherCodes[code] ? weatherCodes[code].desc : "Nieznana";
    }

    function getBiomet(pressure, wind) {
        if (pressure < 1000 || wind > 30) return "Niekorzystny";
        if (pressure > 1025) return "Obojętny";
        return "Korzystny";
    }

    // --- Animtion bacgraund ---
    const widget = document.getElementById('weather-widget');
    const bgLayer = document.getElementById('bg-layer');

    function setBackground(code) {
        const info = weatherCodes[code] || weatherCodes[0];
        bgLayer.innerHTML = ''; // Czyść poprzednie
        
        let bgGradient = '';

        if (info.type === 'sunny') {
            bgGradient = 'linear-gradient(135deg, #56CCF2 0%, #2F80ED 100%)';

            const sun = document.createElement('div');
            sun.className = 'sun-anim';
            bgLayer.appendChild(sun);
        } else if (info.type === 'cloudy') {
            bgGradient = 'linear-gradient(135deg, #757F9A 0%, #D7DDE8 100%)';

            for(let i=0; i<3; i++) {
                const c = document.createElement('div');
                c.className = 'cloud';
                c.style.width = (80 + Math.random()*60) + 'px';
                c.style.height = (30 + Math.random()*20) + 'px';
                c.style.top = (20 + Math.random()*100) + 'px';
                c.style.left = -100 + 'px';
                c.style.animationDuration = (10 + Math.random()*10) + 's';
                bgLayer.appendChild(c);
            }
        } else if (info.type === 'rainy' || info.type === 'storm') {
            bgGradient = 'linear-gradient(135deg, #203A43 0%, #2C5364 100%)';

            for(let i=0; i<30; i++) {
                const d = document.createElement('div');
                d.className = 'rain-drop';
                d.style.left = Math.random() * 100 + '%';
                d.style.animationDuration = (0.5 + Math.random() * 0.5) + 's';
                d.style.animationDelay = Math.random() * 2 + 's';
                bgLayer.appendChild(d);
            }
        } else if (info.type === 'snowy') {
            bgGradient = 'linear-gradient(135deg, #83a4d4 0%, #b6fbff 100%)';

            for(let i=0; i<30; i++) {
                const s = document.createElement('div');
                s.className = 'snowflake';
                s.innerHTML = '❄';
                s.style.left = Math.random() * 100 + '%';
                s.style.animationDuration = (2 + Math.random() * 3) + 's';
                s.style.animationDelay = Math.random() * 5 + 's';
                bgLayer.appendChild(s);
            }
        }

        widget.style.background = bgGradient;
    }

    // --- get information---
    async function fetchData() {
        const url = `https://api.open-meteo.com/v1/forecast?latitude=${LAT}&longitude=${LON}&current=temperature_2m,relative_humidity_2m,apparent_temperature,precipitation,rain,showers,snowfall,weather_code,surface_pressure,wind_speed_10m&hourly=temperature_2m,precipitation_probability,weather_code&daily=weather_code,temperature_2m_max,temperature_2m_min&timezone=auto`;
        
        try {
            const res = await fetch(url);
            const data = await res.json();
            updateUI(data);
        } catch (err) {
            console.error("Błąd pobierania pogody:", err);
            document.getElementById('weather-desc').innerText = "Błąd danych";
        }
    }

    function updateUI(data) {
        const current = data.current;
        
        // 1. Actual wether
        document.getElementById('current-temp').innerText = Math.round(current.temperature_2m) + '°C';
        document.getElementById('weather-desc').innerText = getWeatherDesc(current.weather_code);
        document.getElementById('pressure').innerText = Math.round(current.surface_pressure) + ' hPa';
        document.getElementById('wind').innerText = Math.round(current.wind_speed_10m) + ' km/h';
        document.getElementById('precip').innerText = current.precipitation + ' mm';
        document.getElementById('biomet').innerText = getBiomet(current.surface_pressure, current.wind_speed_10m);

        // bacgraund set
        setBackground(current.weather_code);

        // 2.(Canvas)
        drawChart(data.hourly);

        // 3. for 3 days
        renderForecast(data.daily);
    }

    // --- write (Canvas) ---
    function drawChart(hourly) {
        const canvas = document.getElementById('tempChart');
        const ctx = canvas.getContext('2d');
       
        const dpr = window.devicePixelRatio || 1;
        const rect = canvas.getBoundingClientRect();
        canvas.width = rect.width * dpr;
        canvas.height = rect.height * dpr;
        ctx.scale(dpr, dpr);
        
        const w = rect.width;
        const h = rect.height;
        
      
        const now = new Date();
        const currentHour = now.getHours();
        // Znajdź indeks w tablicy hourly
        const startIndex = hourly.time.findIndex(t => new Date(t).getHours() === currentHour);
        const limit = 24;
        
        const temps = hourly.temperature_2m.slice(startIndex, startIndex + limit);
        const probs = hourly.precipitation_probability.slice(startIndex, startIndex + limit);
        
        if(temps.length === 0) return;

        const maxTemp = Math.max(...temps) + 2;
        const minTemp = Math.min(...temps) - 2;
        const range = maxTemp - minTemp;

        ctx.clearRect(0, 0, w, h);
        
     
        ctx.beginPath();
        ctx.strokeStyle = '#ffffff';
        ctx.lineWidth = 2;
        
        const stepX = w / (limit - 1);
        
        temps.forEach((t, i) => {
            const x = i * stepX;
            const y = h - ((t - minTemp) / range) * h; // odwróć Y
            if(i===0) ctx.moveTo(x, y);
            else ctx.lineTo(x, y);
            
          
            if(i % 4 === 0) {
                ctx.fillStyle = '#fff';
                ctx.beginPath();
                ctx.arc(x, y, 3, 0, Math.PI*2);
                ctx.fill();
             
                ctx.fillStyle = 'rgba(255,255,255,0.8)';
                ctx.font = '10px Arial';
                ctx.fillText(Math.round(t)+'°', x, y - 10);
            }
        });
        ctx.stroke();

     
        ctx.fillStyle = 'rgba(100, 200, 255, 0.5)';
        probs.forEach((prob, i) => {
            if(prob > 30) {
                const x = i * stepX;
                const barH = (prob / 100) * (h/3);
                ctx.fillRect(x - 2, h - barH, 4, barH);
            }
        });
    }


    function renderForecast(daily) {
        const container = document.getElementById('forecast-container');
        container.innerHTML = '';
        

        for(let i=1; i<=3; i++) {
            if(!daily.time[i]) break;
            
            const date = new Date(daily.time[i]);
            const dayName = date.toLocaleDateString('pl-PL', { weekday: 'short' });
            const max = Math.round(daily.temperature_2m_max[i]);
            const min = Math.round(daily.temperature_2m_min[i]);
            const code = daily.weather_code[i];
            
            const div = document.createElement('div');
            div.className = 'day-card';
            div.innerHTML = `
                <div class="day-name">${dayName}</div>
                <div class="day-temps">
                    <div>${Math.round((max+min)/2)}°</div>
                </div>
                <div class="day-icon">${getIcon(code)}</div>
                <div class="night-temp">Noc: ${min}°</div>
            `;
            container.appendChild(div);
        }
    }

    // Start
    fetchData();

</script>
</body>
</html>

```
