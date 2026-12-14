# 🏥 Proyecto Big Data: SaludDigital_2026
## 📊 Análisis de Pacientes, MongoDB y GitHub

### 📋 Descripción General
El proyecto simula un caso real del sector Salud para el **Centro Médico Bienestar 2026**, abarcando desde la creación y depuración de datos masivos hasta su almacenamiento en una base de datos NoSQL (MongoDB Atlas) y visualización analítica, aplicando buenas prácticas de control de versiones con GitHub e integración continua con Jenkins.

---

### 🛠️ Tecnologías Utilizadas
* 🐍 **Lenguaje y Procesamiento:** Python 3.14, Pandas, NumPy
* 📈 **Visualización de Datos:** Matplotlib
* 🍃 **Base de Datos NoSQL:** MongoDB Atlas (`SaludDigital_2026.pacientes`)
* 💻 **Entorno de Desarrollo:** Visual Studio Code (Jupyter Notebooks)
* 🐙 **Control de Versiones:** Git y GitHub
* ⚙️ **Integración Continua (CI):** Jenkins

---

### 📁 Estructura del Proyecto
```bash
SaludDigital_2026/
├── data/
│   ├── base.csv
│   └── pacientes.csv
├── database/
│   └── pacientes_clean.csv
├── reports/
│   ├── pacientes_atendidos_por_servicio.png
│   ├── distribución por sexo.png
│   ├── distribución de edades.png
│   └── promedio_de_montos_por_distrito.png
├── ci/
│   ├── job_jenkins1.png
│   ├── job_jenkins2.png
│   ├── job_jenkins3.png
│   ├── job_jenkins4.png
│   ├── job_jenkins5.png
│   └── job_jenkins6.png
├── git/
│   ├── 1er_commit.png
│   ├── 2do_commit.png
│   ├── 3er_commit.png
│   ├── 4to_commit.png
│   ├── 5to_commit.png
│   └── 6to_commit.png
├── scripts/
│   ├── 1_Crear_Carpetas.ipynb
│   ├── 2_Crear_Estructura.ipynb
│   ├── 3_Generar_Data_Pacientes.ipynb
│   ├── 4_Proceso_ETL.ipynb
│   ├── 5_Loading_MongoDB.ipynb
│   └── 6_Reportes.ipynb
├── .env.example
├── .gitignore
└── README.md
```

---

### 🚀 Fases del Proyecto
1. **📂 Fase 1 – Creación de Archivos:** Generación automatizada de directorios (`data`, `database`, `reports`, `ci`, `git`, `scripts`) utilizando `os` y `pathlib`.
2. **🗂️ Fase 2 – Definición de Esquema:** Creación del archivo base `data/base.csv` con las 8 variables clínicas y financieras estructuradas.
3. **🎲 Fase 3 – Generación de Datos Aleatorios:** Simulación de 100,000 registros en `data/pacientes.csv` incorporando valores nulos, `NA`, formatos mixtos de fecha y registros duplicados.
4. **🧹 Fase 4 – Proceso ETL (Limpieza de Datos):** Eliminación de duplicados (99,500 registros únicos), imputación de valores faltantes, estandarización de fechas (`YYYY-MM-DD`) y exportación a `database/pacientes_clean.csv`.
5. **🍃 Fase 5 – Carga en MongoDB Atlas:** Inserción por lotes de los 99,500 documentos limpios hacia la colección `pacientes` en la base de datos `SaludDigital_2026`.
6. **📊 Fase 6 – Visualización de Datos:** Consulta directa desde MongoDB Atlas para generar los indicadores gráficos y tabulares almacenados en `reports/`.

---

### 📈 Resultados Visuales

#### 1️⃣ Número de pacientes atendidos por servicio
![Pacientes atendidos por servicio](reports/pacientes_atendidos_por_servicio.png)

#### 2️⃣ Distribución por sexo
![Distribución por sexo](reports/distribución%20por%20sexo.png)

#### 3️⃣ Distribución de edades
![Distribución de edades](reports/distribución%20de%20edades.png)

#### 4️⃣ Reporte tabular: promedio de montos por distrito
![Promedio de montos por distrito](reports/promedio_de_montos_por_distrito.png)

---

### 💡 Conclusiones
* **🏥 Demanda por especialidad:** *Medicina General* lidera el volumen de atenciones tras la imputación de registros sin especialidad especificada, manteniendo una distribución equilibrada entre *Odontología*, *Pediatría*, *Laboratorio*, *Cardiología* y *Traumatología*.
* **👥 Perfil demográfico:** El flujo de pacientes presenta una proporción homogénea entre sexo femenino y masculino a lo largo de todos los rangos de edad (1 a 90 años).
* **💰 Comportamiento financiero:** El monto promedio por atención se mantiene estable alrededor de **S/ 425.00** por distrito, facilitando la proyección de ingresos y la asignación de recursos médicos por sede.

---

### 👨‍💻 Autor
```bash
Proyecto desarrollado aplicando conceptos de Big Data, VS Code, Python, MongoDB y Jenkins.

Autor: Edinson David Chuquilín Hernández
Curso: Tópicos Especiales en Inteligencia de Negocios
Código: UNC-EPIS-2026-2
Fecha: 14.12.2026
```
