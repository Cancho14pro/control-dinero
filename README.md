<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8">
  <title>Control de Dinero PRO</title>
  <style>
    body { font-family: Arial; padding: 20px; background: #f4f4f4; }
    h1 { text-align: center; }
    .box { background: white; padding: 15px; border-radius: 10px; margin-bottom: 15px; }
    input { margin: 5px 0; padding: 8px; width: 100%; }
    button { padding: 10px; margin-top: 10px; width: 100%; cursor: pointer; }
    .alert { color: red; font-weight: bold; }
    .soon { color: orange; font-weight: bold; }
  </style>
</head>
<body>

<h1>💰 Control Diario + Pagos</h1>

<div class="box">
  <h3>📅 Control Diario</h3>
  <label>Día:</label>
  <input type="text" id="dia">

  <label>Dinero recibido:</label>
  <input type="number" id="ingreso">

  <label>Gastos:</label>
  <input type="number" id="gastos">

  <button onclick="guardar()">Guardar</button>
</div>

<div class="box">
  <h3>📊 Resultados</h3>
  <ul id="lista"></ul>
</div>

<div class="box">
  <h3>💳 Pagos Importantes</h3>

  <label>Nombre del pago:</label>
  <input type="text" id="nombrePago">

  <label>Día del mes (1-31):</label>
  <input type="number" id="diaPago">

  <label>Monto:</label>
  <input type="number" id="montoPago">

  <button onclick="agregarPago()">Agregar pago</button>

  <ul id="pagos"></ul>
</div>

<script>
  let datos = JSON.parse(localStorage.getItem('datos')) || [];
  let pagos = JSON.parse(localStorage.getItem('pagos')) || [];

  function guardar() {
    const dia = document.getElementById('dia').value;
    const ingreso = parseFloat(document.getElementById('ingreso').value) || 0;
    const gastos = parseFloat(document.getElementById('gastos').value) || 0;
    const resultado = ingreso - gastos;

    datos.push({ dia, resultado });
    localStorage.setItem('datos', JSON.stringify(datos));
    mostrar();
  }

  function mostrar() {
    const lista = document.getElementById('lista');
    lista.innerHTML = '';
    datos.forEach(d => {
      const li = document.createElement('li');
      li.textContent = `${d.dia} → Resultado: S/ ${d.resultado}`;
      lista.appendChild(li);
    });
  }

  function agregarPago() {
    const nombre = document.getElementById('nombrePago').value;
    const dia = parseInt(document.getElementById('diaPago').value);
    const monto = parseFloat(document.getElementById('montoPago').value);

    pagos.push({ nombre, dia, monto });
    localStorage.setItem('pagos', JSON.stringify(pagos));
    mostrarPagos();
  }

  function mostrarPagos() {
    const lista = document.getElementById('pagos');
    lista.innerHTML = '';

    const hoy = new Date().getDate();

    pagos.forEach(p => {
      const li = document.createElement('li');

      let estado = "";
      if (p.dia === hoy) {
        estado = "⚠️ HOY";
        li.classList.add("alert");
      } else if (p.dia - hoy <= 2 && p.dia - hoy > 0) {
        estado = "⏰ PRONTO";
        li.classList.add("soon");
      }

      li.textContent = `Día ${p.dia} → ${p.nombre}: S/ ${p.monto} ${estado}`;
      lista.appendChild(li);
    });
  }

  mostrar();
  mostrarPagos();
</script>

</body>
</html>
