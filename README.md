# Natalia Blanco Díaz — Portfolio Aesthetic

Portfolio personal desarrollado con **Astro**, **HTML5**, **CSS3**, **Tailwind CSS** y **Alpine.js**, planteado como una ventana de escritorio interactiva con estética *cute & aesthetic* para presentar el perfil profesional en roles de **Full-Stack Developer**, **Data & IA** y desarrollo de aplicaciones.

## Perfil y enfoque

- **Doble Graduada en DAM y DAW** con base en los dos primeros cursos de **Ingeniería Informática (UCLM)**.
- Experiencia práctica en **Data & IA** en **Inetum** (procesos ETL con Pentaho Data Integration, consultas SQL en Oracle 12c y MySQL, y soporte en automatización y reporting con Jenkins y Power BI), desarrollo móvil **Android** en **IES Julio Verne** y entornos logísticos automatizados (**Laboratorios Indas / Joma Sport**).
- Perfil híbrido orientado a crear productos digitales útiles y claros, combinando arquitectura limpia, bases de datos y una identidad visual cuidada.

## Qué constituye el proyecto y qué ha sido necesario para realizarlo

El portfolio está construido en Astro con un diseño adaptativo de ventana tipo escritorio y estado interactivo gestionado en cliente:

- **Estructura y marcado (HTML5 en `src/pages/index.astro`):**
  - Documento en español (`lang="es"`) con cabecera superior que permite volver a la guía de bienvenida, menú desplegable en dispositivos móviles y una ventana principal (`<main>`) con barra superior estilo Mac, barra lateral de **Lugares** y área de contenido con desplazamiento interno limpio.
  - Diseño *responsive* y escalable para adaptarse tanto a pantallas grandes (como `2650×1440`) como a portátiles de `13,6"` y móviles, manteniendo un tamaño de ventana uniforme entre carpetas y secciones.
- **Estilos y diseño visual (CSS3 + Tailwind CSS):**
  - Hoja de estilos global en `src/styles/global.css` con clases y componentes estéticos de la interfaz (`.aesthetic-sparkle`, `.cute-window`, `.cute-window-bar`, `.cute-card` y `.cute-pill`) y paleta pastel (rosa chicle, lavanda pastel, crema nube, melocotón suave y tinta ciruela).
  - Utilidades de diseño *responsive* (`grid`, `flex`, `sm:`, `md:`, `lg:`, `2xl:`), bordes marcados, sombras sólidas y píldoras temáticas.
- **Iconografía y recursos visuales:**
  - Iconografía mediante SVG inline en la barra lateral de **Lugares**, emojis temáticos y recursos estáticos en `public/` (como `/folder-cute.jpg`).
- **Interactividad y lógica cliente (Alpine.js):**
  - **Alpine.js** (cargado mediante CDN con `defer`) con directivas `x-data`, `x-show`, `x-cloak`, `x-transition`, `@click` y `:class` para alternar entre la **Guía de bienvenida**, los **Lugares** (`Desktop`, `Documents`, `Pictures`, `Downloads`), las 5 carpetas de `Desktop` y las 3 fases de **Proyectos**.
- **Recursos estáticos y configuración del entorno:**
  - Carpeta `public/` con el currículum descargable (`NataliaBlanco_CV.pdf`) y el icono de carpeta (`/folder-cute.jpg`), además de las futuras imágenes de proyectos cuando se incorporen.
  - Configuración del proyecto en `package.json`, `astro.config.mjs`, `tsconfig.json` y `.gitignore`.

## Secciones y carpetas del portfolio

