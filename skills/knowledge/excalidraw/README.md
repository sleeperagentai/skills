# excalidraw

Writes hand-drawn style diagrams as `.excalidraw` JSON files: flowcharts, architecture sketches, sequence diagrams and concept maps. Reach for it when you want a diagram you can open and keep editing at excalidraw.com, with no account or rendering library.

## Example prompts

- "Make an Excalidraw flowchart of our password reset flow: request, check the email is registered, create a token, email the link, check the token, set the new password. Include the two failure branches."
- "Sketch the architecture of our data pipeline in Excalidraw: S3 landing bucket, Airflow, dbt, Snowflake and the Looker dashboards, with a background zone per layer."
- "Draw a dark-mode Excalidraw sequence diagram of the OAuth login between the browser, our API and Google, and save it to `~/diagrams/oauth.excalidraw`."

## Example output

![Hand-drawn flowchart titled Password Reset Flow: request reset, an "Email registered?" decision, create a one-time token, email the reset link, user opens link, a "Token valid?" decision, set new password, password updated, with two "no" branches](readme-media/password-reset-flow.png)

Output of the first prompt above, captured from a real run of the skill. The generated `password-reset.excalidraw` file was opened at excalidraw.com and screenshotted.

The file itself is plain JSON in the standard Excalidraw envelope:

```json
{
  "type": "excalidraw",
  "version": 2,
  "source": "hermes-agent",
  "elements": [
    { "type": "rectangle", "id": "r1", "x": 330, "y": 100, "width": 220, "height": 70,
      "backgroundColor": "#a5d8ff", "fillStyle": "solid", "roundness": { "type": 3 },
      "boundElements": [{ "id": "t_r1", "type": "text" }, { "id": "a1", "type": "arrow" }] },
    { "type": "text", "id": "t_r1", "text": "Request reset", "fontSize": 18, "fontFamily": 1,
      "containerId": "r1", "textAlign": "center", "verticalAlign": "middle" }
  ],
  "appState": { "viewBackgroundColor": "#ffffff" }
}
```

*Trimmed excerpt of the generated file.*
