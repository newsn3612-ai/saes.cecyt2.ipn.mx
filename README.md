<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Validación de Horario - SAES CECyT 2</title>

  <style>
    * { box-sizing: border-box; }

    body {
      margin: 0;
      font-family: Arial, Helvetica, sans-serif;
      background: #f0f0f0;
      color: #222;
    }

    .topbar {
      background: #fff;
      border-bottom: 4px solid #000;
      padding: 10px 15px;
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 10px;
    }

    .logos {
      display: flex;
      align-items: center;
      gap: 15px;
    }

    .logos img {
      height: 55px;
    }

    .title {
      text-align: center;
      flex: 1;
    }

    .title h1 {
      margin: 0;
      font-size: 16px;
      font-weight: bold;
      color: #8b0000;
    }

    .title h2 {
      margin: 4px 0 0 0;
      font-size: 14px;
      color: #8b0000;
    }

    .container {
      max-width: 1200px;
      margin: 15px auto;
      background: #fff;
      border: 1px solid #ccc;
    }

    .section-title {
      background: #8c8c8c;
      color: #fff;
      padding: 8px 12px;
      font-weight: bold;
      font-size: 14px;
    }

    .info {
      padding: 15px 18px;
      font-size: 14px;
      line-height: 1.8;
    }

    .info span {
      color: #1a33ff;
      font-weight: bold;
    }

    table {
      width: 100%;
      border-collapse: collapse;
      font-size: 13px;
    }

    th, td {
      border: 1px solid #ccc;
      padding: 6px 8px;
      text-align: center;
    }

    th {
      background: #8c8c8c;
      color: #fff;
      font-weight: bold;
    }

    td.left { text-align: left; }

    /* ===== RESPONSIVE ===== */

    @media (max-width: 900px) {
      .title h1 { font-size: 14px; }
      .title h2 { font-size: 12px; }
      table { font-size: 12px; }
    }

    @media (max-width: 650px) {

      .topbar { flex-direction: column; }

      .logos img { height: 45px; }

      table, thead, tbody, th, td, tr {
        display: block;
      }

      thead { display: none; }

      tr {
        margin-bottom: 12px;
        border: 1px solid #ccc;
        padding: 6px;
      }

      td {
        text-align: left;
        border: none;
        padding: 4px 6px;
      }

      td::before {
        content: attr(data-label);
        font-weight: bold;
        display: inline-block;
        width: 45%;
        color: #555;
      }

    }
  </style>
