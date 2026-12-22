# Reel: 10 proyectos de ciberseguridad con IA

- **Fuente:** https://www.instagram.com/reels/Dg7_govp0lU/
- **Autor de la publicación:** @aangelicaroque
- **Fecha de revisión:** 2026-12-21
- **Método:** lectura del reel en el navegador con sesión existente del usuario. Los 10 proyectos se leyeron de las tarjetas del video. Los N° 2, 5, 8, 9 y 10 se vieron completos; los demás se leyeron con la misma fuente, pero su detalle es inferido desde el título y las herramientas.
- **Estado:** análisis de relevancia. No es una afirmación de seguridad, por lo que no se verifica con la skill SEG.

## Proyectos

| N° | Proyecto | Herramientas | Certeza de lectura |
|---|---|---|---|
| 1 | Analista SOC con IA | Wazuh, Claude API, Python | Baja |
| 2 | Honeypot analizado con IA | Cowrie, Docker, Claude API | Alta |
| 3 | Red Team de un LLM | Garak, Promptfoo, Ollama | Baja |
| 4 | Threat Hunting en español | Splunk o ELK, MCP, Claude | Baja |
| 5 | Detector de anomalías | Zeek, Python, scikit-learn | Alta |
| 6 | Pipeline antiphishing | n8n, VirusTotal, Claude API | Baja |
| 7 | Ingeniería inversa con IA | Ghidra, Claude, Crackmes | Baja |
| 8 | Generador de reglas Sigma | MITRE ATT&CK, Sigma, Claude | Alta |
| 9 | Auditor de código con IA | Semgrep, Gitleaks, Claude Code, GitHub Actions | Alta |
| 10 | Firewall para agentes de IA | LLM Guard, Presidio, Python | Alta |

## Ranking por necesidad real

Criterio: desarrollador de sistemas, con interés en auditar apps hechas con IA, sin acceso a infraestructura de la organización, y con proyectos personales en mente. Certeza del ranking: Media.

1. **N° 9, Auditor de código con IA.** Usa CI y análisis estático, lo que ya se conoce. Aplica a proyectos personales sin infraestructura especial.
2. **N° 10, Firewall para agentes de IA.** Integración en Python, útil para cualquier app con IA que se construya o audite.
3. **N° 3, Red Team de un LLM.** Prueba apps con IA contra inyección de prompts. Corre en local con Ollama.
4. **N° 5, Detector de anomalías.** Machine learning sobre logs. Requiere Zeek y datos de tráfico.
5. **N° 8, Generador de reglas Sigma.** Depende de un SIEM al que no se tiene acceso.
6. **N° 6, Pipeline antiphishing.** Automatización de bajo impacto para el perfil.
7. **N° 1, Analista SOC con IA.** Requiere Wazuh y acceso a alertas de la organización.
8. **N° 4, Threat hunting en español.** Requiere acceso a logs que no está permitido.
9. **N° 2, Honeypot con IA.** Requiere infraestructura señuelo que la organización debe proveer.
10. **N° 7, Ingeniería inversa con IA.** Disciplina distinta, con baja relación con el trabajo actual.

Los N° 1, 2, 4 y 9 dependen de infraestructura o accesos que hoy no están disponibles. Los N° 3, 9 y 10 se pueden correr en el equipo propio.

## Pendientes

- Decidir cuál proyecto se toma primero. Recomendación: N° 9, contrastado con el quality gate de SonarQube ya implementado en el trabajo.
- Confirmar licencias de Semgrep y Gitleaks, que no se verificaron.
