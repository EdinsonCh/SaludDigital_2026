# Proyecto Big Data: SaludDigital_2026
## Análisis de Pacientes, MongoDB y GitHub

### Descripción General
Prototipo funcional de análisis de datos para el **Centro Médico Bienestar 2026**, aplicando un flujo completo tipo Big Data: simulación de registros, limpieza ETL, almacenamiento NoSQL en MongoDB Atlas, visualización analítica, control de versiones en GitHub e integración continua con Jenkins.

### Tecnologías Utilizadas
- **Lenguaje y Análisis:** Python 3.14, Pandas, NumPy, Matplotlib
- **Base de Datos NoSQL:** MongoDB Atlas (`SaludDigital_2026.pacientes`)
- **Entorno y Control de Versiones:** Visual Studio Code, Git y GitHub
- **Integración Continua (CI):** Jenkins

### Fases del Proyecto
1. **Fase 1 – Creación de Archivos:** Generación automática de directorios (`data`, `database`, `reports`, `ci`, `git`, `scripts`) mediante `pathlib`.
2. **Fase 2 – Definición de Esquema:** Creación de `data/base.csv` con las 8 variables clínicas y financieras requeridas.
3. **Fase 3 – Generación de Datos Aleatorios:** Simulación de 100,000 registros en `data/pacientes.csv` incluyendo valores nulos, `NA`, formatos mixtos de fecha y duplicados.
4. **Fase 4 – Proceso ETL:** Depuración de duplicados (99,500 registros únicos), imputación de valores faltantes, estandarización de fechas (`YYYY-MM-DD`) y exportación a `database/pacientes_clean.csv`.
5. **Fase 5 – Carga en MongoDB:** Inserción por lotes de los 99,500 documentos limpios en la colección `pacientes` de MongoDB Atlas.
6. **Fase 6 – Visualización de Datos:** Generación de indicadores gráficos y tabulares en `reports/`.

### Resultados Visuales
#### 1. Pacientes atendidos por servicio
![Pacientes por servicio](reports/pacientes_atendidos_por_servicio.png)

#### 2. Distribución por sexo
![Distribución por sexo](reports/distribución%20por%20sexo.png)

#### 3. Distribución de edades
![Distribución de edades](reports/distribución%20de%20edades.png)

#### 4. Promedio de montos por distrito
![Promedio de montos por distrito](reports/promedio_de_montos_por_distrito.png)

### Conclusiones
- **Demanda por especialidad:** Medicina General concentra el mayor volumen de atenciones tras la imputación de registros sin especialidad definida, seguido de forma equilibrada por Odontología, Pediatría, Laboratorio, Cardiología y Traumatología.
- **Perfil demográfico:** La atención muestra una distribución homogénea entre pacientes femeninos y masculinos a lo largo de todos los grupos etarios (1 a 90 años).
- **Comportamiento financiero:** El gasto promedio por atención se mantiene estable alrededor de S/ 425 por distrito, permitiendo proyectar ingresos por sede y optimizar la asignación de recursos médicos.

### Autor
- **Edinson David Chuquilín Hernández**
- Curso: Tópicos Especiales en Inteligencia de Negocios — UNC-EPIS-2026-2
- Fecha: 14.12.2026
