# 🛡️ Incident Response Write-Up: Tempest

## 📖 Introducción
Este proyecto documenta el análisis forense realizado en el laboratorio **Tempest**, donde se simuló un ataque real en un entorno Windows.  
El objetivo principal fue asumir el rol de un **analista de respuesta a incidentes (IR)** y reconstruir la **cadena completa de ataque**, desde el acceso inicial hasta el reconocimiento interno del adversario.

El análisis se desarrolló sobre múltiples fuentes de evidencia:

- Registros de **Windows Event Logs**
- Registros de **Sysmon**
- Captura de tráfico en **PCAP**

La correlación entre estas fuentes permitió identificar con precisión las tácticas y técnicas utilizadas por el atacante.

---

## 🛠️ Metodología aplicada
El proceso de investigación se estructuró en varias fases clave:

1. **Validación de artefactos**
   - Cálculo de hashes criptográficos para verificar la integridad de los archivos.
   - Confirmación de que los registros no habían sido alterados.

2. **Extracción y análisis de registros**
   - Conversión de archivos **EVTX** a CSV con `EvtxECmd`.
   - Uso de **Timeline Explorer** para filtrar eventos relevantes.
   - Visualización y correlación de procesos con **SysmonView**.

3. **Análisis de tráfico de red**
   - Inspección de la captura con **Wireshark** y **Brim**.
   - Filtrado de conexiones hacia dominios e IPs externas.
   - Reconstrucción de comunicaciones con la infraestructura atacante.

---

## 🔎 Cadena de ataque identificada

### 1. Acceso inicial
- El ataque comenzó con la descarga y ejecución de un **documento malicioso**.
- El archivo fue abierto con **Microsoft Word**, lo que desencadenó la creación de procesos anómalos.
- Se detectó el uso de **PowerShell con cadenas Base64**, evidenciando técnicas de ofuscación.

### 2. Explotación de vulnerabilidad
- El documento explotó la vulnerabilidad **Follina (CVE-2022-30190)** en **MSDT**.
- Esta falla permitió la **ejecución remota de código** sin necesidad de macros.

### 3. Descarga de payloads adicionales
- Tras la explotación, el sistema descargó varias cargas maliciosas desde un servidor remoto.
- Una de ellas fue ubicada en directorios de **inicio automático** para mantener persistencia.
- Otra fue descargada con **certutil**, técnica de *Living off the Land*.

### 4. Persistencia y ejecución
- El payload de la etapa 2 se ejecutaba en cada inicio de sesión.
- Se comprobó la relación entre **explorer.exe** y procesos secundarios vinculados al binario malicioso.

### 5. Comunicación con C2
- Se identificaron conexiones hacia un **servidor de comando y control (C2)**.
- El tráfico utilizaba **HTTP GET** con parámetros codificados en **Base64**.
- Dichos parámetros contenían resultados de comandos ejecutados en la máquina víctima.

### 6. Reconocimiento interno
- El adversario ejecutó comandos de reconocimiento:
  - Enumeración de usuarios y grupos locales.
  - Validación de políticas de contraseñas y privilegios.
  - Revisión de **puertos en escucha** en busca de acceso remoto adicional.
- Se accedió a un archivo sensible que contenía credenciales en texto plano.

---

## 📌 Hallazgos clave
- **Vector inicial**: Documento malicioso abierto en Word.
- **Vulnerabilidad explotada**: `CVE-2022-30190 (Follina)`.
- **Persistencia**: Payload en directorio de inicio automático.
- **Infraestructura atacante**: Servidores externos usados para descargas y C2.
- **Técnicas observadas**:
  - PowerShell con Base64.
  - Abuso de binarios legítimos de Windows (*LoLBins*).
  - Reconocimiento interno de usuarios, grupos y servicios.

---

## ✅ Conclusiones
El escenario de **Tempest** representa un ataque avanzado de múltiples etapas que incluyó:

- Ingeniería social mediante un documento malicioso.
- Explotación de una vulnerabilidad crítica en MSDT.
- Descarga de payloads adicionales con persistencia.
- Comunicación activa con servidores C2.
- Reconocimiento interno y búsqueda de información sensible.

Este caso práctico demuestra la importancia de:

- Mantener sistemas **parcheados y actualizados**.
- Monitorear constantemente eventos en **endpoints** y **red**.
- Implementar **detección temprana** de comportamientos anómalos.
- Reforzar la **capacidad de respuesta a incidentes**.

---

## 📂 Herramientas utilizadas
- [EvtxECmd](https://github.com/EricZimmerman/evtx)  
- [Timeline Explorer](https://ericzimmerman.github.io/#!index.md)  
- SysmonView  
- Event Viewer  
- Wireshark  
- Brim  

---

## 📅 Resumen en línea temporal
1. **Descarga y ejecución de documento malicioso**  
2. **Explotación de Follina (CVE-2022-30190)**  
3. **Descarga de payloads adicionales**  
4. **Persistencia en el sistema**  
5. **Conexión con C2 y envío de datos**  
6. **Reconocimiento interno y exfiltración de información**

---

✍️ *Este write-up fue creado con fines educativos y de práctica en respuesta a incidentes.*
