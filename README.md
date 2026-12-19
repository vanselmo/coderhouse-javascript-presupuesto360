# Proyecto Presupuesto360 - Simulador de presupuesto mensual

## Descripción

Este proyecto es una aplicación web desarrollada con JavaScript como trabajo final del curso de JavaScript de Coderhouse. Presupuesto360 permite a los usuarios gestionar sus ingresos, gastos y ahorros de forma interactiva, consultar sus transacciones y calcular el balance de su presupuesto mensual.

## Características

- Registro y eliminación de ingresos, gastos y ahorros.
- Búsqueda de transacciones por nombre.
- Filtrado de transacciones según su tipo y rango de valores.
- Visualización de las transacciones y cálculo del presupuesto.
- Carga de transacciones de ejemplo desde un archivo JSON.
- Guardado de transacciones en el almacenamiento local del navegador.
- Consulta de cotizaciones de distintas monedas respecto al euro mediante una API externa.

## Tecnologías utilizadas

- HTML5 y CSS3.
- JavaScript para la gestión de transacciones y la interacción con el usuario.
- Bootstrap 5 para la interfaz.
- SweetAlert2 para mostrar mensajes y notificaciones.
- Fetch API, JSON y localStorage.

## Instalación

1. Clona este repositorio en tu máquina local.
2. Abre una terminal y navega hasta la carpeta del proyecto.
3. Inicia un servidor web local. Por ejemplo, si tienes Python 3 instalado, utiliza el siguiente comando:

   ```bash
   python3 -m http.server 8000
   ```

## Uso

1. Abre tu navegador y visita `http://localhost:8000`.
2. Introduce tu nombre y accede al simulador.
3. Utiliza el menú principal para gestionar las transacciones y consultar el presupuesto.

Es recomendable utilizar un servidor local en lugar de abrir directamente el archivo HTML, ya que la aplicación utiliza Fetch API para cargar los datos del archivo JSON.

La consulta de cotizaciones requiere conexión a Internet y una clave válida del proveedor de la API. El simulador de presupuesto no depende de dicha consulta.

## Estructura del proyecto

- `index.html`: Página principal de la aplicación.
- `css/estilo.css`: Estilos de la interfaz.
- `js/main.js`: Lógica de gestión de transacciones e interacción con el usuario.
- `data/datos.json`: Datos de ejemplo utilizados al iniciar el simulador.
- `img/`: Imágenes utilizadas en el sitio.
