# sistema-inventario-bomberos-sql
# Sistema de Inventario y Control de Material Menor (SQL Server)

Base de datos relacional diseñada para digitalizar y auditar el inventario operativo y patrimonial de la Primera Compañía de Bomberos de Quirihue (unidades BR-1, BF-1, Z-1 y B-1).

## Características Principales
* **Arquitectura Relacional (DDL):** Tablas normalizadas con claves primarias, foráneas e integridad referencial (`CARRO`, `CATEGORIA`, `UBICACION_COMPARTIMENTO`, `MATERIAL_MENOR`, `VOLUNTARIO`).
* **Control Patrimonial y Operativo:** Registro detallado por cajonera/compartimento, valoración en CLP y alertas de mantención preventiva.
* **Automatización (DML y Stored Procedures):** Procedimientos almacenados (`sp_ConsultarInventarioPorCarro`) para filtrado instantáneo y soporte para lectura mediante códigos QR.

## Tecnologías Utilizadas
* Microsoft SQL Server / SQL Server Management Studio (SSMS)
* Integración de lectura QR vía Wi-Fi (*Barcode to PC*)# Sistema de Inventario y Control de Material Menor (SQL Server)

Base de datos relacional diseñada para digitalizar y auditar el inventario operativo y patrimonial de la Primera Compañía de Bomberos de Quirihue (unidades BR-1, BF-1, Z-1 y B-1).

## Características Principales
* **Arquitectura Relacional (DDL):** Tablas normalizadas con claves primarias, foráneas e integridad referencial (`CARRO`, `CATEGORIA`, `UBICACION_COMPARTIMENTO`, `MATERIAL_MENOR`, `VOLUNTARIO`).
* **Control Patrimonial y Operativo:** Registro detallado por cajonera/compartimento, valoración en CLP y alertas de mantención preventiva.
* **Automatización (DML y Stored Procedures):** Procedimientos almacenados (`sp_ConsultarInventarioPorCarro`) para filtrado instantáneo y soporte para lectura mediante códigos QR.

## Tecnologías Utilizadas
* Microsoft SQL Server / SQL Server Management Studio (SSMS)
* Integración de lectura QR vía Wi-Fi (*Barcode to PC*)
