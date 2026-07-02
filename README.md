# corrida-da-festa
Aplicativo Flutter para controle de corridas e planejamento da festa.
<!DOCTYPE html>
<html lang="pt-br">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Corrida da Festa</title>

<style>
body {
    font-family: Arial;
    margin: 0;
    background: #f5f7fb;
}

header {
    background: #1E5EFF;
    color: white;
    padding: 15px;
    text-align: center;
}

.container {
    padding: 15px;
}

.card {
    background: white;
    padding: 15px;
    margin-bottom: 10px;
    border-radius: 10px;
    box-shadow: 0 2px 5px rgba(0,0,0,0.1);
}

button {
    background: #1E5EFF;
    color: white;
    border: none;
    padding: 10px;
    border-radius: 8px;
    width: 100%;
    margin-top: 5px;
}

input, select {
    width: 100%;
    padding: 8px;
    margin-top: 5px;
    margin-bottom: 10px;
}

h2 {
    margin: 5px 0;
}

.small {
    font-size: 14px;
    color: gray;
}

.item {
    display: flex;
    justify-content: space-between;
    padding: 5px 0;
    border-bottom: 1px solid #eee;
}
</style>
</head>

<body>

<header>
<h1>🚗 Corrida da Festa</h1>
</header>

<div class="container">

<!-- RESUMO -->
<div class="card">
<h2>Resumo</h2>
<p>Ganhos: R$ <span id="ganhos">0</span></p>
<p>Gastos: R$ <span id="gastos">0</span></p>
<p>Lucro: R$ <span id="lucro">0</span></p>
</div>

<!-- CORRIDAS -->
<div class="card">
<h2>Adicionar Corrida</h2>

<select id="app">
<option>Uber</option>
<option>99</option>
<option>InDrive</option>
</select>

<input type="number" id="valorCorrida" placeholder="Valor ganho">

<button onclick="addCorrida()">Adicionar Corrida</button>
</div>

<!-- GASTOS -->
<div class="card">
<h2>Adicionar Gasto</h2>

<select id="cat">
<option>Gasolina</option>
<option>Alimentação</option>
<option>Manutenção</option>
<option>Outros</option>
</select>

<input type="number" id="valorGasto" placeholder="Valor gasto">

<button onclick="addGasto()">Adicionar Gasto</button>
</div>

<!-- FESTA -->
<div class="card">
<h2>Meta da Festa</h2>

<input type="number" id="meta" placeholder="Meta total (ex: 8000)">
<button onclick="setMeta()">Definir Meta</button>

<p>Meta: R$ <span id="metaVal">0</span></p>
<p>Falta: R$ <span id="falta">0</span></p>
</div>

<!-- LISTAS -->
<div class="card">
<h2>Itens da Festa</h2>

<input id="itemNome" placeholder="Nome do item">
<input id="itemValor" type="number" placeholder="Valor">

<button onclick="addItem()">Adicionar Item</button>

<div id="lista"></div>
</div>

</div>

<script>
let ganhos = 0;
let gastos = 0;
let meta = 0;
let gastoFesta = 0;

function atualizar() {
    document.getElementById("ganhos").innerText = ganhos;
    document.getElementById("gastos").innerText = gastos;
    document.getElementById("lucro").innerText = ganhos - gastos;

    document.getElementById("metaVal").innerText = meta;
    document.getElementById("falta").innerText = meta - gastoFesta;
}

function addCorrida() {
    let valor = Number(document.getElementById("valorCorrida").value);
    ganhos += valor;
    localStorage.setItem("ganhos", ganhos);
    atualizar();
}

function addGasto() {
    let valor = Number(document.getElementById("valorGasto").value);
    gastos += valor;
    localStorage.setItem("gastos", gastos);
    atualizar();
}

function setMeta() {
    meta = Number(document.getElementById("meta").value);
    localStorage.setItem("meta", meta);
    atualizar();
}

function addItem() {
    let nome = document.getElementById("itemNome").value;
    let valor = Number(document.getElementById("itemValor").value);

    gastoFesta += valor;

    let div = document.createElement("div");
    div.className = "item";
    div.innerHTML = nome + " - R$ " + valor;

    document.getElementById("lista").appendChild(div);

    atualizar();
}

// carregar dados
ganhos = Number(localStorage.getItem("ganhos")) || 0;
gastos = Number(localStorage.getItem("gastos")) || 0;
meta = Number(localStorage.getItem("meta")) || 0;

atualizar();
</script>

</body>
</html>
