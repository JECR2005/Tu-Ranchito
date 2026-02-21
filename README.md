# Tu Ranchito - Proyecto Web

**Tu Ranchito** es una página web diseñada como un portal de comercio electrónico (e-commerce) para promover y vender productos mexicanos traídos directamente del campo.

## 🚀 ¿Por Qué se Creó?

Este proyecto nace de la iniciativa de conectar a los consumidores finales con los **verdaderos productores del campo mexicano**. 

En la actualidad, muchos productos agrícolas y artesanales de excelente calidad no llegan a las ciudades o lo hacen a precios muy elevados debido a los múltiples intermediarios. **Tu Ranchito** busca eliminar esas barreras, proporcionando una plataforma:

1. **Justa:** Ayudando a los agricultores locales a tener un nuevo canal de distribución y mayores ganancias por su trabajo.
2. **Auténtica:** Promoviendo el consumo de productos nacionales elaborados con tradiciones milenarias.
3. **Escalable:** Con una interfaz clara, intuitiva y estéticamente atractiva que facilita la navegación y compra.

## 🛠️ ¿Cómo Funciona?

El portal funciona puramente del lado del cliente como un escaparate visual y demostrativo. Sus principales funciones son:

*   **Página Principal (`index.html`):** Funciona como la cara de la marca. Presenta la misión, visión, los valores de la empresa, y enlaces directos a diversas categorías de productos.
*   **Visualización de Productos (`product.html` y `script.js`):** La página de productos lee el parámetro en la URL (ej. `?category=maiz`) y usa JavaScript para inyectar dinámicamente el contenido desde un objeto central de datos (`productsData` en `script.js`).
*   **Carrito de Compras Universal:** Un carrito flotante interactivo (escrito en HTML, CSS y controlado por JS) que permite a los usuarios agregar productos desde un Modal interactivo y administrar cantidades.
*   **Detalle Modal:** Al hacer clic en un producto, se abre una ventana modal en lugar de redirigir a otra página. Esto mantiene una experiencia de usuario rápida y fluida para que el cliente no pierda su lugar en la tienda.
*   **Ajustes visuales (`style.css`):** Una hoja de estilo rica y adaptativa que incluye diseño de la marca, "modos oscuros" y manejo adaptativo de imágenes (por ejemplo, evitar que las botellas se vean recortadas).

## 🗂️ Estructura del Proyecto

*   `index.html`: La vista principal del Hub de la tienda.
*   `product.html`: Plantilla base para renderizar las categorías (Maíz, Destilados, Agave, etc.).
*   `script.js`: Toda la lógica para renderizar los productos, controlar el modal y administrar el estado del Carrito de Compras.
*   `style.css`: Controla la arquitectura, el diseño y las animaciones de la experiencia de usuario.

---
*Este proyecto es parte de un esfuerzo por crear aplicaciones web mexicanas de alta calidad, dinámicas y fáciles de usar.*
