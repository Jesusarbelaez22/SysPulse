<p align="center">
  <img src="pc-monitor/static/Logotipo.png" width="450">
</p>

---

# SysPulse

SysPulse es una plataforma web que permite monitorear en tiempo real los computadores conectados a una red. Desde una sola pantalla se puede ver cuáles equipos están encendidos, revisar sus métricas y descargar reportes con el historial de cada uno.

---

## ¿Qué hace?

- Muestra qué computadores están en línea y cuáles no
- Permite ver información del sistema de cada equipo (CPU, memoria, disco, etc.)
- Ubica los equipos en un mapa según su ubicación en la red
- Genera reportes exportables en PDF y Excel
- Tiene inicio de sesión para proteger el acceso
- Permite cambiar el tema visual (claro, oscuro o azul) y el idioma

---

## ¿Cómo está organizado el proyecto?

El repositorio tiene dos carpetas principales:

- **pc-monitor**: contiene el servidor y la interfaz web. Desde aquí se ejecuta todo el sistema y se accede al panel de control.
- **pc-agent**: contiene el agente que se instala en cada computador que se quiere monitorear. Este agente envía la información del equipo al servidor.

---

## ¿Cómo se ejecuta?

Primero, clonar el repositorio:

```
git clone https://github.com/JesusArbelaez/SysPulse.git
```

Entrar a la carpeta del monitor:

```
cd SysPulse/pc-monitor
```

Ejecutar el servidor:

```
python server.py
```

Abrir en el navegador:

```
http://127.0.0.1:8000
```

---

## Tecnologías usadas

- Python
- Flask
- HTML
- CSS
- JavaScript

---

## Autores

**Jesús David Arbelaez Castro**
jesus.arbelaez00@usc.edu.co

**Joan Sebastián Aguirre Drombo**
joan.aguirre00@usc.edu.co

Estudiantes de Ingeniería en Sistemas — Universidad Santiago de Cali
