# LGC · Architecture and Engineering

**English** · [Español](README.es.md)

**Native Android app developed in Italy and published on Google Play.**

[Google Play](https://play.google.com/store/apps/details?id=com.aplicacion.lgc) · [LinkedIn](https://www.linkedin.com/in/sergio-jim%C3%A9nez-galv%C3%A1n-69177920b/)

While living in Italy, I worked with LGC, an architecture and engineering firm, to adapt its website into a native Android application. I organized the content for mobile devices, developed the application, and managed its release on Google Play. I have continued to maintain it since launch.

The application allows prospective clients to explore the firm's services, browse projects, and contact the team directly from their mobile devices.

## Key features

- Native Android application built with Java and XML.
- Architecture and engineering project galleries.
- Interactive OpenStreetMap with 17 location markers.
- Multilingual support for seven languages.
- Automatic language detection and manual language selection.
- YouTube video integration.
- Direct phone and email contact.
- Published and maintained on Google Play.

## App demo

<p align="center">
  <img src="screenshots/demo.gif" width="280" alt="LGC Android app demonstration">
</p>

## Screenshots

| Home | Architecture | Engineering |
| :---: | :---: | :---: |
| <img src="screenshots/inicio.png" width="230" alt="Home screen with a photo carousel and six areas of work"> | <img src="screenshots/arquitectura.png" width="230" alt="Architecture project gallery"> | <img src="screenshots/ingenieria.png" width="230" alt="Engineering specialties"> |

| Portfolio | Team | Contact |
| :---: | :---: | :---: |
| <img src="screenshots/portafolio.png" width="230" alt="Project cards with YouTube videos"> | <img src="screenshots/equipo.png" width="230" alt="LGC team profiles"> | <img src="screenshots/contacto.png" width="230" alt="Interactive map of LGC locations"> |

## From website to mobile

LGC's website covers disciplines ranging from interior design to industrial installations. I organized the home screen around six areas of work and grouped the team, portfolio, and contact information in a separate navigation menu.

In **Engineering**, users can tap a photo to read about a specialty, then close the description without losing their position in the grid.

In **Architecture**, photo galleries take center stage, allowing visitors to explore the firm's projects visually.

## Technical implementation

| Area | Implementation |
| --- | --- |
| UI and navigation | I built the screens in Java and XML with Material Components. I used Jetpack Navigation to manage fragments and preserve the user's scroll position when navigating back. |
| Images and video | I used RecyclerView and Glide to display project cards. Each card includes a thumbnail and opens the corresponding project video on YouTube. |
| Maps and contact | I integrated OpenStreetMap through osmdroid with 17 location markers and a full-screen interactive map. I added shortcuts to the phone dialer and email application. |
| Localization | I organized Android resources for Spanish, Italian, English, French, German, Portuguese, and Chinese. The application follows the device language by default and remembers manual language selections. |
| Release and maintenance | I built and signed the Android App Bundle, managed the release through Google Play Console, and updated the application to target Android 16 (API 36). |

## Tech stack

![Java](https://img.shields.io/badge/Java-ED8B00?style=flat&logo=openjdk&logoColor=white)
![Android](https://img.shields.io/badge/Android-3DDC84?style=flat&logo=android&logoColor=white)
![XML](https://img.shields.io/badge/XML-005FAD?style=flat)
![Material Design](https://img.shields.io/badge/Material_Design-757575?style=flat&logo=materialdesign&logoColor=white)
![Android Studio](https://img.shields.io/badge/Android_Studio-3DDC84?style=flat&logo=androidstudio&logoColor=white)
![OpenStreetMap](https://img.shields.io/badge/OpenStreetMap-7EBC6F?style=flat&logo=openstreetmap&logoColor=white)
![Glide](https://img.shields.io/badge/Glide-4285F4?style=flat)
![Google Play](https://img.shields.io/badge/Google_Play-Published-34A853?style=flat&logo=googleplay&logoColor=white)

---

This repository serves as a technical showcase of my work on the LGC Android application. The application source code is not included.
