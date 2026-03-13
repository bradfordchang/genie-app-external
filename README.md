# Genie App External

A Databricks App that exposes an AI/BI Genie Space as a standalone web chat interface, authenticating via a service principal (M2M OAuth) so it can be shared with users outside the Databricks workspace.

## Architecture

- **Backend**: Node.js + Express (Databricks AppKit)
- **Frontend**: React + TypeScript + Tailwind CSS + Vite
- **Auth**: Service principal OAuth (M2M) — credentials supplied via env vars / Databricks Secrets
- **Data**: Genie Space `01f11cd8abd71804a6d703f3cd42cb66` (NYC Taxi Trips Explorer)

## Prerequisites

- Node.js v22+
- Databricks CLI
- Access to the `fevm-bcxyz` workspace

## Local Development

```bash
npm install
npm run dev
# Open http://localhost:8000
```

The `.env` file must contain:

```env
DATABRICKS_CONFIG_PROFILE=fevm-bcxyz
DATABRICKS_GENIE_SPACE_ID=01f11cd8abd71804a6d703f3cd42cb66
DATABRICKS_CLIENT_ID=<service-principal-application-id>
DATABRICKS_CLIENT_SECRET=<service-principal-secret>
```

## Deployment

Deploy to Databricks Apps:

```bash
databricks apps deploy genie-app-external --profile fevm-bcxyz
# or with bundles:
databricks bundle deploy --profile fevm-bcxyz
```

In production, `DATABRICKS_CLIENT_ID` and `DATABRICKS_CLIENT_SECRET` are injected from the Databricks Secrets scope `genie-app-sp` (configured in `app.yaml`).

## Service Principal Setup

The app uses SP `genie-app-external-sp` (ID `73093937973813`) with:

- `workspace-access` entitlement
- `CAN_RUN` on Genie Space `01f11cd8abd71804a6d703f3cd42cb66`
- `CAN_USE` on SQL Warehouse `3e6a9337958a2b88`

## Project Structure

```
client/          # React frontend
server/          # Express backend (server.ts)
app.yaml         # Databricks Apps config (env vars, secrets)
databricks.yml   # Bundle config
```
