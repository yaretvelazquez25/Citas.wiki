<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8">
  <title>Sistema de Gestión de Citas Médicas</title>
  <style>
    body {
      font-family: Arial, sans-serif;
      margin: 0;
      display: flex;
      background: #f9f9f9;
      color: #333;
    }
    nav {
      width: 250px;
      background: #004466;
      color: #fff;
      padding: 20px;
      height: 100vh;
      position: fixed;
      overflow-y: auto;
    }
    nav h2 {
      font-size: 18px;
      margin-top: 0;
    }
    nav ul {
      list-style: none;
      padding: 0;
    }
    nav ul li {
      margin: 10px 0;
    }
    nav ul li a {
      color: #fff;
      text-decoration: none;
    }
    main {
      margin-left: 270px;
      padding: 30px;
      max-width: 900px;
    }
    h1, h2, h3 {
      color: #004466;
    }
    code {
      background: #eee;
      padding: 2px 5px;
      border-radius: 4px;
    }
    pre {
      background: #eee;
      padding: 10px;
      border-radius: 4px;
      overflow-x: auto;
    }
  </style>
</head>
<body>
  <nav>
    <h2>📚 Índice</h2>
    <ul>
      <li><a href="#intro">Introducción</a></li>
      <li><a href="#caracteristicas">Características</a></li>
      <li><a href="#instalacion">Instalación</a></li>
      <li><a href="#requisitos">Requisitos</a></li>
      <li><a href="#uso">Uso</a></li>
      <li><a href="#creditos">Créditos</a></li>
    </ul>
  </nav>

  <main>
    <section id="intro">
      <h1>🩺 Sistema de Gestión de Citas Médicas</h1>
      <p>Este es un sistema de consola desarrollado en <b>Java</b>, diseñado para administrar citas en un consultorio médico. 
      Permite gestionar doctores, pacientes y citas, con control de acceso para administradores. 
      La información se guarda de forma persistente en archivos <b>JSON</b>.</p>
    </section>

    <section id="caracteristicas">
      <h2>✨ Características</h2>
      <ul>
        <li><b>Gestión de Doctores:</b> Alta y listado de doctores con su especialidad.</li>
        <li><b>Gestión de Pacientes:</b> Registro y listado de pacientes del consultorio.</li>
        <li><b>Gestión de Citas:</b> Creación de citas asignando doctor, paciente, fecha, hora y motivo.</li>
        <li><b>Persistencia de Datos:</b> Toda la información se guarda en archivos <code>.json</code> dentro de la carpeta <code>db</code>.</li>
        <li><b>Control de Acceso:</b> Sistema de login para administradores con usuario y contraseña.</li>
      </ul>
    </section>

    <section id="instalacion">
      <h2>⚙️ Instalación</h2>
      <p>Este sistema se distribuye como un archivo ejecutable <code>.jar</code>, lo que permite una instalación rápida y sin complicaciones. 
      No necesitas compilar el código fuente: simplemente descarga, ejecuta y comienza a usarlo.</p>
    </section>

    <section id="requisitos">
      <h2>💻 Requisito Único</h2>
      <p>Para ejecutar el programa, necesitas tener instalado <b>Java Runtime Environment (JRE)</b> versión <b>8 o superior</b>.</p>
      <p>Puedes verificar tu versión de Java ejecutando:</p>
      <pre><code>java -version</code></pre>

      <h3>▶️ Ejecuta el programa</h3>
      <p>Abre una terminal, navega hasta la carpeta donde está el archivo <code>.jar</code> y ejecuta:</p>
      <pre><code>java -jar Citas.jar</code></pre>
    </section>

    <section id="uso">
      <h2>📖 Uso del Programa</h2>
      <h3>🔑 Inicio de Sesión</h3>
      <p>En la primera ejecución, utiliza las credenciales por defecto:</p>
      <ul>
        <li><b>Usuario:</b> <code>admin</code></li>
        <li><b>Contraseña:</b> <code>1234</code></li>
      </ul>

      <h3>🧭 Menú Principal</h3>
      <ol>
        <li><b>Dar de alta un Doctor</b>: Registra un nuevo profesional médico.</li>
        <li><b>Dar de alta un Paciente</b>: Registra un nuevo paciente.</li>
        <li><b>Crear una Cita</b>: Agenda una cita entre un doctor y un paciente existentes.</li>
        <li><b>Ver todas las Citas</b>: Listado detallado de todas las citas, ordenadas por fecha.</li>
        <li><b>Salir</b>: Finaliza la ejecución del programa.</li>
      </ol>
    </section>

    <section id="creditos">
      <h2>👨‍💻 Créditos</h2>
      <p>Este proyecto fue creado por: <b>Yaret Velazquez</b></p>
    </section>
  </main>
</body>
</html>
