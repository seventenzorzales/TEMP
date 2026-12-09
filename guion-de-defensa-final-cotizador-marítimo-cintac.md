# Guion de Defensa Final — Cotizador Logístico Marítimo CINTAC S.A.

* **Integrantes:** Oscar Muñoz Carvajal y Carlos Acosta Villanueva
* **Carrera:** Ingeniería en Ciberseguridad — Proyecto Integrado (Defensa de Título Técnico)
* **Tiempo total asignado:** 20 minutos estrictos
* **Distribución del reloj:**
  * **Bloque 1 — Presentación PPT:** `7 min 45 seg` (Carlos: Diapos 1–6 | Oscar: Diapos 7–11 | Ambos: Diapo 12)
  * **Bloque 2 — Demostración en Vivo:** `7 min 15 seg` (Muestra 1: Carlos Analista | Muestra 2: Oscar Admin + Cierre QA)
  * **Bloque 3 — Preguntas de la Comisión:** `5 min 00 seg`

> **Tip de exposición:** No leas el texto de memoria. Usa las frases en **negrita** como puntos de anclaje para mantener contacto visual y hablar con naturalidad.

---

## Bloque 1: Guion de la Presentación (`7 min 45 seg`)

### Parte de Carlos — Diapositivas 1 a 6 (`3 min 45 seg`)

#### Diapositiva 1 — Portada (`15 seg`)

> «Buenos días profesora y comisión. Junto a mi compañero **Oscar Muñoz**, y quien les habla, **Carlos Acosta**, presentamos la defensa final de nuestro proyecto integrado: el **Cotizador Logístico Marítimo** para la División de Comercio Exterior de **CINTAC S.A.**»

#### Diapositiva 2 — Introducción: Propósito y Alcance (`35 seg`)

> «Este proyecto nace con un objetivo claro: **estandarizar y automatizar** la estimación de costos marítimos en COMEX, eliminando el cálculo manual en planillas dispersas. Se diseñó como una **herramienta interna exclusiva para los 3 notebooks** del departamento —totalmente aislada del sitio web público de CINTAC— garantizando **confidencialidad tarifaria, control de acceso por roles (RBAC) y trazabilidad histórica** en cada cotización emitida.»

#### Diapositiva 3 — La Empresa: CINTAC S.A. y División COMEX (`40 seg`)

> «En contexto, **CINTAC**, filial del Grupo CAP, es líder nacional en soluciones constructivas en acero. Su departamento COMEX gestiona permanentemente dos flujos: **importaciones** de insumos desde puertos asiáticos hacia San Antonio y Valparaíso, y **exportaciones** regulares hacia el puerto del Callao en Perú. Toda esta operación la sostiene un equipo acotado de **3 personas**: una jefatura administradora y dos analistas operativos.»

#### Diapositiva 4 — Diagnóstico del Problema (`45 seg`)

> «En el levantamiento identificamos una carga operativa importante: el equipo realiza cerca de **45 cotizaciones mensuales**, demorando en promedio **15 minutos** por cada cálculo manual. Eso equivale a **135 horas laborales al año** invertidas en tareas repetitivas. Más allá del tiempo, el proceso manual presentaba tres brechas críticas: **riesgo de error** al calcular los topes viales de Romana, tener que **calcular dos veces** para comparar contenedores de 20 y 40 pies, y **nula trazabilidad histórica** para consultar cotizaciones pasadas.»

#### Diapositiva 5 — Solución de Despliegue (`45 seg`)

> «Para resolverlo, consolidamos un producto de despliegue con cuatro capacidades clave:
>
> 1. **Comparativa simultánea de 20' HC y 40' HC** en una sola operación, aplicando automáticamente la Romana.
> 2. **Costos adicionales opcionales** mediante checklist para valor de la mercadería, flete local y gastos en puerto, activos solo cuando el analista cuenta con el dato.
> 3. **Flujo bimodal separado** de importación y exportación con rutas encadenadas.
> 4. **Historial inmutable con folios correlativos `COT-XXXX`** y descarga directa de **informes PDF vectoriales en A4** con el logotipo oficial de CINTAC.»

#### Diapositiva 6 — Normativas y Defensa en Profundidad (`45 seg`)

> «Todo esto se construyó respetando normativas logísticas y estándares de ingeniería. En lo operativo, aplicamos los límites de **Romana vial** (23 toneladas en 20' y 25 en 40') y el **techo referencial de buque** (24.000 contenedores de 20' y 12.000 de 40'), sobre una base de datos en **Tercera Forma Normal de 5 tablas** en modo WAL y un stack depurado a solo tres librerías base. En ciberseguridad aplicamos defensa en profundidad: **RBAC en doble capa**, contraseñas con **Scrypt**, patrón **PRG 303 con token anti-replay** que impide duplicados al recargar, y **filtro anti-CSV Injection** en la ingesta de Excel. Ahora le doy el pase a Oscar con los resultados y el plan de mantención.»

