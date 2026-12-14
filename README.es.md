# LGC · Arquitectura e Ingeniería

[English](README.md) · **Español**

**Aplicación nativa para Android desarrollada en Italia y publicada en Google Play.**

[Google Play](https://play.google.com/store/apps/details?id=com.aplicacion.lgc) · [LinkedIn](https://www.linkedin.com/in/sergio-jim%C3%A9nez-galv%C3%A1n-69177920b/)

Durante mi estancia en Italia, colaboré con LGC, una empresa de arquitectura e ingeniería, para adaptar su página web a una aplicación nativa para Android. Organicé el contenido para dispositivos móviles, desarrollé la aplicación y gestioné su publicación en Google Play. Desde su lanzamiento, he continuado realizando su mantenimiento.

La aplicación permite a los clientes potenciales explorar los servicios de la empresa, consultar sus proyectos y contactar directamente con el equipo desde sus dispositivos móviles.

## Funcionalidades principales

- Aplicación nativa para Android desarrollada con Java y XML.
- Galerías de proyectos de arquitectura e ingeniería.
- Mapa interactivo de OpenStreetMap con 17 marcadores de ubicación.
- Compatibilidad con siete idiomas.
- Detección automática del idioma y selección manual.
- Integración de vídeos de YouTube.
- Contacto directo mediante teléfono y correo electrónico.
- Publicación y mantenimiento en Google Play.

## Demostración de la aplicación

<p align="center">
  <img src="screenshots/demo.gif" width="280" alt="Demostración de la aplicación Android de LGC">
</p>

## Capturas de pantalla

| Inicio | Arquitectura | Ingeniería |
| :---: | :---: | :---: |
| <img src="screenshots/inicio.png" width="230" alt="Pantalla de inicio con carrusel de imágenes y seis áreas de trabajo"> | <img src="screenshots/arquitectura.png" width="230" alt="Galería de proyectos de arquitectura"> | <img src="screenshots/ingenieria.png" width="230" alt="Especialidades de ingeniería"> |

| Portafolio | Equipo | Contacto |
| :---: | :---: | :---: |
| <img src="screenshots/portafolio.png" width="230" alt="Tarjetas de proyectos con vídeos de YouTube"> | <img src="screenshots/equipo.png" width="230" alt="Perfiles del equipo de LGC"> | <img src="screenshots/contacto.png" width="230" alt="Mapa interactivo con las ubicaciones de LGC"> |

## De la web a la aplicación móvil

La página web de LGC abarca disciplinas que van desde el diseño de interiores hasta las instalaciones industriales. Organicé la pantalla de inicio en seis áreas de trabajo y agrupé el equipo, el portafolio y la información de contacto en un menú de navegación independiente.

En **Ingeniería**, los usuarios pueden pulsar sobre una imagen para consultar la información de cada especialidad y cerrar la descripción sin perder su posición en la cuadrícula.

En **Arquitectura**, las galerías de imágenes tienen un papel protagonista, permitiendo a los usuarios explorar visualmente los proyectos de la empresa.

## Implementación técnica

| Área | Implementación |
| --- | --- |
| Interfaz y navegación | Desarrollé las pantallas utilizando Java y XML con Material Components. Utilicé Jetpack Navigation para gestionar los fragmentos y conservar la posición de desplazamiento del usuario al regresar a una pantalla anterior. |
| Imágenes y vídeo | Utilicé RecyclerView y Glide para mostrar las tarjetas de proyectos. Cada tarjeta incluye una miniatura y permite acceder al vídeo correspondiente del proyecto en YouTube. |
| Mapas y contacto | Integré OpenStreetMap mediante osmdroid, con 17 marcadores de ubicación y un mapa interactivo a pantalla completa. Añadí accesos directos a las aplicaciones de teléfono y correo electrónico. |
| Internacionalización | Organicé los recursos de Android para español, italiano, inglés, francés, alemán, portugués y chino. La aplicación utiliza el idioma del dispositivo por defecto y recuerda las preferencias de idioma seleccionadas manualmente. |
| Publicación y mantenimiento | Generé y firmé el Android App Bundle, gestioné su publicación mediante Google Play Console y actualicé la aplicación para establecer Android 16 (API 36) como versión objetivo. |

## Tecnologías utilizadas

![Java](https://img.shields.io/badge/Java-ED8B00?style=flat&logo=openjdk&logoColor=white)
![Android](https://img.shields.io/badge/Android-3DDC84?style=flat&logo=android&logoColor=white)
![XML](https://img.shields.io/badge/XML-005FAD?style=flat)
![Material Design](https://img.shields.io/badge/Material_Design-757575?style=flat&logo=materialdesign&logoColor=white)
![Android Studio](https://img.shields.io/badge/Android_Studio-3DDC84?style=flat&logo=androidstudio&logoColor=white)
![OpenStreetMap](https://img.shields.io/badge/OpenStreetMap-7EBC6F?style=flat&logo=openstreetmap&logoColor=white)
![Glide](https://img.shields.io/badge/Glide-4285F4?style=flat)
![Google Play](https://img.shields.io/badge/Google_Play-Published-34A853?style=flat&logo=googleplay&logoColor=white)

---

Este repositorio sirve como presentación técnica de mi trabajo en la aplicación Android de LGC. El código fuente de la aplicación no está incluido.
