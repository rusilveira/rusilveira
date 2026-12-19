# Ruan Silveira

**Industrial Instrumentation | Embedded Systems | IoT for the field**

Industrial maintenance technician specializing in instrumentation (transmitters, control valves, analyzers and control loops) and Electrical Engineering student in the final year.
I build systems that carry a measurement from the field to the screen: sensors, embedded firmware, radio links, APIs and dashboards, designed to keep working in real operating conditions.

<details>
<summary>🇧🇷 Versão em português</summary>

<br>

Técnico de manutenção especializado em instrumentação industrial (transmissores, válvulas de controle, analisadores e malhas de controle) e estudante de Engenharia Elétrica no último ano.
Desenvolvo sistemas que levam uma medição do campo até a tela: sensores, firmware embarcado, comunicação por rádio, APIs e painéis, projetados para continuar funcionando em condições reais de operação.

**Sistema de monitoramento inteligente de colmeias.** Sistema IoT completo que monitora peso, clima interno e externo e bateria de colmeias, de um nó sensor movido a energia solar no campo até um painel web: nó sensor ESP32 com deep sleep ([esp32-beehive-sensor-node-lora](https://github.com/rusilveira/esp32-beehive-sensor-node-lora)), protocolo LoRa próprio com ACK, CRC16 e retransmissão ([esp32-lora-reliable-link](https://github.com/rusilveira/esp32-lora-reliable-link)), gateway LoRa para Wi-Fi ([esp32-beehive-lora-gateway](https://github.com/rusilveira/esp32-beehive-lora-gateway)), API em Node.js e PostgreSQL ([mms-backend](https://github.com/rusilveira/mms-backend)) e painel em React ([mms-frontend](https://github.com/rusilveira/mms-frontend), [demonstração](https://hive-plus-dashboard.vercel.app)).

**Sites de grupos de pesquisa da Uniplac.** Projetei, desenvolvi e mantenho os sites institucionais de dois grupos de pesquisa da Uniplac (Lages/SC), publicados no domínio da universidade: [EDUTECS](https://edutecs.uniplaclages.edu.br) (Educação, Tecnologias e Sistemas, com projeto financiado pela FAPESC) e [GPESIS](https://gpesis.uniplaclages.edu.br) (Empreendedorismo, Sustentabilidade, Inovação e Saúde). Os professores editam o conteúdo sozinhos, por um painel visual, e cada alteração é verificada antes de ir ao ar. No EDUTECS: mais de 460 publicações importadas dos currículos Lattes com um script em Python, Lighthouse de 99 a 100, cabeçalhos de segurança nota A+ e contas passadas para a organização do próprio grupo. Código mantido privado pelos grupos.

**Instrumentation in Practice.** [instrumentation-in-practice](https://github.com/rusilveira/instrumentation-in-practice): roteiro de pequenos projetos progressivos em Python sobre instrumentação industrial e controle de processos (sinais de 4 a 20 mA, medição de nível, PID, válvulas de controle), cada um com referências verificáveis e resultados validados. Em andamento.

**Contato:** [LinkedIn](https://www.linkedin.com/in/ruan-silveira-494110257)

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

I designed, built and maintain the institutional websites of two research groups at Uniplac (Lages, SC, Brazil), both published on the university's own domain. Both are edited by professors with no technical background, so the work is as much about making content safe to edit as about the code.

| Website | About | Highlights |
|---|---|---|
| [EDUTECS](https://edutecs.uniplaclages.edu.br) | Education, Technologies and Systems research group, with a project funded by FAPESC | 460+ publications imported from the researchers' Lattes CVs with a Python script; every edit validated before publishing, with an automatic alert if it fails; Lighthouse 99 to 100 and A+ security headers; repository and accounts handed over to the group's own GitHub organization |
| [GPESIS](https://gpesis.uniplaclages.edu.br) | Research group on Entrepreneurship, Sustainability, Innovation and Health | Built on the same foundation, adapted to the group's identity and content |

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
