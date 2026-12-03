# AI Tools

## Claude

```sh
npm install -g @anthropic-ai/claude-code
# or
mise use -g claude@latest
```

Plugins:
```
/plugin marketplace add albertnahas/claude-core-values
/plugin install claude-core-values@claude-core-values
```

## OpenCode

```sh
mise use -g opencode@latest
```

## Gemini
```sh
# As of 2025-07-28 does not work
# npm install @google/gemini-cli gemini
# Instead, run:
npx @google/gemini-cli gemini
```

## Ollama

```sh
curl -fsSL https://ollama.com/install.sh | sh
```

Model library: https://ollama.com/library

More info on how to manage it: https://www.theregister.com/2024/03/17/ai_pc_local_llm/

## Open WebUI

```sh
docker run -d --network=host -v open-webui:/app/backend/data -e OLLAMA_BASE_URL=http://127.0.0.1:11434 --name open-webui --restart always ghcr.io/open-webui/open-webui:main
```

## Skills

* Matt Pocock (aihero.dev)
    ```sh
    mise exec node@lts npm:skills@latest -- skills add mattpocock/skills
    ```
* Arc42
    ```sh
    mise exec node@lts npm:skills@latest -- skills add MSiccDev/arc42-toolkit
    ```