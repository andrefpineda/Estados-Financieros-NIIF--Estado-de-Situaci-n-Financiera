Datos seleccionados:
# Estados Financieros NIIF - Estado de Situación Financiera

## Descripción

Este proyecto realiza el procesamiento en batch de un conjunto de datos abiertos relacionados con los Estados Financieros bajo NIIF. 

Se utiliza Apache Spark para analizar información financiera, específicamente valores asociados a activos, pasivos y patrimonio, con el fin de identificar registros relevantes, 
patrones y concentraciones económicas.

## Herramientas utilizadas

- Python
- Apache Spark
- Hadoop (HDFS)
- KAFKA
- ENTRE OTROS

## Fuente de datos

Datos abiertos de Colombia:
https://www.datos.gov.co/

## Instrucciones de ejecución

1. Descargar el dataset:

```bash
wget "https://www.datos.gov.co/resource/pfdp-zks5.csv"

2. Subir el archivo a HDFS:
file_path = "hdfs://localhost:9000/Tarea3/pfdp-zks5.csv” 

3. Ejecutar el script:
python3 tarea3.py
