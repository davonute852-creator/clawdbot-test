# Moltbot Render Deployment

Moltbot deployment on Render with NVIDIA API.

## Configuration

- **Build Command**: `curl -fsSL https://molt.bot/install.sh | bash`
- **Start Command**: `clawdbot gateway run --bind 0.0.0.0 --port $PORT`

## Environment Variables

Required environment variables:
- `OPENAI_API_KEY` - NVIDIA API Key
- `OPENAI_BASE_URL` - `https://integrate.api.nvidia.com/v1`
- `NODE_ENV` - `production`

## Deployment

This service is automatically deployed on Render when code is pushed to the main branch.
