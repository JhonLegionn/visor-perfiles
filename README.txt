# Visor de Perfiles de Usuario - Ionic

Este proyecto es una aplicación básica creada con **Ionic** utilizando la plantilla de Tabs. El objetivo es demostrar la instalación, ejecución y funcionamiento básico de una app Ionic. 

## Requisitos previos

- [Node.js](https://nodejs.org/) instalado (recomendado versión LTS)
- [npm](https://www.npmjs.com/) (se instala junto con Node.js)
- [Git](https://git-scm.com/) (opcional, para clonar el repositorio)

## Instalación del proyecto

1. **Clona el repositorio:**
   ```bash
   git clone https://github.com/Jhonlegionn/visor-perfiles.git
   cd visor-perfiles
   ```

2. **Instala las dependencias:**
   ```bash
   npm install
   ```

## Ejecución del proyecto

### Ejecutar en navegador

1. En la terminal, ejecuta:
   ```bash
   ionic serve
   ```
2. Se abrirá la app automáticamente en tu navegador en la dirección:
   ```
   http://localhost:8100/
   ```

### Ejecutar en dispositivo/emulador Android

1. Añade la plataforma Android:
   ```bash
   ionic capacitor add android
   ```
2. Sincroniza el proyecto:
   ```bash
   ionic capacitor sync
   ```
3. Abre el proyecto en Android Studio:
   ```bash
   ionic capacitor open android
   ```
4. Desde Android Studio, ejecuta el proyecto en un emulador o dispositivo físico conectado.

## Estructura del proyecto

- `src/app/`: Contiene la lógica y las vistas (Tabs).
- `src/assets/`: Archivos estáticos.
- `src/environments/`: Configuración de entornos.

## Personalización

Puedes modificar el contenido de las pestañas en los archivos dentro de `src/app/tab1`, `tab2`, `tab3`, etc.

## Preguntas frecuentes

- **¿Qué puerto utiliza la app?**  
  Por defecto, Ionic utiliza el puerto `8100` para el servidor local.

- **¿Cómo cambio el puerto?**  
  Ejecuta:  
  ```
  ionic serve --port=8080
  ```

---

¡Listo! Ahora puedes instalar y correr el proyecto para cumplir con la actividad.