---

### Parte de Oscar — Diapositivas 7 a 11 (`3 min 45 seg`)

#### Diapositiva 7 — Resultados de Mejora: Tiempos Operativos (`45 seg`)

> «Gracias, Carlos. En términos de impacto directo al negocio, este gráfico compara el proceso anterior frente a nuestra solución. Pasamos de **15 minutos manuales** a aproximadamente **1 minuto operativo** —incluyendo el ingreso de datos y la descarga del PDF, ya que el cálculo real del servidor toma apenas **14 milisegundos**—. Esto representa una **reducción del 93,3% en el tiempo por cotización**, liberando **10,5 horas cada mes**.»

#### Diapositiva 8 — Impacto Anual Acumulado (`40 seg`)

> «Al proyectar ese ritmo constante de 45 cotizaciones mensuales a lo largo de 12 meses, la brecha acumulada es evidente: el método manual consume **135 horas al año**, mientras que con el cotizador baja a solo **9 horas anuales**. Recuperamos **126 horas laborales al año** —equivalentes a casi **16 jornadas completas**— que el equipo COMEX puede redirigir a negociación con navieras y gestión estratégica.»

#### Diapositiva 9 — Validación Técnica QA vs. RNF-01 (`45 seg`)

> «Para certificar la estabilidad antes de despliegue, ejecutamos pruebas de borde y estrés frente a nuestro requerimiento no funcional **RNF-01** de 1.500 milisegundos máximos:
>
> * La ingesta de **2.500 filas Excel** tomó **11,04 ms**.
> * **300 cotizaciones concurrentes** en 20 hilos promediaron **14,06 ms** con **0% de fallos** —más de 100 veces bajo el tope—.
> * Y el cifrado de contraseñas con **Scrypt** promedió **103 ms**: imperceptible para un usuario humano, pero una barrera efectiva contra ataques de fuerza bruta.»

#### Diapositiva 10 — Continuidad Operativa: Nube Privada AWS (`50 seg`)

> «Al definir la operación definitiva para los **3 notebooks de COMEX**, descartamos usar el portátil del administrador como servidor —para evitar un **punto único de falla** si se apaga o sale de oficina— y también descartamos mantener un PC físico encendido 24/7 expuesto a cortes eléctricos. Por ello proponemos alojar la aplicación en una **instancia liviana en AWS dentro de una VPC privada** administrada por TI de CINTAC: totalmente aislada del sitio web público, con acceso cifrado **HTTPS**, **Security Groups** restringidos solo a la red o VPN corporativa y respaldos automáticos en **Amazon S3**, a un costo marginal de **5 a 10 dólares mensuales** y sin almacenar tarifas locales en los portátiles.»

#### Diapositiva 11 — Plan de Mantención: Roles, Frecuencias y Evolución (`50 seg`)

> «Finalmente, para asegurar la vigencia del producto a largo plazo, estructuramos la matriz de mantención definiendo responsables, periodicidad y herramientas:
>
> * El **Administrador COMEX** actualiza mensualmente las tarifas Excel desde el panel y revisa cuentas activas.
> * **Soporte TI / AWS** automatiza respaldos semanales hacia S3 y audita trimestralmente *Security Groups*, certificados HTTPS y optimización de SQLite (`VACUUM` e integridad).
> * El **Desarrollador** aplica parches semestrales de dependencias y lidera la evolución a Fase 2, como la tabla de múltiples embarcadores o una futura migración a PostgreSQL si la herramienta escala a otras gerencias.»

---

### Transición a la Demostración — Diapositiva 12 (`15 seg`)

* **Oscar:** «Con esto cerramos la presentación teórica y pasamos a la **demostración en vivo** del producto final.»
* **Carlos:** «Primero mostraré el flujo diario de un **Analista COMEX** y luego Oscar presentará el módulo de **Administración, historial y controles de seguridad**.»

---

## Bloque 2: Guion de la Demostración en Vivo (`7 min 15 seg`)

### Preparación previa (antes de que corra el reloj)

1. Servidor corriendo en `http://127.0.0.1:5000/login` con `debug=False`.
2. Base de datos `cintac_comex.db` recién regenerada con **1 o 2 cotizaciones previas de ejemplo** (una Importación y una Exportación) para que los filtros del historial se luzcan desde el primer clic.
3. Archivo `Plantilla_Tarifas_CINTAC.xlsx` listo en el Escritorio.

