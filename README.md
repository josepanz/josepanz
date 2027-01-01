<a href="https://josepanz.github.io/portfolio/">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.png">
    <img src="assets/banner-light.png" alt="Jose Panza. Tech Lead, backend y pagos. Full stack senior y seguridad de aplicaciones.">
  </picture>
</a>

### 🌐 [Ver mi portfolio](https://josepanz.github.io/portfolio/) · 📄 [Descargar CV](https://josepanz.github.io/portfolio/Jose_Panza_CV.pdf) · 💼 [LinkedIn](https://www.linkedin.com/in/jose-panza/) · ✉️ [Escribirme](mailto:josepanza1@gmail.com)

Soy **Tech Lead en BEPSA** 🇵🇾. Dirijo equipos y diseño sistemas que procesan pagos en Paraguay: checkout y tokenización, switch transaccional, pagos QR e integraciones con Visa, Mastercard, Dinelco y Cybersource. También soy ingeniero en informática, desarrollador full stack y especialista en seguridad de aplicaciones.

> 🇬🇧 *Tech Lead in payments, senior full stack developer and AppSec specialist based in Paraguay. My [portfolio](https://josepanz.github.io/portfolio/) is available in English.*

## 🚀 Proyectos

| Proyecto | Qué es | Tecnologías |
| --- | --- | --- |
| 🛡️ **[Guardian](https://github.com/josepanz/guardian)** | Toolkit de seguridad: servidor OAuth 2.1 y OIDC, MFA, passkeys, captcha propio y firma de solicitudes | TypeScript, NestJS, Java |
| 🧩 **[Konnectere](https://github.com/konnectere)** | Plataforma de micro frontends para sistemas internos, en 11 repositorios con su propia organización | React, NestJS, Redis, Kubernetes |
| 🔧 **[TekoApp](https://github.com/tekoapp)** ([API](https://github.com/tekoapp/TekoApp-Backend), [web](https://github.com/tekoapp/TekoApp-Frontend-Web), [móvil](https://github.com/tekoapp/TekoApp-Frontend-Mobile), [backoffice](https://github.com/tekoapp/teko-backoffice-shell)) | Servicios de oficio cerca tuyo y en tiempo real | NestJS, Next.js, Flutter |
| 🎮 **[Hilo](https://github.com/josepanz/hilo)** | Juego 3D para aprender konnectere, guardian y TekoApp recorriendo su código ([jugar](https://josepanz.github.io/hilo/)) | JavaScript, three.js |
| 🌊 **[Pronostica Ysyry](https://github.com/josepanz/pronostica-ysyry-py)** | Observatorio abierto del agua en Paraguay ([ver sitio](https://josepanz.github.io/pronostica-ysyry-py/)) | TypeScript, MapLibre, Python |
| ✋ **[Jarvis Gesture HUD](https://github.com/josepanz/jarvis-gesture-hud)** | La computadora, controlada con las manos y una cámara web | Python |
| 🔐 **[HSM Thales Client](https://github.com/josepanz/hsm-thales-client)** | Criptografía de pagos, explicada con código | Java, Spring Boot |
| 🥔 **[HD Pest Detection](https://github.com/josepanz/hd-image-pest-detection-cnn-and-rf)** | Mi tesis: detección de plagas en cultivos de papa con imágenes de dron, comparando redes neuronales y Random Forest | Python, TensorFlow, scikit-learn |

## 🗺️ Cómo se conectan

```mermaid
flowchart LR
    G["🛡️ Guardian<br/>identidad y seguridad"]
    subgraph K["🧩 Konnectere"]
        direction TB
        S["Shell"] --> W["Micro frontends<br/>auth, admin, CRM, contenidos"]
        W --> B["Un backend por dominio"]
        P["Contratos y sistema de diseño"] -.-> W
    end
    T["🔧 TekoApp<br/>API, web, móvil y backoffice"]
    G -- "inicio de sesión OIDC" --> K
    G -- "acceso de colaboradores" --> T

    classDef azul fill:#c3ddec,stroke:#1a5371,color:#17303d
    classDef verde fill:#c3e1cf,stroke:#235843,color:#17303d
    classDef naranja fill:#f8cfb2,stroke:#8f3f10,color:#17303d
    class G azul
    class S,W,B,P naranja
    class T verde
    style K fill:transparent,stroke:#8f3f10
```

## 📦 Paquetes publicados

[![npm](https://img.shields.io/npm/v/@josepanz/guardian-core?label=guardian%20en%20npm&color=1a5371)](https://www.npmjs.com/package/@josepanz/guardian-core)
[![Maven Central](https://img.shields.io/maven-central/v/io.github.josepanz.guardian/guardian-core?label=guardian%20en%20Maven%20Central&color=235843)](https://central.sonatype.com/namespace/io.github.josepanz.guardian)

```bash
npm install @josepanz/guardian-core
npm install @konnectere/konnectere-ui
```

## 🧭 Trayectoria

```mermaid
flowchart LR
    A["<b>2016</b><br/>Soporte técnico<br/>Systec"] --> B["<b>2019</b><br/>Backend junior<br/>CAST"]
    B --> C["<b>2021</b><br/>Full stack junior<br/>Konecta"]
    C --> D["<b>2021</b><br/>Backend semi senior<br/>I.T. Alianza, para BEPSA"]
    D --> E["<b>2022</b><br/>Backend senior<br/>BEPSA"]
    E --> F["<b>2024</b><br/>Tech Lead<br/>BEPSA"]
    F ~~~ Z["&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"]
    %% Z deja libre el lugar de los botones de zoom de GitHub

    classDef azul fill:#c3ddec,stroke:#1a5371,color:#17303d
    classDef verde fill:#c3e1cf,stroke:#235843,color:#17303d
    classDef amarillo fill:#f5de9b,stroke:#634806,color:#17303d
    classDef naranja fill:#f8cfb2,stroke:#8f3f10,color:#17303d
    class A,B azul
    class C,D verde
    class E amarillo
    class F naranja
    style Z fill:transparent,stroke:transparent
```

## 🛠️ Con qué trabajo

- **Backend y pagos:** Java, Spring Boot, jPOS, ISO-8583, Node.js, NestJS, Prisma, PostgreSQL, DB2, Oracle
- **Frontend y móvil:** TypeScript, React, Next.js, micro frontends, Flutter
- **Seguridad:** OWASP, WAF, OAuth 2.1, OIDC, MFA, HSM; red, blue y purple team
- **Operaciones:** Docker, Kubernetes, Jenkins, GitHub Actions, ELK Stack
- **Método:** ingeniería con agentes de IA, SDD, TDD y ODD

🎸 Fuera del código, música. En el [portfolio](https://josepanz.github.io/portfolio/#life) hay una guitarra que se puede tocar.
