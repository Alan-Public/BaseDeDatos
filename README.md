# 🗄️ Guía de Fundamentos de Bases de Datos

Este documento proporciona una visión general técnica sobre el almacenamiento, gestión y organización de datos en entornos de software modernos.

---

## 📖 ¿Qué es una Base de Datos?

Una **Base de Datos (BD)** es un sistema organizado para recopilar y almacenar datos de manera electrónica. Permite que grandes volúmenes de información sean consultados y actualizados de forma eficiente.

Para interactuar con los datos, se utiliza un **DBMS** (Database Management System), el cual actúa como interfaz entre la base de datos, el usuario y las aplicaciones.

---

## 🏗️ Clasificación: SQL vs NoSQL

La decisión más importante al diseñar un sistema es elegir el modelo de datos adecuado.

### 1. Relacionales (SQL)
Se basan en el modelo de tablas. Son ideales cuando la integridad de los datos es crítica.
* **Estructura:** Esquema fijo (Tablas, Filas, Columnas).
* **Lenguaje:** SQL (Structured Query Language).
* **Propiedades:** Cumplen con **ACID** (Atomicidad, Consistencia, Aislamiento, Durabilidad).

[Image of relational vs non-relational database structure]

### 2. No Relacionales (NoSQL)
Diseñadas para modelos de datos específicos y esquemas flexibles.
* **Tipos:** Documentales, Clave-Valor, Grafos y Columnares.
* **Escalabilidad:** Generalmente mejor escalabilidad horizontal.
* **Propiedades:** Suelen seguir el teorema **BASE** (Basic Availability, Soft state, Eventual consistency).

---

## 📑 Conceptos Esenciales

| Concepto | Definición |
| :--- | :--- |
| **Primary Key (PK)** | Identificador único para cada registro en una tabla. |
| **Foreign Key (FK)** | Campo que vincula un registro de una tabla con otra tabla. |
| **Índice** | Estructura de datos que mejora la velocidad de las operaciones de búsqueda. |
| **Transacción** | Conjunto de operaciones que se ejecutan como una única unidad lógica. |
| **Normalización** | Técnica para organizar los datos y