---

### Muestra 1: Carlos — Flujo del Analista COMEX (`3 min 15 seg`)

1. **Inicio de sesión y RBAC (`30 seg`)**

   * **Acción:** Iniciar sesión con `empleado1@cintac.cl` / `emp123`.
   * **Guion:** «Partimos con el perfil de **Analista COMEX**. Ingreso con la cuenta `empleado1@cintac.cl`. Al entrar, lo primero que notamos en la barra superior es el **control de acceso por roles (RBAC)**: este perfil solo ve el cotizador; el panel de administración ni siquiera se renderiza en el código HTML.»

2. **Uso del Cotizador (`1 min`)**

   * **Acción:** Seleccionar **Importación** → `Shanghai (China)` → `San Antonio (Chile)` → Peso: `50` `Ton`. Marcar **Flete Local** (`850`) y **Gastos en Puerto** (`650`), dejando **Valor de la Mercadería** desmarcado. Presionar **Calcular Cotización Comparativa**.
   * **Guion:** «Aquí tenemos separada **Importación** de **Exportación** con rutas filtradas dinámicamente. Ingresamos `50 toneladas` y activamos solo los costos adicionales que el analista conoce en ese momento —flete local y gastos en puerto—, dejando el valor de la mercadería desmarcado porque es opcional. Si alguien marca una casilla y la deja vacía, el sistema lo valida y exige el monto antes de calcular.»

3. **Revisión de Resultados, PDF y Cierre de Sesión (`1 min 45 seg`)**

   * **Acción:** Señalar las tarjetas comparativas (`20' HC` vs. `40' HC`), la alerta de Romana y la conversión a CLP. Presionar **Descargar Informe en PDF** y abrir el documento. Volver al navegador, presionar **`F5`** una vez y luego hacer clic en **Cerrar Sesión**.
   * **Guion:** «En una sola operación el sistema genera el folio correlativo **`COT-XXXX`** y nos compara en paralelo **3 contenedores de 20' HC** frente a **2 de 40' HC**, ajustando automáticamente por la **Romana vial chilena** (23 y 25 toneladas) y mostrando el total en **USD y CLP** con el Dólar Observado en línea. También validamos topes de buque: si se superan los \~12.000 contenedores de 40' emite alerta de múltiple embarque, y sobre \~24.000 de 20' bloquea la operación. Desde aquí descargamos el **informe PDF en formato A4** con el logotipo de CINTAC y todo el desglose listo para enviar. Por último, si recargo la página con **`F5`**, el resultado se mantiene visible, pero gracias al patrón PRG y token único **no duplica registros** en el historial. Cierro sesión y le doy el pase a Oscar con el perfil de Administrador.»

---

### Muestra 2: Oscar — Panel de Administración y Cierre QA (`4 min`)

1. **Acceso directo al Panel de Administración (`25 seg`)**

   * **Acción:** Iniciar sesión con `admin@cintac.cl` / `admin123` (redirige directo a **Administración y Tarifas**).
   * **Guion:** «Ahora ingreso con la cuenta de **Administrador COMEX**. A diferencia del analista, el sistema nos dirige directamente a la pestaña de **Administración y Tarifas**, donde la jefatura concentra tres módulos: historial auditable, gestión de cuentas y actualización del tarifario.»

2. **Historial de Cotizaciones, Filtros y Modal Espejo (`1 min 30 seg`)**

   * **Acción:** Señalar la cotización que acaba de emitir Carlos en la primera fila. Escribir solo un número (ej. `2`) en el campo **`COT-`**, alternar **`⇄ Todas` → `Importación` → `Exportación`**, probar **`↓ Recientes` / `↑ Antiguas`**, y limpiar con **`✕`**. Hacer clic en **`Detalles...`** sobre la cotización de Carlos.
   * **Guion:** «En el **Historial** comprobamos que la cotización que emitió Carlos ya está registrada y, pese al `F5` que apretó, aparece **una sola vez** sin romper el correlativo. Podemos buscar rápido ingresando solo el número tras el prefijo `COT-` —por ejemplo, poner `2` busca automáticamente `COT-0002`—, filtrar por **Importación o Exportación**, ordenar de recientes a antiguas, o acotar por **usuario y fecha exacta**. Al presionar **Detalles...**, se abre un espejo exacto del cotizador con un **registro congelado e inmutable**: conserva las tarifas, el tipo de cambio y el autor exactos de ese día —sin botón de borrado para mantener integridad de auditoría— y permite volver a descargar el mismo PDF.»

