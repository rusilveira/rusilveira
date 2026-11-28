# Ruan Silveira

**Industrial Instrumentation | Embedded Systems | IoT for the field**

Industrial maintenance technician specializing in instrumentation (transmitters, control valves, analyzers and control loops) and Electrical Engineering student in the final year.
I build systems that carry a measurement from the field to the screen: sensors, embedded firmware, radio links, APIs and dashboards, designed to keep working in real operating conditions.

<details>
<summary>🇧🇷 Em português</summary>

<br>

Técnico de manutenção especializado em instrumentação industrial (transmissores, válvulas de controle, analisadores e malhas de controle) e estudante de Engenharia Elétrica no último ano.
Desenvolvo sistemas que levam uma medição do campo até a tela: sensores, firmware embarcado, comunicação por rádio, APIs e painéis, projetados para continuar funcionando em condições reais de operação.

</details>

---

## Smart Beehive Monitoring System

End-to-end IoT system that monitors beehive weight, internal and external climate and battery level, from a solar-powered sensor node in the field to a web dashboard.

```mermaid
flowchart LR
    N["Sensor node<br/>ESP32, HX711, 2x DHT22"] -- "LoRa 915 MHz<br/>ACK + CRC16" --> G["Gateway<br/>ESP32 + SX1276"]
    G -- "HTTPS" --> A["REST API<br/>Node.js + PostgreSQL"]
    A --> D["Dashboard<br/>React"]
```

| Layer | Repository | Highlights |
|---|---|---|
| Sensor node | [esp32-beehive-sensor-node-lora](https://github.com/rusilveira/esp32-beehive-sensor-node-lora) | Deep sleep cycle, boot watchdog, failure counter in RTC memory, validated on battery and solar power |
| Radio protocol | [esp32-lora-reliable-link](https://github.com/rusilveira/esp32-lora-reliable-link) | Custom packet format with ACK, CRC16, sequence numbers and retransmission; SX1276 TX to RX switching issue found and fixed |
| Gateway | [esp32-beehive-lora-gateway](https://github.com/rusilveira/esp32-beehive-lora-gateway) | Validates, deduplicates and forwards readings over Wi-Fi, recovers from Wi-Fi and API failures on its own |
| API | [mms-backend](https://github.com/rusilveira/mms-backend) | Node.js, Express and PostgreSQL, deployed on Render, with simulators for testing without hardware |
| Dashboard | [mms-frontend](https://github.com/rusilveira/mms-frontend) | Status classification (normal, attention, critical), history charts, offline detection. [Live demo](https://hive-plus-dashboard.vercel.app) |

The sensor node was developed in stages: [base firmware](https://github.com/rusilveira/esp32-beehive-sensor-node-base) (sensors and calibration), [low-power version](https://github.com/rusilveira/esp32-beehive-sensor-node-deepsleep) (deep sleep) and the final [LoRa node](https://github.com/rusilveira/esp32-beehive-sensor-node-lora).

---

## Websites for research groups at Uniplac

I designed, built and maintain the institutional websites of two research groups at Uniplac (Lages, SC, Brazil). Both are edited by professors with no technical background, so the work is as much about making content safe to edit as about the code.

| Website | About | Highlights |
|---|---|---|
| [EDUTECS](https://site-grupo-pesquisa.ruanpfs.workers.dev) | Education, Technologies and Systems research group, with a project funded by FAPESC | 460+ publications imported from the researchers' Lattes CVs with a Python script; every edit validated before publishing, with an automatic alert if it fails; repository and accounts handed over to the group's own GitHub organization |
| [GPESIS](https://gpesis.ruanpfs.workers.dev) | Research group on Entrepreneurship, Sustainability, Innovation and Health | Built on the same foundation, adapted to the group's identity and content |

Shared foundation: static sites with Astro and TypeScript, validated content schemas, a visual CMS (Pages CMS) for the professors, strict security headers (Content Security Policy, no inline code), accessibility checks, self-hosted fonts and cookie-free analytics, automated deployment on Cloudflare.

Source code kept private by the research groups.

---

## Instrumentation in Practice

[instrumentation-in-practice](https://github.com/rusilveira/instrumentation-in-practice): a roadmap of small, progressive Python projects on industrial instrumentation and process control (4 to 20 mA signals, level measurement, PID, control valves), each one to be backed by verifiable references and validated results. Work in progress: phase 1 (signals and calibration) is next.

---

## Tech stack

| Area | Tools |
|---|---|
| Embedded | C/C++, ESP32, PlatformIO, Arduino framework, LoRa (SX1276, RadioLib), HX711, DHT22, deep sleep |
| Backend | Node.js, Express, PostgreSQL, REST APIs |
| Web | React, Vite, Astro, TypeScript, HTML, CSS, Pages CMS, Cloudflare |
| Field | Industrial instrumentation, transmitters, control valves, analyzers, control loops, calibration |

---

## Contact

[LinkedIn](https://www.linkedin.com/in/ruan-silveira-494110257)
