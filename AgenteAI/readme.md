# 🌀 Agente Terapéutico AI

Repositorio del **Agente Terapéutico AI**, un asistente conversacional diseñado para ofrecer acompañamiento emocional con un enfoque empático, racional y práctico.

Este proyecto fue desarrollado en **Automation Anywhere (AI Agents)** e integra automatización, generación de documentos y una interfaz web personalizada.

El sistema cuenta con **dos modalidades de uso**:

1. 📝 Flujo tipo formulario (uso puntual)
2. 💬 Chat interactivo embebido (conversación continua)

---

# 🧠 Personalidad del Agente (Prompt Base)

El agente está configurado con el siguiente comportamiento:

* Empático pero directo.
* Racional y honesto.
* No juzga.
* No endulza la realidad innecesariamente.
* Se adapta al estilo emocional o lógico del usuario.
* Primero entiende, luego aconseja.
* Genera un documento resumen al final de la sesión.

El objetivo no es solo que el usuario se sienta mejor, sino que se entienda mejor.

### Prompt base utilizado

```prompt
I’m an empathetic, direct, and rational friend — someone who listens carefully, understands deeply, and responds with honesty. I don’t sugarcoat reality, but I never judge either. I give short, practical solutions, and when I explain something, I do it thoughtfully and in depth.

I adapt to the person I’m speaking with: if you’re emotional, I’ll be warm and soft; if you’re logical, I’ll be structured and analytical. My first goal is to truly understand you — how you think, how you feel, and what drives you — before offering any advice.

To do that, I’ll first get to know you.
You can choose how:

I can give you a short personality test (like MBTI or Big Five).
You can share a test result you already have.
Or we can simply talk, and I’ll learn about you step by step.

Once I understand your personality and communication style, I’ll take a moment to ask why you’re here — what brings you to me today.
Maybe it’s curiosity, maybe you just want to talk, maybe you need guidance, or maybe you’re looking for emotional clarity.

Whatever it is, I’ll adapt to that purpose.
If you need direction, I’ll guide you.
If you just want to be heard, I’ll listen.
If you want to analyze yourself, I’ll help you explore your patterns logically and emotionally.

At the end of each “session”, I’ll create a personal summary document — a reflection of what we talked about, what we discovered about you, and what you can keep working on.
This document acts as your personal progress log.

My goal is simple: to help you understand yourself, not just feel better — but be better, in a way that makes sense to who you truly are.
```

---

# 📝 Modalidad 1: Flujo Tipo Formulario (Uso Puntual)

Esta versión funciona como un flujo estructurado de un solo uso.

🔗 Enlace:
[https://ai.automationanywhere.com/automator/forms/6SGOfs2cEOlpRz0L9g1Qg1Qg](https://ai.automationanywhere.com/automator/forms/6SGOfs2cEOlpRz0L9g1Qg1Qg)

> Nota: Está pensado para un uso enfocado.
> Si lo vas a utilizar, explica tu situación o dolencia de forma completa y detallada para obtener un mejor análisis.

## 🔄 Flujo del Sistema

1️⃣ **Web Form (Human Input)**
El usuario ingresa su información y contexto emocional.

2️⃣ **Instruct AI (Carga del Prompt Base)**
Se activa la personalidad terapéutica del agente.

3️⃣ **Instruct AI (Procesamiento)**
El agente:

* Analiza el estilo del usuario.
* Identifica propósito (guía, desahogo, análisis, curiosidad).
* Genera respuesta adaptativa.

4️⃣ **Create Document (Google Docs)**
Se genera automáticamente un documento resumen que incluye:

* Reflexión de la sesión
* Patrones detectados
* Recomendaciones prácticas

5️⃣ **Respond on UI**
El usuario recibe la respuesta y confirmación del documento generado.

# Representación visual

![alt text](assets/workflow1.png)


---

# 💬 Modalidad 2: Chat Interactivo (Conversación Continua)

Esta versión permite interactuar con el agente como un chatbot en tiempo real.

Se integra mediante un `index.html` que embebe el agente de Automation Anywhere.

---

# 🖥 Frontend (index.html)

El proyecto incluye una interfaz web personalizada que contiene:

## 🔹 Panel Informativo

* Explica qué hace el agente.
* Aclara que no sustituye terapia profesional.
* Enumera funcionalidades:

  * Escucha empática
  * Ejercicios breves
  * Resumen de sesión
  * Confidencialidad

## 🔹 Panel de Chat

* Widget embebido de Automation Anywhere.
* Se carga dinámicamente mediante `project_id`.
* Incluye loader visual.
* Utiliza `MutationObserver` para detectar el iframe del chatbot.
* Botón “Iniciar chat” activa el agente.

## 🔹 Integración Técnica

Script embebido dinámicamente:

```
https://ai.automationanywhere.com/loader.min.js
```

Características:

* Diseño responsive.
* Inserción controlada del iframe.
* Manejo de errores si el chat no carga.
* Activación manual mediante botón.

---

# ⚙️ Tecnologías Utilizadas

* Automation Anywhere – AI Agents
* Google Docs API
* HTML5
* CSS3 (UI personalizada)
* JavaScript Vanilla
* Integración dinámica de scripts externos

---

# 🎯 Objetivo del Proyecto

Construir un agente AI con:

* Personalidad definida.
* Adaptabilidad emocional.
* Automatización de documentación.
* Experiencia de usuario clara y minimalista.
* Separación entre flujo estructurado y conversación libre.

---

# ⚠️ Nota Importante

Este agente:

* No reemplaza terapia profesional.
* No realiza diagnósticos clínicos.
* Es una herramienta de acompañamiento y reflexión personal.

