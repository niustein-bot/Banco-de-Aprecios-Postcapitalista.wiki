<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8">
  <title>Tabla de Contactos para Intercambios</title>
  <style>
    body { font-family: Arial, sans-serif; margin: 20px; }
    h2 { color: #2c3e50; margin-bottom: 20px; }
    .table-container {
      overflow-x: auto;
    }
    table {
      border-collapse: collapse;
      width: 100%;
      min-width: 2000px;
    }
    th, td {
      border: 1px solid #ccc;
      padding: 6px;
      text-align: left;
      vertical-align: top;
    }
    th {
      background-color: #f4f4f4;
      position: sticky;
      top: 0;
      z-index: 1;
    }
  </style>
</head>
<body>

  <h2>Tabla de Contactos para Intercambios</h2>
  <div class="table-container">
    <table>
      <thead>
        <tr>
          <th>Nombre completo</th>
          <th>País donde vives actualmente</th>
          <th>Correo electrónico</th>
          <th>Principal organización/colectivo</th>
          <th>2a organización</th>
          <th>3a organización</th>
          <th>Medio de comunicación</th>
          <th>WhatsApp</th>
          <th>Telegram</th>
          <th>Instagram</th>
          <th>Página web</th>
          <th>Otro (Específica)</th>
          <th>Días disponibles</th>
          <th>Zona horaria</th>
          <th>Horario Lunes</th>
          <th>Horario Martes</th>
          <th>Horario Miércoles</th>
          <th>Horario Jueves</th>
          <th>Horario Viernes</th>
          <th>Horario Sábado</th>
          <th>Horario Domingo</th>
        </tr>
      </thead>
      <tbody>
        <!-- Aquí iría una fila por cada persona. Por brevedad, solo incluyo una como ejemplo -->
        <tr>
          <td>Quetzalli Ocampo Quinto</td>
          <td>México</td>
          <td>quetzalli.oq@gmail.com</td>
          <td>Multitrueke Mixiuhca</td>
          <td>kalicabra. Libros radicalmente ilustrados</td>
          <td>Escuelita viva. Comunidad de crianza</td>
          <td>Telegram</td>
          <td>()</td>
          <td>(+72) (55) 61271460</td>
          <td></td>
          <td></td>
          <td></td>
          <td>Lunes, Martes, Miércoles, Jueves, Viernes, Sábado, Domingo</td>
          <td>Mexico City (GMT-05:00)</td>
          <td>9am-11am</td>
          <td>9am-3:00pm</td>
          <td></td>
          <td>9am-3:00pm</td>
          <td>9am-8pm</td>
          <td></td>
          <td>9am-8pm</td>
        </tr>
        <!-- Repite <tr>...</tr> para cada persona con sus datos -->
      </tbody>
    </table>
  </div>

</body>
</html>
