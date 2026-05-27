
<!DOCTYPE html>
<html lang="fr">
<head>
<script src="https://cdnjs.cloudflare.com/ajax/libs/jspdf/2.5.1/jspdf.umd.min.js"></script>

<meta charset="UTF-8">
<title>Gestion Stagiaires - Armée de Terre</title>

<style>
	.footer-bar {
		position: fixed;
		bottom: 0;
		left: 0;
		width: 100%;
		background-color: #1f2a1f;
		border-top: 2px solid #6b8e23;
		padding: 10px;
		display: flex;
		justify-content: center;
		gap: 15px;
		height: 60px; /* ✅ fixe la hauteur */
	}

	.footer-bar button,
	.footer-bar .file-label {
		background-color: #3b4c3c;
		color: white;
		border: 1px solid #6b8e23;
		padding: 8px 12px;
		cursor: pointer;
	}

	.footer-bar button:hover,
	.footer-bar .file-label:hover {
		background-color: #6b8e23;
	}

	/* cache le vrai input file */
	.file-label input {
		display: none;
	}


    body {
		padding-bottom: 70px; /* ✅ légèrement > hauteur footer */
        font-family: "Courier New", monospace;
        background-color: #2e3b2f;
        color: #e5e5e5;
        margin: 20px;
    }

    h1, h2 {
        color: #c4d7a4;
        border-bottom: 2px solid #556b2f;
        padding-bottom: 5px;
    }

    input, button {
        background-color: #3b4c3c;
        color: white;
        border: 1px solid #6b8e23;
        padding: 5px;
        margin: 2px;
    }

    button:hover {
        background-color: #6b8e23;
        cursor: pointer;
    }

    table {
        border-collapse: collapse;
        width: 100%;
        margin-top: 10px;
        background-color: #3b4c3c;
    }

    th {
        background-color: #556b2f;
    }

    th, td {
        border: 1px solid #6b8e23;
        padding: 6px;
        text-align: center;
    }

    .topbar {
        margin-bottom: 15px;
    }
</style>

</head>

<body>
<h1>Gestion des Stagiaires</h1>

<!-- STAGIAIRES -->
<h2>Stagiaires</h2>
<input id="stagiaireNom" placeholder="Nom">
<button onclick="addStagiaire()">Ajouter</button>

<table id="stagiairesTable"></table>

<!-- MATIERES -->
<h2>Matières</h2>
<input id="matiereNom" placeholder="Nom">
<input id="matiereCoef" type="number" placeholder="Coef">
<button onclick="addMatiere()">Ajouter</button>

<table id="matieresTable"></table>

<!-- NOTES -->
<h2>Notes</h2>
<div id="notesSection"></div>

<!-- CLASSEMENT -->
<h2>Classement</h2>
<table id="classementTable"></table>

<script>
let stagiaires = [];
let matieres = [];
let notes = {};

/* PDF */
async function exportPDF() {
    const { jsPDF } = window.jspdf;
    const doc = new jsPDF();

    const classement = stagiaires
        .map(s => ({ nom: s, moy: moyenne(s) }))
        .sort((a,b) => b.moy - a.moy);

    let y = 10;

    classement.forEach((stagiaireObj, index) => {
        const s = stagiaireObj.nom;

        // Nouvelle page après le premier
        if (index > 0) {
            doc.addPage();
            y = 10;
        }

        // Titre
        doc.setFont("courier", "bold");
        doc.setFontSize(16);
        doc.text("BULLETIN DE RESULTATS", 105, y, { align: "center" });

        y += 10;
        doc.setFontSize(12);
        doc.text("Centre de formation - Armée de Terre", 105, y, { align: "center" });

        y += 15;

        // Infos stagiaire
        doc.setFont("courier", "normal");
        doc.text("Nom : " + s, 10, y);
        y += 8;
        doc.text("Classement : " + (index + 1), 10, y);
        y += 12;

        // Tableau notes
        doc.text("Matière", 10, y);
        doc.text("Note", 90, y);
        doc.text("Coef", 120, y);
        y += 5;

        doc.line(10, y, 200, y);
        y += 5;

        matieres.forEach(m => {
            const n = notes[s]?.[m.nom];

            let texteNote = "-";
            if (n) {
                if (n.dispense) {
                    texteNote = "DISP";
                } else if (n.note !== undefined) {
                    texteNote = n.note;
                }
            }

            doc.text(m.nom, 10, y);
            doc.text(String(texteNote), 90, y);
            doc.text(String(m.coef), 120, y);
            y += 7;
        });

        y += 5;
        doc.line(10, y, 200, y);

        y += 10;

        // Moyenne
        doc.setFont("courier", "bold");
        doc.text("MOYENNE GENERALE : " + moyenne(s).toFixed(2), 10, y);

        y += 10;

        // Mention
        let mention = "";
        const moy = moyenne(s);

        if (moy >= 16) mention = "TRES BIEN";
        else if (moy >= 14) mention = "BIEN";
        else if (moy >= 12) mention = "ASSEZ BIEN";
        else if (moy >= 10) mention = "PASSABLE";
        else mention = "INSUFFISANT";

        doc.text("MENTION : " + mention, 10, y);

        y += 15;

        doc.setFont("courier", "italic");
        doc.text("Document officiel - Armée de Terre", 105, 280, { align: "center" });
    });

    doc.save("bulletins_stagiaires.pdf");
}
``

