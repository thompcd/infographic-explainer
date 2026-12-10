# Infographic Explainer

An agent skill that turns any topic, document or Mermaid diagram into an infographic, whiteboard sketch, slide, diagram, mind map or UI mockup, **generated on your own [Tiiny AI Pocket Lab](https://tiiny.ai)**. It gives Claude Code free image generation: no image API and no per-image fee.

Your agent does the thinking (analysing the content and writing the image prompt); the Tiiny draws it. The image is made on your device, but your agent still reads your content under its own provider's terms, and its usual costs apply.

<img src="docs/benchmarks/flux3-image-klein-whiteboard-dns.jpg" width="640" alt="How DNS works, generated on a Tiiny with FLUX 3 Image Klein">

*Generated on a Pocket Lab with FLUX 3 Image Klein.*

## Quick start

### 1. Set up the Tiiny

1. In TiinyOS, download and load `black-forest-labs/flux-3-image-klein`
2. Copy your key from Settings → API Key and set it:

```bash
export TIINY_API_KEY="..."
# Only if you don't use the Tiiny PC Service:
export TIINY_BASE_URL="http://<device-ip>/v1"
```

### 2. Install `curl` and `jq`

```bash
brew install jq            # macOS
sudo apt-get install jq    # Ubuntu/Debian
winget install jqlang.jq   # Windows (use Git Bash)
```

### 3. Install the skill

**Claude Code**, as a plugin:

```text
/plugin marketplace add thompcd/infographic-explainer
/plugin install infographic-explainer@infographic-explainer
```

**Other agents** that read [Agent Skills](https://agentskills.io) (Codex, OpenCode, Cursor and others):

```bash
npx skills add thompcd/infographic-explainer
```

**By hand:** copy the [`skills/infographic-explainer`](skills/infographic-explainer) folder into your agent's skills directory (for example `~/.claude/skills/` or `~/.agents/skills/`), or run `make install`, `make agents-install` or `make openclaw-install`.

Only Claude Code has been tested so far; the `npx skills` route and other agents have not. Whatever the agent, it needs a shell and must allow a command to run for several minutes.

### 4. Ask for a picture

```text
/infographic-explainer How DNS resolution works
/infographic-explainer --style infographic The foundations of machine learning
/infographic-explainer --style diagram --from mermaid-file docs/architecture.mmd
```

Or just ask your agent to "make an infographic about …".

## Choosing a model

The default is `black-forest-labs/flux-3-image-klein`. Override it per request, or for every request:

```text
/infographic-explainer --model black-forest-labs/FLUX.2-klein-4B A mountain at sunrise
```

```bash
export TIINY_IMAGE_MODEL="krea/Krea-2-Turbo"
```

Order of precedence: `--model`, then `TIINY_IMAGE_MODEL`, then the default. The model must be loaded on the Tiiny. See [switching models](docs/switching-models.md) for loading, unloading and the NPU budget.

## Benchmarks

Seconds per image for three test prompts on one Pocket Lab. [**Every image, prompt and note is in docs/benchmarks.md.**](docs/benchmarks.md)

| Model | Whiteboard | Infographic | Diagram | Text | NPU |
|---|---|---|---|---|---|
| `black-forest-labs/flux-3-image-klein` (default) | 149 | 144 | 87 | All correct | 22% |
| `black-forest-labs/FLUX.2-klein-4B` | 44 | 39 | 17 | Garbled and missing labels | 19% |
| `krea/Krea-2-Turbo` | 127 | 126 | 95 | All correct | 36% |
| `Qwen/Qwen-Image-2.1` | 375 | 374 | 192 | All correct | 52% |
| `Tongyi-MAI/Z-Image-Turbo` | 118 | 98 | 55 | Misspelled in all three | 32% |

One run each, so read it as a first look. Krea, Z-Image and Qwen-Image run at 1440x960 or 960x1440 in place of the 1536 sizes.

## Options

| Option | Values | Default |
|---|---|---|
| `--style` | `whiteboard`, `infographic`, `presentation`, `diagram`, `mindmap`, `mindmap-structured`, `mockup` | `whiteboard` |
| `--model` | any image model loaded on your Tiiny | `black-forest-labs/flux-3-image-klein` |
| `--draw-level` | `sketch`, `normal`, `polished` | `normal` |
| `--complexity` | `simple`, `moderate`, `detailed` | `moderate` |
| `--device` | `mobile`, `desktop`, `tablet` (mockups) | `mobile` |
| `--size` | `1024x1024`, `1536x1024`, `1024x1536` | by style |
| `--mode` | `single`, `multi-frame` | `single` |
| `--from` | `mermaid`, `mermaid-file PATH` | none |
| `--output` | directory | `./` |
| `--prefix` | filename prefix | `infographic-explainer` |
| `--backend` | `tiiny`, `openai`, `gemini` | `tiiny` |

## What to expect

- **Keep it short.** Local image models do best with a title and up to six short labels. The skill writes its prompts that way and puts the detail in a text summary next to the image.
- **Check the arrows.** Even the best models here draw some connections wrong. When a diagram has to be exact, use a tool that renders real text and lines, such as Mermaid.
- **It takes a while.** About 1.5 to 2.5 minutes per image with the default model, and the Tiiny handles one request per model at a time.
- **Model licences differ.** FLUX 3 Image Klein is under the FLUX Kommunity License, which has conditions on commercial use. Read your model's licence.

## Cloud backends (optional)

OpenAI (`gpt-image-1.5`) and Google Gemini still work, if you ask with `--backend openai` or `--backend gemini`, or if no `TIINY_API_KEY` is set. Set `OPENAI_API_KEY` or `GEMINI_API_KEY`. These send your content to that provider and may cost money. See [examples from the original project](docs/cloud-examples.md).

## Version history

| Version | Date | Changes |
|---|---|---|
| 2.0.0 | 2026-12-10 | Renamed to infographic-explainer. Tiiny is the primary backend, with `--model`, benchmarks, Agent Skills layout and a Claude Code plugin |
| 1.3.0 | 2026-04-02 | Mockup style with device frames |
| 1.2.0 | 2026-04-02 | Gemini backend |
| 1.1.0 | 2026-04-01 | Mermaid conversion |
| 1.0.0 | 2026-04-01 | Initial release |

## Credits

Based on [visual-explainer-skill](https://github.com/ericblue/visual-explainer-skill) by [Eric Blue](https://about.ericblue.com), who wrote the style templates, Mermaid handling and the original skill. The Tiiny integration and benchmarks were added here.

This project is not affiliated with Tiiny AI.

## License

MIT. See [LICENSE](LICENSE).
