# Hola, soy Miguel Santos

Ingeniero Electrónico. Construyo y opero la infraestructura y el software de un hospital público en Colombia: servidores, contenedores, respaldos, VPN, monitoreo y tableros de indicadores sobre la historia clínica. Antes desarrollé herramientas de analítica y automatización para la Secretaría de Salud del Tolima.

- 🏥 Infraestructura, DevOps y desarrollo de software en el sector salud público
- 🧠 Deep learning en imágenes médicas: mi trabajo de grado sobre detección de nódulos pulmonares recibió mención laureada y dio lugar a dos publicaciones en SPIE (2021)
- 🎓 Maestría en Gestión de Tecnologías de la Información, con una investigación sobre detección de intrusiones con IA en tráfico SSH
- 🌱 Aprendiendo: Oracle Cloud Infrastructure y CI/CD

## Lo que he construido

**Dashboard SIHOS** · Python, Streamlit, MySQL
Tablero de indicadores en tiempo real sobre la base de datos de historia clínica del hospital (más de 1.200 tablas, acceso de solo lectura). Módulos de gerencia, atención, facturación, cartera, glosas, presupuesto y farmacia. Login por roles, bloqueo por intentos fallidos, caché y consultas en paralelo. Desplegado como servicio systemd detrás de Apache.

**Infraestructura del hospital como código** · Python, PowerShell, Bash, Docker
Repositorio con los scripts que operan la red: respaldo diario cifrado de las bases clínicas con copia en la nube y pruebas de restauración, VPN WireGuard por usuario sobre MikroTik, endurecimiento del servidor con iptables, diagnóstico automático de equipos y servidores, y una consola de monitoreo propia.

**Detección de nódulos pulmonares** · Python, deep learning
Clasificadores 3D (ResNet, VGG) y segmentación con U-Net sobre los conjuntos públicos LUNA16 y LNDb, con cubos de 16, 24 y 32 mm y aumento de datos.

**Vigilancia de fiebre amarilla** · Python, Streamlit
Tablero de vigilancia epidemiológica para la Secretaría de Salud del Tolima: casos humanos y epizootias, mapas interactivos y filtros por municipio.

**Reportes regulatorios** · Python
Generador de los archivos que el hospital reporta a los entes de control, con validación y corrección automática de formatos.

**[MiCaja](https://github.com/MitxelSantos/MiCaja)** · JavaScript, PWA
Aplicación de finanzas personales que funciona sin internet, sincroniza con Google Drive y tiene más de 100 pruebas automáticas que corren en GitHub Actions en cada cambio.

Casi todo mi trabajo es privado porque maneja infraestructura y datos de salud. Con gusto lo muestro en una entrevista.

## Tecnologías

**Infraestructura:** Linux (Ubuntu Server), Docker, Traefik, Windows Server, Active Directory, MikroTik, WireGuard, Netdata
**Desarrollo:** Python, Bash, PowerShell, JavaScript, Streamlit
**Datos:** MySQL / Percona, SQL, pandas
**IA:** deep learning, visión por computador
**Herramientas:** Git, GitHub Actions, VS Code

## Publicaciones

- *Analysis of lung cancer clinical diagnosis based on nodule detection from computed tomography images.* Proc. SPIE 11842, 2021. [DOI 10.1117/12.2594548](https://doi.org/10.1117/12.2594548)
- *Evaluation of deep-learning techniques for the early detection of pulmonary nodules in computer tomography scans.* Proc. SPIE 11842, 2021. [DOI 10.1117/12.2594562](https://doi.org/10.1117/12.2594562)

## Contacto

[LinkedIn](https://www.linkedin.com/in/jose-santos-naranjo) · mitxelsk811@gmail.com