3. **Cuentas de Acceso RBAC (`45 seg`)**

   * **Acción:** Señalar el panel derecho de **Cuentas de Acceso del Equipo COMEX** y la tabla con scroll.
   * **Guion:** «A la derecha administramos las cuentas del departamento asignando rol de Analista o Administrador, con contraseñas cifradas mediante **Scrypt**. La cuenta principal y la sesión activa están protegidas contra eliminación; y si en el futuro se da de baja a un analista, su historial nunca se pierde ni queda vacío: conserva su nombre con la marca sutil de *Cuenta eliminada*.»

4. **Actualización de Planilla Excel (`50 seg`)**

   * **Acción:** Bajar al panel inferior y subir `Plantilla_Tarifas_CINTAC.xlsx` mostrando el mensaje verde de confirmación.
   * **Guion:** «Finalmente, abajo actualizamos el tarifario oficial subiendo el Excel de las navieras. Antes de tocar la base de datos, el motor valida todas las columnas, normaliza nombres de puertos y revisa cada celda contra **inyección de fórmulas maliciosas (CSV Injection)**. Si el archivo está correcto, reemplaza las 18 rutas en una sola transacción; si trae algún error o fórmula sospechosa, aborta la carga y mantiene intactas las tarifas anteriores.»

5. **Cierre en palabras simples: Pruebas de Estrés y Pase a Preguntas (`30 seg`)**

   * **Acción:** Dejar la pantalla limpia y mirar a la comisión.
   * **Guion:** «Para cerrar, y resumiendo nuestras pruebas de estrés en palabras simples: pusimos a prueba el sistema muy por encima de lo que necesitan los 3 notebooks de COMEX. Soportó **300 cotizaciones al mismo tiempo** respondiendo en **14 milisegundos** sin un solo error, procesó un Excel de **2.500 filas en 11 milisegundos**, y el cifrado de contraseñas tarda apenas una décima de segundo —instantáneo para el equipo, pero un freno real contra ataques automatizados—. Con esto demostramos que la solución no solo ahorra tiempo, sino que es estable y segura para operar desde el día uno. Muchas gracias por su atención; quedamos atentos a sus preguntas.»

---

## Bloque 3: Banco de Preguntas de Defensa (`5 min`)

### A. Preguntas Clave (Negocio, Arquitectura y Seguridad)

| Posible Pregunta | Respuesta Directa y Fundamentada |
| :--- | :--- |
| **¿Por qué no agregaron un botón para eliminar cotizaciones del historial?** | Por **integridad de auditoría financiera**. Al usar un folio correlativo (`COT-XXXX`), borrar registros genera saltos en la numeración. Si un analista comete un error, emite una nueva cotización y queda trazabilidad completa de todo lo gestionado. |
| **¿Qué pasa si eliminan la cuenta de un analista que cotizó meses atrás?** | La clave foránea `id_usuario` usa `ON DELETE SET NULL` combinada con un **snapshot** del nombre y correo al emitir. El historial jamás queda en `NULL` ni pierde datos; mantiene el nombre original etiquetado como *Cuenta eliminada*. |
| **¿Por qué no alojar el servidor en el notebook del Jefe COMEX?** | Porque un portátil se suspende, se apaga o sale de oficina, creando un **Punto Único de Falla (SPOF)** que bloquea a los otros 2 analistas. En una instancia AWS privada (\$5–\$10 USD/mes) logramos disponibilidad 24/7 y cero tarifas confidenciales guardadas en discos locales. |
| **¿Por qué el Flete Local se suma como monto total y no por contenedor?** | Porque la logística terrestre es variable: depende de si una rampla consolida 2 contenedores de 20', la distancia a planta o la tarifa negociada por viaje. Dejarlo como monto global explícito evita supuestos falsos y da control real al analista. |
| **¿Por qué el límite de buque es referencial y alerta en 40' pero bloquea en 20'?** | Porque no se conoce el buque específico de cada zarpe. Aplicamos el techo general de la industria (\~24.000 cont. de 20' = 552.000 Ton y \~12.000 cont. de 40' = 300.000 Ton): entre 300.000 y 552.000 Ton permitimos cotizar avisando en 40' que requiere más de un embarque, y sobre 552.000 Ton bloqueamos como borde máximo operativo. |
| **¿Qué pasa si falla la API de `mindicador.cl` o no hay internet?** | La consulta tiene un `timeout` de 2 segundos y caché en memoria de 1 hora. Si la API cae o no hay conexión, el sistema entra automáticamente en modo respaldo usando el tipo de cambio referencial sin detener la operación. |

