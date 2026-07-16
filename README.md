# WhatsApp KI-Agent (n8n Workflow)

n8n-Workflow für einen KI-Agenten in WhatsApp: Text- und Sprachnachrichten werden erkannt, Audio wird transkribiert, ein AI Agent mit Gesprächsspeicher beantwortet die Anfrage und schickt die Antwort zurück per WhatsApp.

## Inhalt

- `Whatsapp_Agent (1).json` – n8n-Workflow-Export, importierbar in n8n
- `Automation_workflow_with_AI_agent_202607161259.jpeg` – Übersicht des Workflows
- `Screenshot 2026-07-16 130128.png` – Screenshot
- `Dein WhatsApp auf Steroiden_ Warum KI-Agenten die Kommunikation revolutionieren.pdf` – Begleitartikel

## Übersicht

![Workflow-Übersicht](Automation_workflow_with_AI_agent_202607161259.jpeg)

## Screenshots

![Screenshot 1](Screenshot%202026-07-16%20130128.png)

## Setup

1. `Whatsapp_Agent (1).json` in n8n importieren
2. Credentials verknüpfen: WhatsApp Business API, OpenAI API
3. Workflow aktivieren

## Verwendete Nodes

- WhatsApp Trigger/Node
- Switch (Text/Audio-Erkennung)
- OpenAI (Transkription + Chat Model)
- AI Agent mit Window Buffer Memory
