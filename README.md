# Almacenar Textos en LocalStorage

Aplicación web sencilla para escribir mensajes, guardarlos en el navegador y administrarlos desde una lista. El proyecto utiliza JavaScript para actualizar la interfaz y la API `localStorage` para conservar los mensajes al recargar la página.

Forma parte de los ejercicios prácticos del curso **JavaScript Moderno: Guía Definitiva Construye +10 Proyectos**.

## Demo

[Ver el proyecto en GitHub Pages](https://cristhianychr.github.io/localstorage-textos-js/)

## Vista previa

![Vista previa de Almacenar Textos en LocalStorage](./img/preview.png)

## Funcionalidades

- Escribir un mensaje en el área de texto y agregarlo a la lista.
- Mostrar un mensaje de error si se intenta agregar el campo vacío.
- Mostrar los mensajes agregados en la sección **Mis Tweets**.
- Eliminar un mensaje individual mediante el control `X`.
- Guardar automáticamente la lista en `localStorage`.
- Recuperar los mensajes guardados cuando se carga la página.
- Limpiar el formulario después de agregar un mensaje.

> Aunque la interfaz los llama “Tweets”, son mensajes de ejemplo almacenados localmente. No se publican en X/Twitter ni se envían a ningún servicio externo.

## Tecnologías utilizadas

- **HTML5** para la estructura del formulario y la lista.
- **CSS** para los estilos personalizados.
- **Skeleton CSS** para la cuadrícula y los componentes de diseño.
- **Normalize.css** para normalizar estilos entre navegadores.
- **JavaScript** para las validaciones, los eventos y la manipulación del DOM.
- **Web Storage API (`localStorage`)** para conservar los mensajes en el navegador.
- **JSON** para convertir los datos entre objetos JavaScript y cadenas de texto.
- **Git y GitHub Pages** para el control de versiones y la publicación.

## Conceptos de JavaScript practicados

- Selección de elementos con `querySelector`.
- Manejo de eventos con `addEventListener`.
- Prevención del envío tradicional del formulario mediante `preventDefault()`.
- Validación básica del contenido del área de texto.
- Creación de objetos con identificadores generados mediante `Date.now()`.
- Uso del operador spread (`...`) para agregar un elemento a un arreglo.
- Recorrido de arreglos con `forEach()`.
- Filtrado de arreglos con `filter()` para eliminar un mensaje.
- Creación de elementos HTML con `createElement()`.
- Inserción de texto y elementos en el DOM.
- Eliminación dinámica de nodos.
- Mensajes temporales de error mediante `setTimeout()`.
- Persistencia con `localStorage.getItem()` y `localStorage.setItem()`.
- Serialización y recuperación de datos con `JSON.stringify()` y `JSON.parse()`.

## ¿Cómo funciona el almacenamiento?

Los mensajes se mantienen en un arreglo de JavaScript llamado `tweets`. Cada mensaje se representa mediante un objeto con un identificador y el texto escrito. Cuando cambia la lista, la aplicación la serializa como JSON y la guarda en la clave `tweets` de `localStorage`. Al cargar la página, recupera esa información para reconstruir la lista.

Los datos permanecen en el navegador y en el origen donde se abrió la aplicación. No se sincronizan entre dispositivos ni se guardan en una base de datos remota.

## Estructura del proyecto

```text
localstorage-textos-js/
├── css/
│   ├── custom.css
│   ├── normalize.css
│   └── skeleton.css
├── img/
│   └── preview.png
├── js/
│   └── app.js
├── assets/
├── index.html
├── .gitignore
└── README.md
```

## Ejecutar localmente

No se requiere instalar dependencias para ejecutar el proyecto.

1. Clona el repositorio:

   ```bash
   git clone https://github.com/cristhianychr/localstorage-textos-js.git
   ```

2. Entra en la carpeta:

   ```bash
   cd localstorage-textos-js
   ```

3. Abre `index.html` en el navegador. También puedes abrir la carpeta en Visual Studio Code y utilizar una extensión como Live Server.

## Alcance y consideraciones

- Los mensajes se guardan únicamente en el almacenamiento local del navegador.
- Si se borran los datos del sitio en el navegador, los mensajes guardados pueden perderse.
- La validación actual comprueba si el campo está exactamente vacío; un texto compuesto solo por espacios no se considera vacío.
- El proyecto es un ejercicio de práctica y no incluye autenticación, base de datos ni conexión con redes sociales.

## Curso

Proyecto realizado como parte del curso **JavaScript Moderno: Guía Definitiva Construye +10 Proyectos**, con fines de aprendizaje y práctica de JavaScript.

## Autor

**Cristhian Chanamé**  
Estudiante de Ingeniería de Software.