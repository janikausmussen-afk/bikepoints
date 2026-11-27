<!DOCTYPE html>
<html lang="de">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>BikePoints – Schulaktion</title>

<style>
:root {
    --green: #198754;
    --dark: #17352b;
    --bg: #f2f7f3;
    --white: #ffffff;
}

* {
    box-sizing: border-box;
}

body {
    margin: 0;
    font-family: Arial, sans-serif;
    background: var(--bg);
    color: #222;
}

header {
    background: var(--dark);
    color: white;
    padding: 24px 15px;
    text-align: center;
}

header h1 {
    margin: 0;
    font-size: 30px;
}

header p {
    margin-bottom: 0;
}

nav {
    display: flex;
    justify-content: center;
    flex-wrap: wrap;
    gap: 8px;
    padding: 12px;
    background: white;
}

button {
    background: var(--green);
    color: white;
    border: none;
    padding: 11px 15px;
    border-radius: 8px;
    cursor: pointer;
    font-size: 15px;
}

button:hover {
    filter: brightness(.92);
}

button.secondary {
    background: #52665c;
}

button.danger {
    background: #bd3434;
}

main {
    max-width: 1000px;
    margin: 22px auto;
    padding: 0 14px;
}

.card {
    background: white;
    padding: 20px;
    margin-bottom: 18px;
    border-radius: 14px;
    box-shadow: 0 3px 12px #0000000b;
}

h2 {
    margin-top: 0;
    color: var(--dark);
}

input, select {
    width: 100%;
    padding: 11px;
    margin: 6px 0 12px;
    border: 1px solid #ccc;
    border-radius: 7px;
    font-size: 16px;
}

label {
    font-weight: bold;
}

.hidden {
    display: none;
}

.stats {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(140px, 1fr));
    gap: 12px;
}

.stat {
    padding: 16px;
    background: #e5f4e9;
    border-radius: 10px;
    text-align: center;
}

.stat strong {
    display: block;
    font-size: 28px;
    color: var(--green);
}

table {
    width: 100%;
    border-collapse: collapse;
    margin-top: 12px;
}

th, td {
    text-align: left;
    padding: 10px;
    border-bottom: 1px solid #ddd;
}

th {
    background: #edf5ef;
}

.table-wrap {
    overflow-x: auto;
}

.progress {
    background: #ddd;
    border-radius: 20px;
    height: 12px;
    overflow: hidden;
    min-width: 80px;
}

.progress div {
    background: var(--green);
    height: 100%;
}

.notice {
    background: #fff3cd;
    padding: 12px;
    border-radius: 8px;
    line-height: 1.5;
}

.success {
    color: #14743c;
    font-weight: bold;
}

.site-footer {
    background: #111;
    color: white;
    min-height: 76px;
    display: flex;
    align-items: center;
    padding: 12px 22px;
    margin-top: 32px;
}
.flg-mark {
    display: inline-flex;
    align-items: center;
    gap: 10px;
    color: white;
    text-decoration: none;
    font-weight: bold;
    letter-spacing: .08em;
}
.flg-shield {
    display: inline-flex;
    align-items: center;
    justify-content: center;
    width: 42px;
    height: 42px;
    border: 2px solid white;
    border-radius: 7px 7px 13px 13px;
    font-size: 13px;
    letter-spacing: 0;
}
.flg-caption { font-size: 12px; opacity: .85; letter-spacing: .02em; }


