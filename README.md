# Práctico SQL Server - library

Guía interactiva para resolver el trabajo práctico SQL Server con el script `InsertTPLibrary.sql` del profesor.

## Visualización

Podés abrir la guía directamente en el navegador a través de **raw.githack**:

https://raw.githack.com/Nikise23/sql-tp/main/index.html

## Sobre la guía

La página `index.html` está pensada para estudiar el práctico de SQL Server sobre la base **library**. Incluye:

- Los **22 puntos** del práctico, cada uno con su explicación.
- **SQL copiable** para pegar en SQL Server Management Studio o Azure Data Studio.
- **Filtros y búsqueda** por categoría (JOIN, agregación, vistas, etc.).
- **Progreso persistente** (se guarda en `localStorage` del navegador).
- **Tarjetas de repaso** para preparar la defensa oral.
- Cargador de script `.sql` del profesor para comparar tablas y columnas.

## Modelo de datos esperado

La guía está ajustada al script real del profesor (`InsertTPLibrary.sql`), que usa la base `library` con estas tablas y columnas:

- `Estudiantes` (`studentId`, `Nombre`, `Apellido`, `FechaNacimiento`, `Genero`, `Clase`, `Punto`)
- `Autores` (`authorId`, `Nombre`, `Apellido`)
- `Tipos` (`typeId`, `DescripcionTipo`)
- `Libros` (`bookId`, `NombreLibro`, `CantPaginas`, `Punto`, `authorId`, `typeId`)
- `Prestamos` (`borrowId`, `studentId`, `bookId`, `DiaPrestamo`, `DiaCompra`)

## Uso local

Cloná el repo y abrí `index.html` en cualquier navegador moderno. No requiere build ni dependencias.

```bash
git clone https://github.com/Nikise23/sql-tp.git
cd sql-tp
start index.html   # Windows
# open index.html  # macOS
# xdg-open index.html  # Linux
```
