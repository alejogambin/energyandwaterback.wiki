# Definición de Tablas de la Base de Datos

## Tabla: Usuario

| Campo            | Tipo de Dato         | Restricciones                        |
|------------------|---------------------|--------------------------------------|
| id               | INT                 | AUTO_INCREMENT, PRIMARY KEY          |
| nombre           | VARCHAR(100)        | NOT NULL                             |
| apellido         | VARCHAR(100)        | NOT NULL                             |
| email            | VARCHAR(150)        | NOT NULL, UNIQUE                     |
| contraseña       | VARCHAR(255)        | NOT NULL                             |
| fecha_nacimiento | DATE                |                                      |
| telefono         | VARCHAR(20)         |                                      |
| direccion        | VARCHAR(255)        |                                      |
| rol              | ENUM                | ('Reclutador', 'Candidato'), NOT NULL|
| fecha_registro   | TIMESTAMP           | DEFAULT CURRENT_TIMESTAMP            |
| estado           | ENUM                | ('Activo', 'Inactivo'), DEFAULT 'Activo' |

---
## TABLA: OfertaLaboral
| Campo            | Tipo de Dato         | Restricciones                        |
|------------------|---------------------|--------------------------------------|
| id               | INT                 | AUTO_INCREMENT, PRIMARY KEY          |
| titulo           | VARCHAR(200)        | NOT NULL                             |
| descripcion      | TEXT                |                                      |
| ubicacion        | VARCHAR(150)        |                                      |
| salario          | DECIMAL(10,2)       |                                      |
| tipo_contrato    | ENUM                | ('Indefinido', 'Temporal', 'Honorarios', 'Práctica'), DEFAULT 'Indefinido' |
| fecha_publicacion| DATE                | DEFAULT CURRENT_DATE                 |
| fecha_cierre     | DATE                |                                      |
| estado           | ENUM                | ('Vigente', 'Cerrada', 'Baja'), DEFAULT 'Vigente' |
| reclutador_id    | INT                 | NOT NULL, FOREIGN KEY (Usuario.id)   |

---

## TABLA: Postulacion
| Campo              | Tipo de Dato         | Restricciones                        |
|--------------------|---------------------|--------------------------------------|
| id                 | INT                 | AUTO_INCREMENT, PRIMARY KEY          |
| candidato_id       | INT                 | NOT NULL, FOREIGN KEY (Usuario.id)   |
| oferta_laboral_id  | INT                 | NOT NULL, FOREIGN KEY (OfertaLaboral.id) |
| estado_postulacion | ENUM                | ('Postulando', 'Revisando', 'Entrevista Psicológica', 'Entrevista Personal', 'Seleccionado', 'Descartado'), DEFAULT 'Postulando' |
| comentario         | TEXT                |                                      |
| fecha_postulacion  | TIMESTAMP           | DEFAULT CURRENT_TIMESTAMP            |
| fecha_actualizacion| TIMESTAMP           | DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP |

---

## TABLA: AntecedenteAcademico
| Campo           | Tipo de Dato         | Restricciones                        |
|-----------------|---------------------|--------------------------------------|
| id              | INT                 | AUTO_INCREMENT, PRIMARY KEY          |
| candidato_id    | INT                 | NOT NULL, FOREIGN KEY (Usuario.id)   |
| institucion     | VARCHAR(150)        | NOT NULL                             |
| titulo_obtenido | VARCHAR(150)        | NOT NULL                             |
| anio_ingreso    | YEAR                |                                      |
| anio_egreso     | YEAR                |                                      |

---

## TABLA: AntecedenteLaboral

| Campo         | Tipo de Dato         | Restricciones                        |
|---------------|---------------------|--------------------------------------|
| id            | INT                 | AUTO_INCREMENT, PRIMARY KEY          |
| candidato_id  | INT                 | NOT NULL, FOREIGN KEY (Usuario.id)   |
| empresa       | VARCHAR(150)        | NOT NULL                             |
| cargo         | VARCHAR(150)        | NOT NULL                             |
| funciones     | TEXT                |                                      |
| fecha_inicio  | DATE                |                                      |
| fecha_termino | DATE                |                                      |

---
## Diagrama de base de datos
![image](https://github.com/user-attachments/assets/b5ca8818-e064-4388-abb9-2e05bf2178a8)