- **Guía de bienvenida (`guia-bienvenida.txt`):** Vista inicial de bienvenida con instrucciones para navegar por **Desktop** y volver a la portada desde el botón superior izquierdo.
- **Lugares (barra lateral izquierda y menú móvil):**
  - **Desktop:** Escritorio con 5 carpetas interactivas (`Sobre mí`, `Trayectoria`, `Capacidades`, `Certificaciones` y `Proyectos`).
  - **Documents:** Acceso directo para descargar `NataliaBlanco_CV.pdf`, resumen del perfil y atajos a **Sobre mí** y **Trayectoria**.
  - **Pictures:** Muestra de la paleta cromática del portfolio y tarjetas visuales de los casos de proyecto con enlace directo a su detalle en **Proyectos**.
  - **Downloads:** Descarga rápida de `NataliaBlanco_CV.pdf`, enlaces externos a **LinkedIn** (`linkedin.com/in/nblancodiaz`) y **GitHub** (`github.com/Nataliabd26`), y accesos directos a las carpetas de **Desktop**.
- **Carpetas dentro de Desktop:**
  - **Sobre mí:** Presentación del perfil, datos personales de contacto (Novés, Toledo; teléfono y correo electrónico) y enlaces a **LinkedIn** y **GitHub**.
  - **Trayectoria:** Filas comparativas entre **Experiencia Profesional** (**Técnica en Data & IA** en Inetum, **Desarrolladora Android** en IES Julio Verne y **Operadora de Logística** en Laboratorios Indas / Joma Sport) y **Educación Académica** (**Técnico Superior en DAW**, **Técnico Superior en DAM** y **Grado en Ingeniería Informática — 1º y 2º** en la UCLM).
  - **Capacidades:** Bloques agrupados en **Lenguajes de Programación**, **Desarrollo Web / Frontend**, **Bases de Datos & Almacenamiento**, **Herramientas & Tecnologías** (incluyendo Pentaho PDI, Power BI, Android Studio, Blender y Figma), **DevOps & Cloud**, **Desarrollo Móvil & Multimedia** y **Otras herramientas** (autenticación y autorización en SSOO, Windows, Linux y macOS).
  - **Certificaciones:** Listado de certificaciones y formación destacada (Fundamentos de Python I & II de Cisco Academy, Quantum Programming Foundations de QANSWER, Aptis de inglés del British Council, Programa de Inteligencia Artificial e Impresión 3D y Competencias Digitales de la Cámara de Comercio, y Español nativo).
  - **Proyectos (*Del Software Móvil a la Automatización Cognitiva*):** Selector interactivo por fases con descripción, *stack* tecnológico y bloque lateral de flujo/arquitectura:
    - **Fase 01 — AutoZen Móvil (DAM):** *Plataforma de Gestión de Alquiler de Vehículos* en Android nativo con arquitectura MVVM, control por roles (Cliente, Asesor Operativo, Gestor de Filial y Administrador General), validaciones locales vía `Java Calendar`, Android Studio, Java/Kotlin, PHP, MySQL (`InnoDB Engine`), Volley API y Glide.
    - **Fase 02 — AutoZen Web + IA (DAW):** *Reingeniería Web Ecoeficiente y Automatizada* como SPA con Vanilla JavaScript (ES6+), PHP orientado a objetos con PDO, MySQL (`InnoDB Engine`), Tailwind CSS, lógica reactiva en interfaz (como el bloqueo de Bizum por encima de 1.000 € o contratos en modo solo lectura), interceptores de imágenes y chatbot asíncrono con la **API de Gemini**.
    - **Fase 03 — Equilibrio (Full-Stack):** *Equilibrio: Planificador Sincrónico de Productividad y Bienestar* con **Node.js**, **Express**, operaciones CRUD asíncronas con `Fetch API` y persistencia atómica en archivo JSON (`fs/promises`), junto con el *roadmap* hacia **MongoDB** y autenticación con **JWT**.

## Stack del proyecto

- **Framework:** Astro
- **Marcado y estilos:** HTML5, CSS3 y Tailwind CSS
- **Interactividad en cliente:** Alpine.js
- **Recursos estáticos:** Archivos en `public/` (`NataliaBlanco_CV.pdf`, `/folder-cute.jpg`, etc.)

## Ejecución en local

```bash
# Instalar dependencias
npm install

# Iniciar servidor de desarrollo
npm run dev

# Compilar para producción
npm run build

# Previsualizar la compilación de producción
npm run preview