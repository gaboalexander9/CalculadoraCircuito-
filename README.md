<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Calculadora de Circuito RL</title>
    <style>
        body { background: white; font-family: Arial, sans-serif; margin: 20px; color: #333; line-height: 1.6; }
        h1 { text-align: center; color: #007BFF; font-size: 2.2em; margin-bottom: 10px; }
        .subtitle { text-align: center; font-size: 1.1em; color: #555; margin-bottom: 30px; }
        .container { max-width: 900px; margin: 0 auto; }
        .input-group { margin: 20px 0; display: flex; align-items: center; flex-wrap: wrap; gap: 15px; }
        label { font-weight: bold; width: 280px; }
        input { padding: 10px; width: 200px; border: 1px solid #007BFF; border-radius: 5px; font-size: 1em; }
        .preview { padding: 12px; background: #f0f8ff; border-radius: 8px; min-height: 60px; flex: 1; }
        button { background: #007BFF; color: white; padding: 14px 40px; border: none; border-radius: 8px; cursor: pointer; font-size: 1.2em; display: block; margin: 30px auto; }
        button:hover { background: #0056b3; }
        #results { margin-top: 50px; display: none; }
        .graph { width: 48%; margin: 20px 1%; background: white; padding: 15px; border-radius: 10px; box-shadow: 0 2px 10px rgba(0,0,0,0.1); }
        .formula-box { background: #f0f8ff; padding: 15px; border-left: 6px solid #007BFF; margin-top: 15px; font-size: 1.05em; }
        table { width: 100%; border-collapse: collapse; margin-top: 20px; font-size: 0.95em; }
        th, td { border: 1px solid #ccc; padding: 10px; text-align: center; }
        th { background: #f0f8ff; font-weight: bold; }
        @media (max-width: 768px) { .graph { width: 100%; } .input-group { flex-direction: column; align-items: stretch; } }
    </style>
    <script src="https://cdn.jsdelivr.net/npm/chart.js"></script>
</head>
<body>
<div class="container">
    <h1>Calculadora de Circuito RL</h1>
    <div class="subtitle">Simulador educativo del decaimiento de corriente en un circuito RL serie<br>
        (Ecuación diferencial de primer orden homogénea)</div>

    <div class="input-group">
        <label>Resistencia R (ohm o kΩ):</label>
        <input type="number" id="R" step="any" placeholder="Ej: 1000" oninput="updateResistor()">
        <div class="preview" id="resistorColors">Ingresa un valor mayor que 0</div>
    </div>

    <div class="input-group">
        <label>Inductancia L (henry, mH o µH):</label>
        <input type="number" id="L" step="any" placeholder="Ej: 50 para 50 mH" oninput="updateInductor()">
        <div class="preview" id="inductorInfo">Ingresa un valor mayor que 0</div>
    </div>

    <div class="input-group">
        <label>Corriente inicial I₀ (A):</label>
        <input type="number" id="I0" step="any" required>
    </div>

    <div class="input-group">
        <label>Tiempo máximo t_max (s):</label>
        <input type="number" id="tmax" step="any" required>
    </div>

    <div class="input-group">
        <label>Paso de tiempo Δt (s):</label>
        <input type="number" id="dt" step="any" required>
    </div>

    <center><button onclick="calcular()">Calcular</button></center>
</div>

<div id="results" class="container">
    <h2>Resultados del Circuito RL Serie</h2>
    <div id="summary"></div>
    <p id="tau" style="font-size:1.3em; background:#e3f2fd; padding:15px; border-radius:8px;"></p>
    <p id="funcion" style="font-size:1.2em; background:#fff3e0; padding:15px; border-radius:8px;"></p>

    <div style="display:flex; flex-wrap:wrap;">
        <div class="graph"><canvas id="graficaI"></canvas>
            <div class="formula-box" id="formulaI"></div></div>
        <div class="graph"><canvas id="graficaVR"></canvas>
            <div class="formula-box" id="formulaVR"></div></div>
        <div class="graph"><canvas id="graficaVL"></canvas>
            <div class="formula-box" id="formulaVL"></div></div>
    </div>

    <h3>Tabla de valores</h3>
    <table id="tabla">
        <thead><tr><th>t (s)</th><th>i(t) (A)</th><th>v<sub>R</sub>(t) (V)</th><th>v<sub>L</sub>(t) (V)</th></tr></thead>
        <tbody></tbody>
    </table>
</div>

<script>
// Formateo chileno con coma y máximo 3 decimales
function formato(num) {
    return num.toFixed(3).replace(".", ",");
}

const colores = ["negro","marrón","rojo","naranja","amarillo","verde","azul","violeta","gris","blanco"];
const tolerancias = ["","±1%","±2%","±0.5%","±0.25%","±0.10%","±0.05%","±5%","±10%"];

function updateResistor() {
    let val = parseFloat(document.getElementById("R").value);
    if (isNaN(val) || val <= 0) { document.getElementById("resistorColors").innerHTML = "Ingresa un valor mayor que 0"; return; }
    if (document.getElementById("R").value.toLowerCase().includes("k")) val *= 1000;

    let valor = val;
    let exp = 0;
    while (valor >= 100) { valor /= 10; exp++; }
    valor = Math.round(valor * 100) / 100;

    let d1 = Math.floor(valor / 10);
    let d2 = Math.floor(valor % 10);
    let mult = exp;

    document.getElementById("resistorColors").innerHTML = `
        <strong>Resistencia = ${formato(val)} Ω</strong><br>
        Bandas: <span style="color:${colores[d1]}">██</span> 
                <span style="color:${colores[d2]}">██</span> 
                <span style="color:${colores[mult]}">██</span> 
                <span style="color:gold">██</span> → ${d1}${d2} × 10<sup>${mult}</sup> Ω ±5%<br>
        <small>Ejemplo visual de resistencia de 4 bandas</small>`;
}

function updateInductor() {
    let val = parseFloat(document.getElementById("L").value);
    if (isNaN(val) || val <= 0) { document.getElementById("inductorInfo").innerHTML = "Ingresa un valor mayor que 0"; return; }
    
    let Lh = val;
    let unidad = "henry";
    if (document.getElementById("L").value.toLowerCase().includes("m")) { Lh /= 1000; unidad = "mH"; }
    if (document.getElementById("L").value.toLowerCase().includes("u") || document.getElementById("L").value.includes("µ")) { Lh /= 1e6; unidad = "µH"; }

    let vueltas = Math.round(300 * Math.pow(Lh, 0.4));
    let diametro = Lh < 0.01 ? "pequeño (5-10 mm)" : Lh < 0.1 ? "mediano (10-30 mm)" : "grande (mayor que 30 mm)";

    document.getElementById("inductorInfo").innerHTML = `
        <strong>Bobina = ${formato(Lh)} H</strong><br>
        Estimación didáctica:<br>
        • Aproximadamente ${vueltas} vueltas de alambre<br>
        • Diámetro aproximado: ${diametro}<br>
        <small>Valores típicos en bobinas reales</small>`;
}

function calcular() {
    let R = parseFloat(document.getElementById("R").value) || 0;
    if (document.getElementById("R").value.toLowerCase().includes("k")) R *= 1000;

    let L = parseFloat(document.getElementById("L").value) || 0;
    if (document.getElementById("L").value.toLowerCase().includes("m")) L /= 1000;
    if (document.getElementById("L").value.toLowerCase().includes("u") || document.getElementById("L").value.includes("µ")) L /= 1e6;

    const I0 = parseFloat(document.getElementById("I0").value);
    const tmax = parseFloat(document.getElementById("tmax").value);
    const dt = parseFloat(document.getElementById("dt").value);

    if (R <= 0 || L <= 0 || !I0 || !tmax || !dt) { alert("Complete todos los campos obligatorios con valores positivos"); return; }

    const tau = L / R;

    document.getElementById("summary").innerHTML = `<strong>Datos ingresados:</strong> R = ${formato(R)} Ω | L = ${formato(L)} H | I₀ = ${formato(I0)} A`;

    document.getElementById("tau").innerHTML = `Constante de tiempo τ = L/R = <strong>${formato(tau)} segundos</strong><br>
        En t = τ la corriente cae al 36,8% del valor inicial. En t = 5τ la corriente es prácticamente cero.`;

    document.getElementById("funcion").innerHTML = `Función de corriente: <strong>i(t) = ${formato(I0)} × e<sup>-t/${formato(tau)}</sup> A</strong>`;

    // Generar datos
    const tiempos = [], corrientes = [], vR = [], vL = [];
    for (let t = 0; t <= tmax; t += dt) {
        tiempos.push(t.toFixed(3));
        const i = I0 * Math.exp(-t / tau);
        corrientes.push(i);
        vR.push(i * R);
        vL.push(-i * R);
    }

    // Tabla
    let tbody = "";
    tiempos.forEach((t, i) => {
        tbody += `<tr><td>${t}</td><td>${formato(corrientes[i])}</td><td>${formato(vR[i])}</td><td>${formato(vL[i])}</td></tr>`;
    });
    document.querySelector("#tabla tbody").innerHTML = tbody;

    // Gráficas
    crearGrafica("graficaI", tiempos, corrientes, "Corriente i(t)", "#007BFF");
    crearGrafica("graficaVR", tiempos, vR, "Voltaje en la resistencia v_R(t)", "#D32F2F");
    crearGrafica("graficaVL", tiempos, vL, "Voltaje en la inductancia v_L(t)", "#D32F2F");

    // Fórmulas debajo
    document.getElementById("formulaI").innerHTML = `<strong>i(t) = ${formato(I0)} × e<sup>-t/${formato(tau)}</sup> A</strong><br>Ejemplo: en t=0 → i(0) = ${formato(I0)} A`;
    document.getElementById("formulaVR").innerHTML = `<strong>v<sub>R</sub>(t) = ${formato(I0*R)} × e<sup>-t/${formato(tau)}</sup> V</strong><br>En t=0 → v<sub>R</sub>(0) = ${formato(I0*R)} V`;
    document.getElementById("formulaVL").innerHTML = `<strong>v<sub>L</sub>(t) = −${formato(I0*R)} × e<sup>-t/${formato(tau)}</sup> V</strong><br>En t=0 → v<sub>L</sub>(0) = −${formato(I0*R)} V`;

    document.getElementById("results").style.display = "block";
    window.scrollTo(0, document.getElementById("results").offsetTop);
}

function crearGrafica(id, labels, data, titulo, color) {
    new Chart(document.getElementById(id), {
        type: 'line',
        data: { labels: labels, datasets: [{ label: titulo, data: data.map(d => Number(d.toFixed(3))), borderColor: color, backgroundColor: color+'33', fill: false, tension: 0.3 }] },
        options: { responsive: true, scales: { x: { title: { display: true, text: 'Tiempo (s)' }}} }
    });
}
</script>
</body>
</html>
