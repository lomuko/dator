---
ref: home
description: "David Tortajada, Senior Java Developer especializado en e-commerce (Intershop, Spring Boot). Web personal, experiencia y proyecto solar DIY."
layout: single
title: "David Tortajada, Senior Java Developer"
excerpt: "E-commerce con Intershop · Spring Boot · Home Assistant y energía solar DIY"
permalink: /

header:
  overlay_color: "#000"
  overlay_filter: "0.5"
  overlay_image: /assets/images/header.jpg
---

## 👋 Hola, soy David

Bienvenido a mi espacio personal. Soy un ingeniero de software que cree en la **simplicidad**, la **mantenibilidad** y el **aprendizaje continuo**.

**Senior Java Developer especializado en e-commerce**, con más de 15 años de experiencia construyendo y manteniendo plataformas para empresas internacionales.

Trabajo principalmente con **Java, Spring y soluciones e-commerce como Intershop**, ayudando a equipos a escalar sistemas complejos y mejorar su rendimiento. Actualmente estoy enfocado en modernizar mi stack tecnológico hacia **Java 17/21** y **Spring Boot 3**.

---

## 🚀 Qué hago

- Desarrollo backend con **Java / Spring**
- Integración de sistemas y APIs
- Plataformas e-commerce a gran escala
- Optimización de rendimiento y arquitectura
- Trabajo en entornos internacionales

---

## 💼 Experiencia destacada

Durante mi carrera he trabajado en proyectos de alto impacto:

- Evolución y mantenimiento de plataformas para grandes retailers europeos.
- Migraciones técnicas de versiones core en entornos críticos.
- Integración de servicios externos, búsqueda avanzada (Solr) y APIs.
- Mejora de rendimiento y estabilidad en aplicaciones con alto tráfico.

👉 [Ver experiencia completa →](/experience/)

---

## 🧠 Tecnologías

**Backend**

- Java
- Spring / Spring Boot
- REST APIs

**E-commerce**

- Intershop

**Otros**

- Git / CI-CD
- SQL (Oracle, MSSQL)
- Arquitectura de software

---

## 🧩 Lo último que he publicado

Aprendizaje, pruebas técnicas y experiencias reales: energía solar, domótica con Home Assistant y programación.

<div class="entries-list">
  {% for post in site.posts limit: 4 %}
    {% include archive-single.html type="list" %}
  {% endfor %}
</div>

👉 [Ver todos los artículos →](/blog/)

### ☀️ Serie Solar Home

Cómo he montado mi porche solar de 5,28 kWp con baterías LiFePO₄ DIY en Cantabria, capítulo a capítulo, con [datos reales de producción](/solar-data/).

<div class="entries-list">
  {% assign capitulos = site.home-lab | where_exp: "d", "d.url != '/home-lab/'" | sort: "date" | reverse %}
  {% for post in capitulos limit: 3 %}
    {% include archive-single.html type="list" %}
  {% endfor %}
</div>

👉 [Ver la serie completa →](/home-lab/)

---

## 📬 Contacto

Si quieres trabajar conmigo o simplemente conectar:

- [GitHub](https://github.com/lomuko)
- [LinkedIn](https://www.linkedin.com/in/davidtor)
- [Envíame un email](mailto:mail@davidtor.es)

---
