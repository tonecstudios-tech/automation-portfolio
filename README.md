# DeJohn Pippins — Automation & AI Integration Portfolio

I'm a technology builder at ToneCraft Studios in the Kansas City metro, seeking junior roles in workflow automation, AI integration, and software implementation.

## n8n Video Preview Automation

[View the example n8n workflow](workflows/video-preview.json)

This workflow shows how to collect preview inputs in n8n, send them to an API as JSON, and surface the result for review.

```mermaid
flowchart LR
  A["Manual trigger"] --> B["Set preview inputs"] --> C["Call preview API"] --> D["Review output"]
```

**Try it** · Import the JSON into n8n and substitute a compatible test endpoint for the example URL. The workflow sends a POST request with a sample filename and preview options. Inspect the **Result** node after a manual run.

## Vybe Out

A Kansas City events app. My work focused on event discovery and onboarding flows.

## Drop That

A file-sharing app. My work focused on deploying the app and testing the upload-to-download experience.

## Autumn AI

A job search project. My work focused on helping people find listings and organize their search.

## Contact

[contact@thetonec.com](mailto:contact@thetonec.com)
