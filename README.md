# Touden — Videojuego Relajante 2D (Metroidvania Lite)

Plataforma interactiva de videojuego relajante en 2D ejecutado de forma **100% offline** para PC (Windows), con mecánicas de exploración, gestión de inventario apilable, sistema de cocina y guardado local en campamentos sin latencia de red.

* **Equipo:** Touden
* **Integrantes:** Anthony Hernández Gamiño · Silvano Joset Valdivia Franco
* **Institución:** Universidad de Guadalajara — Centro Universitario de Los Altos (CUALTOS)
* **Docente:** Miguel Ángel Sanabria Valdez
* **Versión actual:** `v1.0 candidata` (Diciembre 2026)

---

## 🏗️ Arquitectura y Stack Tecnológico

El sistema implementa una **arquitectura en 3 capas desacopladas** mediante señales internas de GDScript (`Observer`) y una capa única de acceso a datos (`Repository`):

1. **Capa de Presentación (`Godot UI` / `CMP-01`):** Renderizado de mapa 2D, HUD global, mochila de 20 ranuras y vistas de campamento (`IUserInterface`).
2. **Capa de Lógica de Juego (`GameplayService` / `CMP-02` e `InventoryService` / `CMP-03`):** Reglas de supervivencia, energía, fatiga, habilidades especiales, obstáculos y recetas de cocina (`IGameplayService`, `IInventoryService`).
3. **Capa de Persistencia (`DataStorageSQLite` / `CMP-04`):** Acceso transaccional único a la base de datos local embebida (`IDataStorage`).

| Tecnología | Uso en el proyecto |
| :--- | :--- |
| **Godot Engine (GDScript)** | Motor gráfico 2D y lógica de negocio ejecutada localmente (`videojuego_relajante.exe`). |
| **SQLite 3 (`godot-sqlite`)** | Motor de base de datos relacional embebido en cliente (`game.db`, normalizado en 3FN). |
| **Figma** | Diseño de wireframes, guía de estilo (WCAG AA) y prototipo interactivo validado. |
| **Lucidchart / Google Sheets** | Modelado UML (clases, componentes, despliegue) y diccionario de datos. |

---

## 📂 Estructura del Repositorio

```text
Proyecto-modular/
├── docs/          # Especificación de Requisitos (ERS) y Documento de Diseño (DDS IEEE 1016)
├── uml/           # Diagramas de clases, componentes, despliegue y modelo E/R
├── sql/           # Script DDL completo (schema_v1.0.sql) para SQLite 3
├── ui/            # Guía de estilo, wireframes y evidencias de pruebas de usabilidad (P06)
└── README.md      # Documentación general del repositorio
