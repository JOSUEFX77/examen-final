# Caso 3 – Préstamos de Biblioteca

**Nombre:** [TU NOMBRE COMPLETO]
**Matrícula:** [TU MATRÍCULA]

---

## Descripción

Aplicación de escritorio en **C# (Windows Forms)** hecha con Visual Studio. Permite registrar el préstamo de un libro y cobrar una mora si se devuelve tarde. Todo funciona en un solo formulario (`frmPrestamos`) que usa `DateTimePicker`, `ErrorProvider` y `MessageBox`.

**Reglas del negocio**

- Fecha límite = fecha del préstamo + días del préstamo.
- Mora = **RD$25** por cada día de retraso.
- Se usa un acumulador que guarda la mora total cobrada.

---

## Datos de entrada

| Campo | Control | Regla de validación (ErrorProvider) |
|---|---|---|
| Estudiante | `txtEstudiante` | Error si está vacío o contiene números o símbolos |
| Código | `txtCodigo` | Error si no tiene exactamente 4 dígitos |
| Título | `txtTitulo` | Error si está vacío |
| Fecha | `dtpPrestamo` | Fecha del préstamo (selector de fecha) |
| Días | `txtDias` | Error si no es un entero entre 1 y 15 |
| Devuelto el | `dtpDevolucion` | Error si es anterior a la fecha del préstamo |

---

## Proceso

**Botón Prestar**
1. Valida todos los campos. Si hay errores, muestra los íconos del `ErrorProvider` y un mensaje **Error** ("Hay campos inválidos").
2. Calcula la fecha límite (fecha del préstamo + días) y la muestra.
3. Bloquea los datos del préstamo y deshabilita el botón Prestar.

**Botón Devolver**
1. Si no hay un préstamo registrado, muestra un mensaje **Warning**.
2. Valida que la fecha de devolución no sea anterior a la del préstamo.
3. Calcula los días de retraso (`fecha devuelta − fecha límite`, mínimo 0) y la mora (`días × RD$25`).
4. Si hay retraso, muestra un mensaje **Warning** de entrega con retraso.
5. Pide confirmación con un mensaje **Question** (Sí/No).
6. Suma la mora al acumulador, muestra el retraso y la mora, y desbloquea los campos.
7. Muestra un mensaje **Information** con los días de retraso y la mora a pagar.

**Botón Salir**
- Muestra un mensaje **Question** (Sí/No) para confirmar la salida.

---

## Salida

| Mensaje | Cuándo aparece |
|---|---|
| **Error** | Hay campos inválidos |
| **Warning** | Se devuelve sin un préstamo registrado, o se entrega con retraso |
| **Question (Sí/No)** | Confirmar la devolución y confirmar la salida |
| **Information** | Días de retraso y mora a pagar |

### Caso de prueba

| Dato | Valor |
|---|---|
| Estudiante | Marta López |
| Código | 1001 |
| Título | Lógica |
| Fecha del préstamo | 01/12/2026 |
| Días | 3 |
| **Fecha límite** | **04/12/2026** |
| Devuelto el | 08/12/2026 |
| **Resultado** | **4 días de retraso, mora RD$100.00** |

---

## Capturas

> Guarda tus capturas en la carpeta `capturas/` con estos nombres.

| Captura | Archivo |
|---|---|
| Formulario al iniciar | ![Formulario](capturas/01-formulario.png) |
| Validaciones con ErrorProvider | ![Validaciones](capturas/02-validaciones.png) |
| Préstamo registrado con la fecha límite | ![Prestamo](capturas/03-prestamo.png) |
| Warning por entrega con retraso | ![Warning](capturas/04-warning.png) |
| Confirmación de la devolución | ![Confirmacion](capturas/05-confirmacion.png) |
| Información de retraso y mora | ![Informacion](capturas/06-informacion.png) |
| Confirmación de salida | ![Salir](capturas/07-salir.png) |

---

## Cómo ejecutarlo

1. Abre el archivo `PrestamosDeBiblioteca.sln` con Visual Studio.
2. Presiona **F5** (o el botón **Iniciar**).

**Requisitos:** Windows, Visual Studio y .NET Framework 4.8 (carga de trabajo "Desarrollo de escritorio con .NET").

---

## Estructura del repositorio

```
PrestamosDeBiblioteca.sln
PrestamosDeBiblioteca/
  Program.cs
  frmPrestamos.cs
  frmPrestamos.Designer.cs
  frmPrestamos.resx
  App.config
  PrestamosDeBiblioteca.csproj
  Properties/AssemblyInfo.cs
capturas/
README.md
```