/* EXPORT */
function exportData() {
    const data = { stagiaires, matieres, notes };
    const blob = new Blob([JSON.stringify(data, null, 2)], {type:"application/json"});
    const url = URL.createObjectURL(blob);

    const a = document.createElement("a");
    a.href = url;
    a.download = "sauvegarde_stagiaires.json";
    a.click();
}

/* IMPORT */
function importData(event) {
    const file = event.target.files[0];
    if (!file) return;

    const reader = new FileReader();
    reader.onload = function(e) {
        const data = JSON.parse(e.target.result);
        stagiaires = data.stagiaires || [];
        matieres = data.matieres || [];
        notes = data.notes || {};
        render();
    };
    reader.readAsText(file);
}

/* STAGIAIRES */
function addStagiaire() {
    const nom = stagiaireNom.value.trim();
    if (!nom) return;

    stagiaires.push(nom);
    notes[nom] = {};
    stagiaireNom.value = "";
    render();
}

function removeStagiaire(nom) {
    stagiaires = stagiaires.filter(s => s !== nom);
    delete notes[nom];
    render();
}

function renderStagiaires() {
    stagiairesTable.innerHTML = "<tr><th>Nom</th><th>Action</th></tr>";
    stagiaires.forEach(s => {
        stagiairesTable.innerHTML += `
        <tr>
            <td>${s}</td>
            <td><button onclick="removeStagiaire('${s}')">❌</button></td>
        </tr>`;
    });
}

/* MATIERES */
function addMatiere() {
    const nom = matiereNom.value.trim();
    const coef = Number(matiereCoef.value);
    if (!nom || coef <= 0) return;

    matieres.push({ nom, coef });
    matiereNom.value = "";
    matiereCoef.value = "";
    render();
}

function removeMatiere(nom) {
    matieres = matieres.filter(m => m.nom !== nom);
    render();
}

function renderMatieres() {
    matieresTable.innerHTML = "<tr><th>Nom</th><th>Coef</th><th>Action</th></tr>";
    matieres.forEach(m => {
        matieresTable.innerHTML += `
        <tr>
            <td>${m.nom}</td>
            <td>${m.coef}</td>
            <td><button onclick="removeMatiere('${m.nom}')">❌</button></td>
        </tr>`;
    });
}

/* NOTES */
function renderNotes() {
    let html = "<table><tr><th>Stagiaire</th>";
    matieres.forEach(m => html += `<th>${m.nom}</th>`);
    html += "</tr>";

    stagiaires.forEach(s => {
        html += `<tr><td>${s}</td>`;
        matieres.forEach(m => {
            const n = notes[s]?.[m.nom] || {};
            html += `
            <td>
                <input type="number" min="0" max="20"
                    value="${n.note ?? ""}"
                    onchange="setNote('${s}','${m.nom}',this.value)">
                <br>
                <label>
                    <input type="checkbox"
                        ${n.dispense ? "checked" : ""}
                        onchange="setDispense('${s}','${m.nom}',this.checked)">
                    Disp.
                </label>
            </td>`;
        });
        html += "</tr>";
    });

    html += "</table>";
    notesSection.innerHTML = html;
}

function setNote(s, m, val) {
    notes[s] ??= {};
    notes[s][m] ??= {};
    notes[s][m].note = Number(val);
    renderClassement();
}

function setDispense(s, m, val) {
    notes[s] ??= {};
    notes[s][m] ??= {};
    notes[s][m].dispense = val;
    renderClassement();
}

/* MOYENNE */
function moyenne(s) {
    let total = 0, coefTotal = 0;
    matieres.forEach(m => {
        const n = notes[s]?.[m.nom];
        if (n && !n.dispense && n.note !== undefined) {
            total += n.note * m.coef;
            coefTotal += m.coef;
        }
    });
    return coefTotal ? (total / coefTotal) : 0;
}

/* CLASSEMENT */
function renderClassement() {
    const classement = stagiaires
        .map(s => ({ nom: s, moy: moyenne(s) }))
        .sort((a,b) => b.moy - a.moy);

    classementTable.innerHTML = "<tr><th>Rang</th><th>Nom</th><th>Moyenne</th></tr>";
    classement.forEach((s,i) => {
        classementTable.innerHTML += `
        <tr>
            <td>${i+1}</td>
            <td>${s.nom}</td>
            <td>${s.moy.toFixed(2)}</td>
        </tr>`;
    });
}

/* GLOBAL */
function render() {
    renderStagiaires();
    renderMatieres();
    renderNotes();
    renderClassement();
}

render();
</script>


<div class="footer-bar">
    <button onclick="exportData()">📤 Export JSON</button>

    <label class="file-label">
        📥 Import JSON
        <input type="file" onchange="importData(event)">
    </label>

    <button onclick="exportPDF()">📄 Export PDF</button>
</div>

</body>
</html>
