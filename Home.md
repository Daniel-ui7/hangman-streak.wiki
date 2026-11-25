# Bienvenido a la Wiki de Hangman Streak 🎯

Esta wiki contiene la documentación técnica y de diseño del proyecto **Hangman Streak**, una implementación en Java del juego clásico del Ahorcado con sistema de puntuación dinámico, gestión de banco de palabras y persistencia relacional.

---

## 📌 Descripción del Proyecto

El sistema permite a los jugadores registrarse bajo un nombre único, seleccionar palabras clasificadas por categoría y dificultad, y acumular puntajes basados en los intentos restantes y la longitud de cada palabra. Todos los registros, partidas y clasificaciones globales se almacenan de forma persistente utilizando una base de datos embebida **H2** mediante **JDBC**.

### Objetivos Técnicos
* Aplicar **Programación Orientada a Objetos (POO)** y separación limpia de responsabilidades en capas (`ui`, `logica`, `dao`, `dto`, `conexion`).
* Implementar los patrones de diseño **DAO** (Data Access Object) y **DTO** (Data Transfer Object) para desacoplar la lógica de negocio del acceso a datos.
* Garantizar la calidad y estabilidad del software mediante pruebas unitarias automatizadas con **JUnit 5**.

---

## 🗂️ Índice de Documentación

Explora las siguientes secciones para conocer la arquitectura y especificaciones del sistema:

* **[[Requerimientos]]**: Detalle de los Requerimientos Funcionales (RF), Requerimientos No Funcionales (RNF) y Reglas de Negocio (RN).
* **[[Diagrama de Clases]]**: Modelado estructural en Mermaid de todos los paquetes, interfaces, clases y relaciones del proyecto.

---

## 🛠️ Stack Tecnológico

| Componente | Tecnología / Estándar |
| :--- | :--- |
| **Lenguaje** | Java (JDK 17+) |
| **Base de Datos** | H2 Database (Embebida / JDBC) |
| **Pruebas Unitarias** | JUnit 5 |
| **Entorno de Desarrollo** | IntelliJ IDEA |