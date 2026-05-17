# Proyecto de Software: ElectroHogar Ometepe

## 1. Título del Proyecto
**ElectroHogar Ometepe** - Plataforma Digital de Catálogo y Gestión de Pedidos de Línea Blanca.

## 2. Resumen
Este proyecto consiste en una aplicación web interactiva diseñada para modernizar la experiencia de compra de electrodomésticos en la Isla de Ometepe. La plataforma permite a los usuarios navegar por un catálogo categorizado, gestionar un carrito de compras y formalizar pedidos directamente a través de WhatsApp, facilitando la comunicación entre el cliente y el comercio local.

---

## 3. Desarrollo

### 3.1 Documento de Requerimientos
Desde la perspectiva del cliente, el sistema debe cumplir con las siguientes funciones:
- **Visualización de Productos**: Acceso a imágenes, nombres, categorías y precios actualizados.
- **Filtrado Dinámico**: Capacidad de filtrar productos por categorías (Refrigeradoras, Cocinas, Lavadoras, etc.).
- **Gestión de Carrito**: Agregar, eliminar y modificar cantidades de productos en tiempo real.
- **Persistencia de Datos**: Los productos en el carrito deben permanecer guardados incluso si se cierra el navegador (Local Storage).
- **Finalización de Compra**: Formulario interactivo para capturar datos de entrega.
- **Integración con WhatsApp**: Envío automatizado del detalle del pedido al número oficial de la tienda.
- **Diseño Responsivo**: Navegación fluida tanto en dispositivos móviles como en computadoras.

### 3.2 Simulación de Etapas

#### Fase de Análisis
Se identificó la necesidad de un sistema ligero que no requiera un backend complejo para la toma de pedidos, aprovechando la popularidad de WhatsApp en la región. Se definieron las entidades principales: Producto, Categoría, Carrito y Pedido.

#### Fase de Diseño
Se optó por una estética moderna con "Glassmorphism" y micro-animaciones para transmitir calidad. La arquitectura se basa en el patrón de diseño orientado a componentes en Vanilla JavaScript para mantener el código limpio y mantenible.

### 3.3 Diagramas

#### Diagrama de Clases (Modelo Simplificado)
Este diagrama representa las entidades principales del sistema de una manera sencilla y directa.

```mermaid
classDiagram
    class Cliente {
        -String nombre
        -String telefono
        -String direccion
    }

    class Producto {
        +int id
        +String nombre
        +String categoria
        +float precio
    }

    class Carrito {
        +List productos
        +agregar_producto(Producto p) void
        +eliminar_producto(id) void
        +calcular_total() float
    }

    class Pedido {
        +Cliente cliente
        +Carrito carrito
        +enviar_whatsapp() void
    }

    Carrito o-- Producto : Almacena (1:N)
    Pedido *-- Cliente : Pertenece a (1:1)
    Pedido *-- Carrito : Contiene (1:1)
```

#### Diagrama Entidad-Relación (ERD)
Este diagrama representa cómo se relacionan los datos básicos de la tienda.

```mermaid
erDiagram
    CLIENTE ||--|| PEDIDO : realiza
    PEDIDO ||--o{ PRODUCTO : incluye
    
    CLIENTE {
        string telefono PK
        string nombre
        string direccion
    }
    
    PRODUCTO {
        int id PK
        string nombre
        string categoria
        float precio
    }
    
    PEDIDO {
        int id PK
        float total
        datetime fecha
    }
```

### 3.4 Detalle Paso a Paso de la Ejecución
1.  **Estructuración HTML5**: Definición de secciones semánticas (header, banner, catálogo, modal, footer).
2.  **Diseño Visual (CSS3)**: Implementación de variables de color, Flexbox/Grid para el layout y animaciones `transition` para interactividad.
3.  **Lógica del Catálogo**: Creación de la base de datos de productos en JS y función de renderizado dinámico.
4.  **Sistema de Filtros**: Implementación de event listeners para actualizar la vista según la categoría seleccionada.
5.  **Desarrollo del Carrito**: Lógica para manejar el estado del carrito, cálculos de totales y persistencia con `localStorage`.
6.  **Integración de API de WhatsApp**: Construcción dinámica de la URL con los datos del formulario y productos del carrito.

---

## 4. Conclusión
El proyecto "ElectroHogar Ometepe" cumple satisfactoriamente con los requerimientos funcionales y estéticos propuestos. Se ha logrado una herramienta robusta, fácil de usar y optimizada para el comercio local, demostrando que el uso de tecnologías web modernas puede potenciar negocios tradicionales.

---

## 5. Despliegue
El sistema está preparado para ser desplegado en servicios de hosting estático:
1.  **Repositorio**: El código fuente debe subirse a GitHub.
2.  **GitHub Pages**:
    - Ir a `Settings` > `Pages`.
    - Seleccionar la rama `main` y la carpeta `/ (root)` o `/proyecto 1`.
    - Guardar y esperar la URL pública (ej: `https://usuario.github.io/proyecto/`).
3.  **Mantenimiento**: Para actualizar productos, se debe modificar el arreglo `products` en el archivo `app.js`.