</head>
<body>

  <div class="topbar">
    <div class="logos">
      <img src="https://upload.wikimedia.org/wikipedia/commons/1/1b/Logo_del_IPN.png" alt="IPN">
      <img src="https://www.cecyt2.ipn.mx/assets/files/main/img/logo-cecyt2.png" alt="CECyT 2">
    </div>

    <div class="title">
      <h1>CENTRO DE ESTUDIOS CIENTÍFICOS Y TECNOLÓGICOS No. 2</h1>
      <h2>MIGUEL BERNARD</h2>
    </div>

    <div style="width:120px"></div>
  </div>

  <div class="container">

    <div class="section-title">Respuesta</div>

    <div class="info">
      Periodo escolar: <span>20262</span><br>
      Boleta: <span>2025020295</span><br>
      Nombre del estudiante: <span>LARA ELIZALDE IAN DAVID</span><br>
      Programa académico: <span>Técnico en Máquinas con Sistemas Automatizados</span>
    </div>

    <table>
      <thead>
        <tr>
          <th>Grupo</th>
          <th>Materia</th>
          <th>Créditos</th>
          <th>Profesores</th>
          <th>Lunes</th>
          <th>Martes</th>
          <th>Miércoles</th>
          <th>Jueves</th>
          <th>Viernes</th>
        </tr>
      </thead>
      <tbody>

        <tr>
          <td data-label="Grupo">4IV1</td>
          <td data-label="Materia">M401 - CÁLCULO DIFERENCIAL</td>
          <td data-label="Créditos">5,620</td>
          <td data-label="Profesor">ESTRELLA TOVAR ROCÍO</td>
          <td data-label="Lunes"></td>
          <td data-label="Martes">18:00 - 19:00</td>
          <td data-label="Miércoles">20:00 - 21:00</td>
          <td data-label="Jueves">20:00 - 21:00</td>
          <td data-label="Viernes">20:00 - 21:00</td>
        </tr>

        <tr>
          <td data-label="Grupo">4IV1</td>
          <td data-label="Materia">M402 - FÍSICA II</td>
          <td data-label="Créditos">5,620</td>
          <td data-label="Profesor">VILLANUEVA VELAZQUEZ ISRAEL</td>
          <td data-label="Lunes">19:00 - 20:00</td>
          <td data-label="Martes"></td>
          <td data-label="Miércoles">19:00 - 20:00</td>
          <td data-label="Jueves">19:00 - 20:00</td>
          <td data-label="Viernes">19:00 - 20:00</td>
        </tr>

        <tr>
          <td data-label="Grupo">4IV1</td>
          <td data-label="Materia">M403 - QUÍMICA II</td>
          <td data-label="Créditos">4,500</td>
          <td data-label="Profesor">SÁNCHEZ JIMÉNEZ MARCELA LETICIA</td>
          <td data-label="Lunes">18:00 - 19:00</td>
          <td data-label="Martes"></td>
          <td data-label="Miércoles">18:00 - 19:00</td>
          <td data-label="Jueves"></td>
          <td data-label="Viernes">18:00 - 19:00</td>
        </tr>

        <tr>
          <td data-label="Grupo">4IV1</td>
          <td data-label="Materia">M404 - INGLÉS IV</td>
          <td data-label="Créditos">6,750</td>
          <td data-label="Profesor">VIEYRA GUZMÁN MIGUEL ÁNGEL</td>
          <td data-label="Lunes">20:00 - 22:00</td>
          <td data-label="Martes"></td>
          <td data-label="Miércoles">21:00 - 22:00</td>
          <td data-label="Jueves">21:00 - 22:00</td>
          <td data-label="Viernes">21:00 - 22:00</td>
        </tr>

        <tr>
          <td data-label="Grupo">4IV1</td>
          <td data-label="Materia">M405 - DIBUJO TÉCNICO II</td>
          <td data-label="Créditos">5,620</td>
          <td data-label="Profesor">ROSAS MARTÍNEZ MARÍA ESTHER</td>
          <td data-label="Lunes"></td>
          <td data-label="Martes">15:00 - 17:00</td>
          <td data-label="Miércoles"></td>
          <td data-label="Jueves"></td>
          <td data-label="Viernes">15:00 - 17:00</td>
        </tr>

        <tr>
          <td data-label="Grupo">4IV1</td>
          <td data-label="Materia">M406 - CONTROL DE MOTORES ELÉCTRICOS</td>
          <td data-label="Créditos">4,500</td>
          <td data-label="Profesor">MORALES BAEZA JUAN FERNANDO</td>
          <td data-label="Lunes"></td>
          <td data-label="Martes">17:00 - 18:00</td>
          <td data-label="Miércoles">15:00 - 18:00</td>
          <td data-label="Jueves"></td>
          <td data-label="Viernes"></td>
        </tr>

        <tr>
          <td data-label="Grupo">4IV1</td>
          <td data-label="Materia">M407 - OPERACIÓN DE TORNO Y FRESADORA</td>
          <td data-label="Créditos">4,500</td>
          <td data-label="Profesor">REYNA FRANCO FERNANDO</td>
          <td data-label="Lunes"></td>
          <td data-label="Martes">19:00 - 20:00</td>
          <td data-label="Miércoles"></td>
          <td data-label="Jueves">16:00 - 19:00</td>
          <td data-label="Viernes"></td>
        </tr>

        <tr>
          <td data-label="Grupo">4IV1</td>
          <td data-label="Materia">M408 - HIDRÁULICA Y NEUMÁTICA</td>
          <td data-label="Créditos">4,500</td>
          <td data-label="Profesor">FLORES MÁRQUEZ ROBERTO CARLOS</td>
          <td data-label="Lunes">15:00 - 18:00</td>
          <td data-label="Martes"></td>
          <td data-label="Miércoles"></td>
          <td data-label="Jueves">15:00 - 16:00</td>
          <td data-label="Viernes"></td>
        </tr>

        <tr>
          <td data-label="Grupo">4IV1</td>
          <td data-label="Materia">M410 - MANUFACTURA DE PIEZAS MECÁNICAS</td>
          <td data-label="Créditos">3,370</td>
          <td data-label="Profesor">FLORES MÁRQUEZ ROBERTO CARLOS</td>
          <td data-label="Lunes"></td>
          <td data-label="Martes">20:00 - 22:00</td>
          <td data-label="Miércoles"></td>
          <td data-label="Jueves"></td>
          <td data-label="Viernes">17:00 - 18:00</td>
        </tr>

      </tbody>
    </table>

  </div>

</body>
</html>