---

### B. Preguntas de "Ojo Agudo" (La Quinta Pata del Gato)

| Pregunta Crítica / De Ojo Agudo | Cómo Responder con Solvencia Técnica |
| :--- | :--- |
| **Si proponen AWS en el plan de mantención, ¿por qué siguen usando SQLite y no PostgreSQL (RDS) desde el día 1?** | Por **proporcionalidad de costo y carga real**. Para 3 usuarios y 45 cotizaciones al mes (< 5 MB/año), SQLite en modo `WAL` responde en 14 ms con 0% de fallos y cero costo adicional de licencia/instancia. Levantar un RDS dedicado triplicaría el costo mensual innecesariamente hoy, pero dejamos la migración a PostgreSQL planificada en la Fase 2 si el sistema escala a otras gerencias. |
| **¿Por qué generan el PDF en el navegador (`jsPDF`) y no en el servidor (Python)? ¿No podría un usuario alterar el HTML/JS antes de descargar?** | Excelente observación. Lo generamos en cliente para **descargar de CPU al servidor** y lograr PDFs vectoriales instantáneos. Respecto a integridad: el registro oficial y legalmente auditable **no es el PDF local**, sino la fila inmutable guardada en SQLite (`cotizaciones`). Si alguien alterara un PDF en su PC, la jefatura contrasta el folio `COT-XXXX` en el historial del servidor y detecta la discrepancia de inmediato. |
| **¿Qué pasa si el servidor queda sin internet varios días y el dólar sube \$80 pesos, pero el sistema sigue usando la tasa de respaldo?** | El reporte y la pantalla muestran explícitamente la **fuente y fecha del tipo de cambio aplicado** (*"Tasa referencial de respaldo — Modo sin conexión"*), por lo que el analista ve de inmediato que no es el Dólar Observado del día. Además, en el Plan de Mantención adaptativo está contemplado poder ajustar la tasa de respaldo o cambiar la fuente oficial del Banco Central. |
| **Si alguien ve el código fuente, `app.secret_key` tiene un valor por defecto en texto plano. ¿Eso no es una vulnerabilidad en producción?** | En el código usamos `os.environ.get('SECRET_KEY', '...')`: el valor por defecto existe solo para facilitar la ejecución local de demostración. En el despliegue productivo en AWS, la llave se inyecta obligatoriamente mediante **variable de entorno segura del sistema operativo** (o AWS Systems Manager Parameter Store), anulando por completo el valor por defecto. |
| **¿Por qué usan sesiones basadas en cookies de Flask y no JWT o OAuth2?** | Porque esta aplicación es un **monolito web renderizado en servidor (Jinja2)** sin aplicación móvil ni microservicios externos que consuman APIs. Las cookies firmadas de Flask (con `HttpOnly` y `SameSite`) son más seguras y simples que guardar JWT en `localStorage` (que queda expuesto a XSS). Si en Fase 2 se integra con el Active Directory de CINTAC, ahí sí se adopta OAuth2 / SAML corporativo. |
| **¿Qué ocurre si dos analistas cotizan exactamente en el mismo milisegundo? ¿No falla SQLite con `database is locked`?** | Mitigamos ese escenario que detectamos en la Fase 3 activando **`PRAGMA journal_mode = WAL;`** (permite lecturas y escrituras sin bloquearse mutuamente) junto a un **`timeout = 15.0` segundos** por conexión. Para 3 usuarios concurrentes, la probabilidad de colisión real que supere 15 segundos es prácticamente nula. |
| **¿Por qué no implementaron recuperación de contraseña ("Olvidé mi clave") por correo?** | Por **superficie de ataque y contexto de 3 usuarios**. Enviar correos exige configurar un servidor SMTP corporativo con credenciales adicionales y expone vectores de enumeración de usuarios. En un equipo de 3 personas que trabajan juntas, si un analista olvida su clave, el Administrador COMEX recrea su acceso en 10 segundos con trazabilidad directa y sin perder su historial. |
| **¿Por qué dejaron `app.py` con acceso a `/` sin login en la demostración? En producción cualquiera en la red vería el cotizador.** | En la entrega actual se mantuvo `/` accesible como vista de demostración rápida, mientras que `/panel_interno` y todos los endpoints administrativos exigen sesión. Para el despliegue en producción en AWS (donde además solo entran las IP autorizadas por *Security Groups*), el acceso raíz se redirige directamente a `/login` exigiendo autenticación obligatoria para cualquier operación. |