.search-box { margin: 8px 0 14px; }
.goal-track { background:#ddd; border-radius:20px; height:20px; overflow:hidden; margin:12px 0; }
.goal-track div { height:100%; background:var(--green); width:0; transition:width .25s; }
.small-note { color:#52665c; font-size:13px; }
.chart-wrap { width:100%; overflow-x:auto; }
.chart-wrap svg { display:block; width:100%; min-width:320px; height:240px; }

@media (max-width: 600px) {
    .site-footer { justify-content: center; }
    header h1 {
        font-size: 24px;
    }

    .card {
        padding: 15px;
    }
}
</style>
</head>

<body>

<header>
    <h1>🚲 BikePoints</h1>
    <p>Fahrrad fahren für eine bessere Umwelt!</p>
</header>

<nav>
    <button onclick="showPage('home')">🏡 Übersicht</button>
    <button onclick="showPage('students')">🧑 Schüler</button>
    <button onclick="showPage('scanner')"><b style="color: orange;">🖊️ Stempelgerät</b></button>
    <button onclick="showPage('trips')">Einzelfahrtenübersicht</button>
    <button onclick="showPage('leaderboard')">🏆 Rangliste</button>
    <button onclick="showPage('classes')">🏫 Klassen</button>
    <button onclick="showPage('timeline')">📈 Entwicklung</button>
    <button onclick="showPage('goal')">🎯 Schulziel</button>
    <button onclick="showPage('results')">Ergebnisse</button>
    <button onclick="showPage('rights')">Rechte</button>
</nav>

<main>

<section id="home" class="page">
    <div class="card">
        <h2>Willkommen bei BikePoints!</h2>
        <p>Sammelt Stempel, wenn ihr mit dem Fahrrad zur Schule kommt.</p>

        <div class="stats">
            <div class="stat">
                <strong id="totalStudents">0</strong>
                Schüler
            </div>

            <div class="stat">
                <strong id="totalStamps">0</strong>
                Stempel insgesamt
            </div>

        </div>
    </div>

    <div class="card">
        <h2>So funktioniert es</h2>
        <p>1. Namen und Klasse eintragen – BikePoints vergibt automatisch eine freie dreistellige Nummer.</p>
        <p>2. Beim Radfahren wird die Nummer am Stempelgerät eingegeben und ein Stempel vergeben.</p>
        <p>3. In der Einzelfahrtenübersicht stehen die aktiven Schüler nach Stempelzahl sortiert.</p>
        <p>4. Sichere regelmäßig eine Backup-Datei. Browserdaten allein sind <b>nicht</b> gegen das Löschen der Browserdaten geschützt.</p>
    </div>
</section>

<section id="students" class="page hidden">
    <div class="card">
        <h2>➕ Schüler hinzufügen</h2>

        <form id="studentForm">
            <p>Die Schülernummer wird automatisch vergeben.</p>
            <label for="nextStudentNumber">Nächste freie Nummer</label>
            <input id="nextStudentNumber" type="text" readonly value="001">

            <label for="studentName">Name</label>
            <input id="studentName"
                   maxlength="60"
                   required
                   placeholder="Vorname des Schülers">

            <label for="studentClass">Klasse</label>
            <input id="studentClass"
                   maxlength="20"
                   placeholder="z. B. 9a">

            <button type="submit">Schüler anlegen</button>
        </form>
    </div>

    <div class="card">
        <h2>📋 Schülerliste</h2>
        <label for="studentSearch">🔎 Schüler suchen</label>
        <input id="studentSearch" class="search-box" type="search" placeholder="Name, Nummer oder Klasse eingeben" oninput="renderAll()">
        <div class="table-wrap">
            <table>
                <thead>
                    <tr>
                        <th>Nummer</th>
                        <th>Name</th>
                        <th>Klasse</th>
                        <th>Stempel</th>
                        <th>Aktionen</th>
                    </tr>
                </thead>
                <tbody id="studentTable"></tbody>
            </table>
        </div>
    </div>
</section>

<section id="scanner" class="page hidden">
    <div class="card">
        <h2>🖊️ Stempelgerät</h2>

        <p>Gib die dreistellige Schülernummer ein.</p>

        <label for="manualId">Schülernummer</label>
        <input id="manualId"
               type="text"
               inputmode="numeric"
               maxlength="3"
               placeholder="z. B. 123">

        <button onclick="selectManualStudent()">Schüler suchen</button>

        <div id="selectedStudent" class="hidden">
            <h3 id="selectedName"></h3>
            <p>Schülernummer: <strong id="selectedNumber"></strong></p>
            <p>Aktueller Stand: <strong id="selectedCount"></strong>/90</p>

            <button onclick="giveStamp()">+1 Stempel vergeben</button>
            <button class="secondary" onclick="undoLastStamp()">↩️ Letzten Stempel rückgängig</button>
            <p id="stampMessage"></p>
        </div>
    </div>
</section>

<section id="trips" class="page hidden">
    <div class="card">
        <h2>🚲 Einzelfahrtenübersicht</h2>
        <p>Alle aktiven Schüler, sortiert nach der Anzahl ihrer erfassten Fahrten. Der Balken zeigt den Fortschritt bis zu 90 Stempeln.</p>
        <div class="table-wrap">
            <table>
                <thead><tr><th>Platz</th><th>Nummer</th><th>Name</th><th>Klasse</th><th>Fahrten / Stempel</th><th>Fortschritt</th></tr></thead>
                <tbody id="tripsTable"></tbody>
            </table>
        </div>
    </div>
</section>

<section id="leaderboard" class="page hidden">
    <div class="card">
        <h2>🏆 Rangliste der aktivsten Radfahrer</h2>
        <p>Die Rangliste wird automatisch nach der Anzahl der Stempel sortiert.</p>
        <div class="table-wrap">
            <table><thead><tr><th>Platz</th><th>Schüler</th><th>Klasse</th><th>Stempel</th><th>Aktionen</th><th>Fortschritt</th></tr></thead>
            <tbody id="leaderboardTable"></tbody></table>
        </div>
    </div>
</section>

<section id="classes" class="page hidden">
    <div class="card">
        <h2>🏫 Klassenvergleich</h2>
        <p>Vergleich der gesamten Stempelzahl und des Durchschnitts pro Schüler.</p>
        <div class="table-wrap">
            <table><thead><tr><th>Platz</th><th>Klasse</th><th>Schüler</th><th>Stempel insgesamt</th><th>Ø pro Schüler</th></tr></thead>
            <tbody id="classesTable"></tbody></table>
        </div>
    </div>
</section>

<section id="timeline" class="page hidden">
    <div class="card">
        <h2>📈 Entwicklung über die Zeit</h2>
        <p>Das Diagramm zeigt die insgesamt vergebenen Stempel pro Tag. Frühere Stempel ohne gespeichertes Datum sind nicht enthalten.</p>
        <div id="timelineSummary"></div>
        <div class="chart-wrap" id="timelineChart"></div>
    </div>
</section>

<section id="goal" class="page hidden">
    <div class="card">
        <h2>🎯 Gemeinsames Schulziel</h2>
        <p>Legt ein gemeinsames Ziel für alle Schüler fest.</p>
        <form id="goalForm">
            <label for="goalTarget">Ziel: Anzahl der Stempel</label>
            <input id="goalTarget" type="number" min="1" max="1000000" step="1" required value="1000">
            <button type="submit">Schulziel speichern</button>
        </form>
        <h3 id="goalStatus">0 von 1.000 Stempeln</h3>
        <div class="goal-track"><div id="goalFill"></div></div>
        <p id="goalMessage" class="success"></p>
    </div>
</section>

<section id="results" class="page hidden">
    <div class="card">
        <h2>📊 Ergebnisse</h2>

        <button onclick="exportCSV()">CSV für Excel herunterladen</button>
        <button class="secondary" onclick="renderAll()">Aktualisieren</button>

        <div class="table-wrap">
            <table>
                <thead>
                    <tr>
                        <th>Nummer</th>
                        <th>Schüler</th>
                        <th>Klasse</th>
                        <th>Stempel</th>
                        <th>Fortschritt</th>
                    </tr>
                </thead>
                <tbody id="resultsTable"></tbody>
            </table>
        </div>
    </div>

    <div class="card">
        <h2>⚙️ Daten verwalten</h2>
        <p>Erstelle eine Backup-Datei, die du auch nach dem Löschen von Browserdaten wieder importieren kannst. Die lokale Speicherung allein kann durch das Löschen der Browserdaten verloren gehen.</p>
        <button onclick="exportBackup()">Backup-Datei herunterladen</button>
        <button class="secondary" onclick="document.getElementById('backupFile').click()">Backup importieren</button>
        <input id="backupFile" type="file" accept="application/json,.json" style="display:none" onchange="importBackup(event)">
        <p id="backupMessage" aria-live="polite"></p>
        <button class="danger" onclick="resetData()">
            Alle Daten löschen
        </button>
    </div>
</section>

<section id="rights" class="page hidden">
    <div class="card">
	Alle Rechte sind dem Eigentümer Janik Asmussen vorbehalten. Rechtsweg ausgeschlosssen.
	Bei Fragen wenden sie sich bitte an janik.asmussen@dg-bamberg.de oder an Juni Asmussen.
    </div>
</section>

</main>

<footer class="site-footer">
    <a class="flg-mark" href="https://franz-ludwig-gymnasium.de/" target="_blank" rel="noopener noreferrer" aria-label="FLG Bamberg – offizielle Website">
        <span class="flg-shield">FLG</span>
        <span>FLG BAMBERG<br><span class="flg-caption">Franz-Ludwig-Gymnasium</span></span>
    </a>
</footer>

<script>
"use strict";

const MAX_STAMPS = 90;
const STORAGE_KEY = "bikepoints_data_v1";
const HISTORY_KEY = "bikepoints_history_v1";
const GOAL_KEY = "bikepoints_goal_v1";

let students = loadStudents();
let stampHistory = loadHistory();
let schoolGoal = loadGoal();
let selectedStudentNumber = null;

function loadStudents() {
    try {
        const data = JSON.parse(localStorage.getItem(STORAGE_KEY) || "[]");

        if (!Array.isArray(data)) return [];

        return data.filter(s =>
            s &&
            typeof s.number === "string" &&
            /^[0-9]{3}$/.test(s.number) &&
            typeof s.name === "string" &&
            Number.isInteger(s.stamps) &&
            s.stamps >= 0 &&
            s.stamps <= MAX_STAMPS
        );
    } catch {
        return [];
    }
}

function saveStudents() {
    localStorage.setItem(STORAGE_KEY, JSON.stringify(students));
}

function loadHistory() {
    try {
        const data = JSON.parse(localStorage.getItem(HISTORY_KEY) || "[]");
        return Array.isArray(data) ? data.filter(e => e && typeof e.number === "string" && typeof e.date === "string") : [];
    } catch { return []; }
}

function saveHistory() {
    localStorage.setItem(HISTORY_KEY, JSON.stringify(stampHistory));
}

function loadGoal() {
    const value = Number(localStorage.getItem(GOAL_KEY) || 1000);
    return Number.isInteger(value) && value > 0 ? value : 1000;
}

function saveGoal() {
    localStorage.setItem(GOAL_KEY, String(schoolGoal));
}

function getNextStudentNumber() {
    const used = new Set(students.map(s => Number(s.number)));
    for (let n = 1; n <= 999; n++) {
        if (!used.has(n)) return String(n).padStart(3, "0");
    }
    return null;
}

function updateNextStudentNumber() {
    const field = document.getElementById("nextStudentNumber");
    if (!field) return;
    field.value = getNextStudentNumber() || "Keine Nummer frei";
}

function showPage(pageId) {
    document.querySelectorAll(".page").forEach(page => {
        page.classList.add("hidden");
    });

    document.getElementById(pageId).classList.remove("hidden");
    renderAll();
}

document.getElementById("studentForm").addEventListener("submit", event => {
    event.preventDefault();

    const number = getNextStudentNumber();
    const name = document.getElementById("studentName").value.trim();
    const studentClass = document.getElementById("studentClass").value.trim();

    if (!number) {
        alert("Alle 999 dreistelligen Nummern sind vergeben.");
        return;
    }

    if (!name) {
        alert("Bitte gib einen Namen ein.");
        return;
    }

    students.push({
        number,
        name,
        studentClass,
        stamps: 0
    });

    saveStudents();
    event.target.reset();
    renderAll();

    alert("Schüler wurde angelegt!");
});

function renderAll() {
    renderStudents();

    renderResults();
    renderTrips();
    renderLeaderboard();
    renderClasses();
    renderTimeline();
    renderGoal();
    updateNextStudentNumber();

    document.getElementById("totalStudents").textContent = students.length;

    document.getElementById("totalStamps").textContent =
        students.reduce((sum, s) => sum + s.stamps, 0);


    if (selectedStudentNumber !== null) {
        updateSelectedStudent();
    }
}

function getVisibleStudents() {
    const search = (document.getElementById("studentSearch")?.value || "").trim().toLocaleLowerCase("de");
    if (!search) return [...students];
    return students.filter(s => [s.name, s.number, s.studentClass || ""].some(v => String(v).toLocaleLowerCase("de").includes(search)));
}

function renderStudents() {
    const table = document.getElementById("studentTable");
    table.replaceChildren();

    getVisibleStudents().forEach(student => {
        const row = document.createElement("tr");

        appendTextCell(row, student.number);
        appendTextCell(row, student.name);
        appendTextCell(row, student.studentClass || "–");
        appendTextCell(row, `${student.stamps}/${MAX_STAMPS}`);

        const actionsCell = document.createElement("td");
        const editButton = document.createElement("button");
        editButton.type = "button";
        editButton.textContent = "✏️ Bearbeiten";
        editButton.addEventListener("click", () => editStudent(student.number));
        actionsCell.appendChild(editButton);
        row.appendChild(actionsCell);

        table.appendChild(row);
    });
}

function editStudent(number) {
    const student = students.find(s => s.number === number);

    if (!student) {
        alert("Schüler wurde nicht gefunden.");
        return;
    }

    const newName = prompt("Name des Schülers ändern:", student.name);
    if (newName === null) return;

    if (!newName.trim()) {
        alert("Der Name darf nicht leer sein.");
        return;
    }

    const newClass = prompt("Klasse des Schülers ändern:", student.studentClass || "");
    if (newClass === null) return;

    student.name = newName.trim();
    student.studentClass = newClass.trim();

    saveStudents();
    renderAll();

    alert("Schülerdaten wurden gespeichert!");
}

function renderResults() {
    const table = document.getElementById("resultsTable");
    table.replaceChildren();

    getVisibleStudents()
        .sort((a, b) => b.stamps - a.stamps || a.name.localeCompare(b.name, "de"))
        .forEach(student => {
            const row = document.createElement("tr");

            appendTextCell(row, student.number);
            appendTextCell(row, student.name);
            appendTextCell(row, student.studentClass || "–");
            appendTextCell(row, `${student.stamps}/${MAX_STAMPS}`);

            const progressCell = document.createElement("td");
            const bar = document.createElement("div");
            bar.className = "progress";

            const fill = document.createElement("div");
            fill.style.width = `${student.stamps / MAX_STAMPS * 100}%`;

            bar.appendChild(fill);
            progressCell.appendChild(bar);
            row.appendChild(progressCell);

            table.appendChild(row);
        });
}

function renderTrips() {
    const table = document.getElementById("tripsTable");
    if (!table) return;
    table.replaceChildren();

    getVisibleStudents().sort((a, b) => b.stamps - a.stamps || a.name.localeCompare(b.name, "de"))
        .forEach((student, index) => {
            const row = document.createElement("tr");
            appendTextCell(row, String(index + 1));
            appendTextCell(row, student.number);
            appendTextCell(row, student.name);
            appendTextCell(row, student.studentClass || "–");
            appendTextCell(row, `${student.stamps}/${MAX_STAMPS}`);

            const progressCell = document.createElement("td");
            const bar = document.createElement("div");
            bar.className = "progress";
            const fill = document.createElement("div");
            fill.style.width = `${student.stamps / MAX_STAMPS * 100}%`;
            bar.appendChild(fill);
            progressCell.appendChild(bar);
            row.appendChild(progressCell);
            table.appendChild(row);
        });
}

function appendProgressCell(row, student) {
    const cell = document.createElement("td");
    const bar = document.createElement("div");
    bar.className = "progress";
    const fill = document.createElement("div");
    fill.style.width = `${Math.min(100, student.stamps / MAX_STAMPS * 100)}%`;
    bar.appendChild(fill);
    cell.appendChild(bar);
    row.appendChild(cell);
}

function renderLeaderboard() {
    const table = document.getElementById("leaderboardTable");
    if (!table) return;
    table.replaceChildren();
    const sorted = getVisibleStudents().sort((a,b) => b.stamps-a.stamps || a.name.localeCompare(b.name,"de"));
    let lastStamps = null, rank = 0;
    sorted.forEach((student, index) => {
        if (student.stamps !== lastStamps) rank = index + 1;
        lastStamps = student.stamps;
        const row = document.createElement("tr");
        appendTextCell(row, rank === 1 ? "🥇 1" : rank === 2 ? "🥈 2" : rank === 3 ? "🥉 3" : String(rank));
        appendTextCell(row, student.name);
        appendTextCell(row, student.studentClass || "–");
        appendTextCell(row, String(student.stamps));
        appendProgressCell(row, student);
        table.appendChild(row);
    });
}

function renderClasses() {
    const table = document.getElementById("classesTable");
    if (!table) return;
    table.replaceChildren();
    const groups = new Map();
    getVisibleStudents().forEach(s => {
        const cls = (s.studentClass || "").trim() || "Ohne Klasse";
        if (!groups.has(cls)) groups.set(cls, {name: cls, students: 0, stamps: 0});
        const g = groups.get(cls); g.students++; g.stamps += s.stamps;
    });
    [...groups.values()].sort((a,b) => b.stamps-a.stamps || a.name.localeCompare(b.name,"de"))
        .forEach((g,i) => {
            const row = document.createElement("tr");
            appendTextCell(row, String(i+1));
            appendTextCell(row, g.name);
            appendTextCell(row, String(g.students));
            appendTextCell(row, String(g.stamps));
            appendTextCell(row, g.students ? (g.stamps/g.students).toLocaleString("de-DE",{maximumFractionDigits:1}) : "0");
            table.appendChild(row);
        });
}

function renderTimeline() {
    const chart = document.getElementById("timelineChart");
    const summary = document.getElementById("timelineSummary");
    if (!chart || !summary) return;
    const counts = new Map();
    stampHistory.forEach(e => {
        const date = e.date.slice(0,10);
        if (date) counts.set(date, (counts.get(date)||0)+1);
    });
    const data = [...counts.entries()].sort((a,b) => a[0].localeCompare(b[0]));
    summary.textContent = `Erfasste Stempel mit Datum: ${data.reduce((sum, x)=>sum+x[1],0)} · Tage mit Fahrten: ${data.length}`;
    chart.replaceChildren();
    if (!data.length) {
        chart.textContent = "Noch keine datierten Fahrten vorhanden. Neue Stempel erscheinen hier automatisch.";
        return;
    }
    const width = Math.max(320, data.length * 65), height = 220, pad = 32;
    const max = Math.max(1, ...data.map(d=>d[1]));
    const points = data.map((d,i) => {
        const x = data.length === 1 ? width/2 : pad + i*(width-2*pad)/(data.length-1);
        const y = height-pad-(d[1]/max)*(height-2*pad);
        return `${x},${y}`;
    }).join(" ");
    const svg = document.createElementNS("http://www.w3.org/2000/svg","svg");
    svg.setAttribute("viewBox",`0 0 ${width} ${height}`);
    svg.setAttribute("role","img"); svg.setAttribute("aria-label","Stempel pro Tag");
    const poly = document.createElementNS(svg.namespaceURI,"polyline");
    poly.setAttribute("points",points); poly.setAttribute("fill","none"); poly.setAttribute("stroke","#198754"); poly.setAttribute("stroke-width","3");
    svg.appendChild(poly);
    data.forEach((d,i)=>{
        const x = data.length === 1 ? width/2 : pad + i*(width-2*pad)/(data.length-1);
        const y = height-pad-(d[1]/max)*(height-2*pad);
        const circle = document.createElementNS(svg.namespaceURI,"circle");
        circle.setAttribute("cx",x); circle.setAttribute("cy",y); circle.setAttribute("r","4"); circle.setAttribute("fill","#198754");
        const title = document.createElementNS(svg.namespaceURI,"title"); title.textContent = `${d[0]}: ${d[1]} Stempel`; circle.appendChild(title); svg.appendChild(circle);
        const label = document.createElementNS(svg.namespaceURI,"text");
        label.setAttribute("x",x); label.setAttribute("y",height-8); label.setAttribute("font-size","10"); label.setAttribute("text-anchor","middle");
        label.textContent = d[0].slice(5); svg.appendChild(label);
    });
    chart.appendChild(svg);
}

function renderGoal() {
    const targetField = document.getElementById("goalTarget");
    if (!targetField) return;
    if (document.activeElement !== targetField) targetField.value = schoolGoal;
    const total = students.reduce((sum,s)=>sum+s.stamps,0);
    const percent = Math.min(100, total / schoolGoal * 100);
    document.getElementById("goalStatus").textContent = `${total.toLocaleString("de-DE")} von ${schoolGoal.toLocaleString("de-DE")} Stempeln (${percent.toLocaleString("de-DE",{maximumFractionDigits:1})} %)`;
    document.getElementById("goalFill").style.width = `${percent}%`;
    document.getElementById("goalMessage").textContent = total >= schoolGoal ? "🎉 Ziel erreicht! Stark geradelt!" : "";
}

document.getElementById("goalForm").addEventListener("submit", event => {
    event.preventDefault();
    const value = Number(document.getElementById("goalTarget").value);
    if (!Number.isInteger(value) || value < 1 || value > 1000000) {
        alert("Bitte gib ein Ziel zwischen 1 und 1.000.000 ein."); return;
    }
    schoolGoal = value;
    saveGoal();
    renderGoal();
});

function undoLastStamp() {
    const last = stampHistory[stampHistory.length - 1];
    if (!last) {
        alert("Es gibt keinen gespeicherten Stempel, den du rückgängig machen kannst. Ältere Stempel ohne Zeitstempel können nicht automatisch zugeordnet werden.");
        return;
    }
    const student = students.find(s => s.number === last.number);
    if (!student || student.stamps < 1) {
        alert("Der letzte Stempel kann nicht sicher zugeordnet werden.");
        return;
    }
    if (!confirm(`Den letzten Stempel für ${student.name} rückgängig machen?`)) return;
    student.stamps -= 1;
    stampHistory.pop();
    saveStudents();
    saveHistory();
    renderAll();
    if (selectedStudentNumber) updateSelectedStudent();
    document.getElementById("stampMessage").textContent = "Letzter Stempel wurde rückgängig gemacht.";
}

function exportBackup() {
    const backup = {
        app: "BikePoints",
        version: 1,
        exportedAt: new Date().toISOString(),
        students,
        stampHistory,
        schoolGoal
    };
    const blob = new Blob([JSON.stringify(backup, null, 2)], { type: "application/json" });
    const url = URL.createObjectURL(blob);
    const link = document.createElement("a");
    link.href = url;
    link.download = `bikepoints-backup-${new Date().toISOString().slice(0, 10)}.json`;
    link.click();
    setTimeout(() => URL.revokeObjectURL(url), 1000);
    document.getElementById("backupMessage").textContent = "Backup wurde heruntergeladen. Bewahre die Datei an einem sicheren Ort auf.";
}

function importBackup(event) {
    const file = event.target.files && event.target.files[0];
    if (!file) return;
    const reader = new FileReader();
    reader.onload = () => {
        try {
            const parsed = JSON.parse(String(reader.result));
            const incoming = Array.isArray(parsed) ? parsed : parsed.students;
            if (!Array.isArray(incoming)) throw new Error("Keine Schülerliste gefunden.");
            const valid = incoming.filter(s => s && typeof s.number === "string" && /^[0-9]{3}$/.test(s.number)
                && typeof s.name === "string" && Number.isInteger(s.stamps) && s.stamps >= 0 && s.stamps <= MAX_STAMPS)
                .map(s => ({ number: s.number, name: s.name, studentClass: String(s.studentClass || ""), stamps: s.stamps }));
            if (valid.length !== incoming.length) throw new Error("Die Datei enthält ungültige Schülerdaten.");
            const nums = valid.map(s => s.number);
            if (new Set(nums).size !== nums.length) throw new Error("Die Datei enthält doppelte Schülernummern.");
            if (!confirm(`${valid.length} Schüler aus dem Backup laden? Die aktuellen Daten werden ersetzt.`)) return;
            students = valid;
            stampHistory = Array.isArray(parsed.stampHistory) ? parsed.stampHistory.filter(e => e && typeof e.number === "string" && typeof e.date === "string" && valid.some(s => s.number === e.number)) : [];
            schoolGoal = Number.isInteger(parsed.schoolGoal) && parsed.schoolGoal > 0 ? parsed.schoolGoal : 1000;
            selectedStudentNumber = null;
            saveStudents();
            saveHistory();
            saveGoal();
            renderAll();
            document.getElementById("selectedStudent").classList.add("hidden");
            document.getElementById("backupMessage").textContent = "Backup erfolgreich importiert.";
        } catch (error) {
            alert("Backup konnte nicht importiert werden: " + error.message);
        } finally {
            event.target.value = "";
        }
    };
    reader.readAsText(file);
}

function appendTextCell(row, value) {
    const cell = document.createElement("td");
    cell.textContent = value;
    row.appendChild(cell);
}

function selectManualStudent() {
    const number = document.getElementById("manualId").value.trim();

    if (!/^[0-9]{3}$/.test(number)) {
        alert("Bitte gib genau drei Ziffern ein.");
        return;
    }

    const student = students.find(s => s.number === number);

    if (!student) {
        alert("Kein Schüler mit dieser Nummer gefunden.");
        return;
    }

    selectedStudentNumber = student.number;
    document.getElementById("selectedStudent").classList.remove("hidden");

    updateSelectedStudent();
}

function updateSelectedStudent() {
    const student = students.find(
        s => s.number === selectedStudentNumber
    );

    if (!student) {
        selectedStudentNumber = null;
        document.getElementById("selectedStudent").classList.add("hidden");
        return;
    }

    document.getElementById("selectedName").textContent = student.name;
    document.getElementById("selectedNumber").textContent = student.number;
    document.getElementById("selectedCount").textContent = student.stamps;
}

function giveStamp() {
    const student = students.find(
        s => s.number === selectedStudentNumber
    );

    if (!student) return;

    if (student.stamps >= MAX_STAMPS) {
        document.getElementById("stampMessage").textContent =
            "Dieser Schüler hat bereits alle 90 Stempel!";
        return;
    }

    student.stamps += 1;
    stampHistory.push({ number: student.number, date: new Date().toISOString() });

    saveStudents();
    saveHistory();
    renderAll();

    document.getElementById("stampMessage").textContent =
        "Stempel vergeben! 🚲";
}

function csvEscape(value) {
    let text = String(value ?? "");

    if (/^[\s]*[=+\-@]/.test(text)) {
        text = "'" + text;
    }

    return '"' + text.replace(/"/g, '""') + '"';
}

function exportCSV() {
    const rows = [
        ["Nummer", "Name", "Klasse", "Stempel", "Maximum"],
        ...students.map(s => [
            s.number,
            s.name,
            s.studentClass,
            s.stamps,
            MAX_STAMPS
        ])
    ];

    const csv = "\uFEFF" +
        rows.map(row => row.map(csvEscape).join(";")).join("\r\n");

    const blob = new Blob([csv], {
        type: "text/csv;charset=utf-8;"
    });

    const url = URL.createObjectURL(blob);
    const link = document.createElement("a");

    link.href = url;
    link.download = "bikepoints-ergebnisse.csv";
    link.click();

    setTimeout(() => URL.revokeObjectURL(url), 1000);
}

function resetData() {
    if (!confirm("Wirklich alle Daten löschen?")) return;

    students = [];
    selectedStudentNumber = null;

    localStorage.removeItem(STORAGE_KEY);
    localStorage.removeItem(HISTORY_KEY);
    localStorage.removeItem(GOAL_KEY);
    stampHistory = [];
    schoolGoal = 1000;

    document.getElementById("selectedStudent").classList.add("hidden");

    renderAll();
}

renderAll();
</script>

</body>
</html>
