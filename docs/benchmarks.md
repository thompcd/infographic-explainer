# Tiiny image model benchmarks

Five image models, three prompts each, on one Tiiny AI Pocket Lab, 2026-12-09.

**Recommendation: `black-forest-labs/flux-3-image-klein`** (the skill's default). It spelled every label correctly, as Qwen-Image did, in well under half the time and NPU share.

## Summary

| Model | Whiteboard | Infographic | Diagram | Text | NPU |
|---|---|---|---|---|---|
| `black-forest-labs/flux-3-image-klein` (default) | 149 s | 144 s | 87 s | All correct | 22% |
| `black-forest-labs/FLUX.2-klein-4B` | 44 s | 39 s | 17 s | Garbled and missing labels | 19% |
| `krea/Krea-2-Turbo` | 127 s | 126 s | 95 s | All correct | 36% |
| `Qwen/Qwen-Image-2.1` | 375 s | 374 s | 192 s | All correct | 52% |
| `Tongyi-MAI/Z-Image-Turbo` | 118 s | 98 s | 55 s | Misspelled in all three | 32% |

No model drew the web diagram's connections exactly right (Krea also drew the whiteboard's arrows differently from the prompt). Check arrows on anything you share.

## How to read these

- **One image per model per prompt**, with no seed control. Treat this as a first look, not a statistical ranking.
- **Time** is the wall-clock time of the request. No text model was loaded during the runs.
- **Sizes:** FLUX.2 and FLUX 3 ran at 1536x1024, 1024x1536 and 1024x1024. Krea and Z-Image reject the two larger sizes (over their 5760-token limit), so they ran at 1440x960 and 960x1440. Qwen-Image was run at those smaller sizes too, after a 1536x1024 request returned nothing in 15 minutes.
- **Builds:** the Krea and Z-Image copies tested had an update pending in TiinyOS, so newer builds may behave differently (TiinyOS lists them at 24% and 23% NPU).
- **Images** are AI-generated, and shown here resized to at most 1200 px as JPEG.

## Whiteboard: how DNS works

Prompt: [`prompts/whiteboard-dns.txt`](prompts/whiteboard-dns.txt)

### FLUX 3 Image Klein (1536x1024, 149 s)

All text correct, arrows join the four steps in order.

<img src="benchmarks/flux3-image-klein-whiteboard-dns.jpg" width="600" alt="FLUX 3 Klein whiteboard">

### FLUX.2 klein 4B (1536x1024, 44 s)

Title correct. "BROWSER", "ROOT SERVER" and "IP ADDRESS" are garbled.

<img src="benchmarks/flux2-klein-4b-whiteboard-dns.jpg" width="600" alt="FLUX.2 klein whiteboard">

### Krea 2 Turbo (1440x960, 127 s)

All text correct. Arrows point down into each box instead of linking the steps.

<img src="benchmarks/krea-2-turbo-whiteboard-dns.jpg" width="600" alt="Krea 2 Turbo whiteboard">

### Qwen-Image 2.1 (1440x960, 375 s)

All text correct, arrows join the four steps in order.

<img src="benchmarks/qwen-image-2.1-whiteboard-dns.jpg" width="600" alt="Qwen-Image 2.1 whiteboard">

### Z-Image Turbo (1440x960, 118 s)

"DIS" in the title, and three of the four labels wrong. Extra arrows.

<img src="benchmarks/z-image-turbo-whiteboard-dns.jpg" width="600" alt="Z-Image Turbo whiteboard">

## Infographic: machine learning

Prompt: [`prompts/infographic-ml.txt`](prompts/infographic-ml.txt)

| FLUX 3 Image Klein<br>1024x1536, 144 s | FLUX.2 klein 4B<br>1024x1536, 39 s | Krea 2 Turbo<br>960x1440, 126 s |
|---|---|---|
| <img src="benchmarks/flux3-image-klein-infographic-ml.jpg" width="260" alt="FLUX 3 Klein infographic"> | <img src="benchmarks/flux2-klein-4b-infographic-ml.jpg" width="260" alt="FLUX.2 klein infographic"> | <img src="benchmarks/krea-2-turbo-infographic-ml.jpg" width="260" alt="Krea 2 Turbo infographic"> |
| All correct | "LEARHING", "CLEEN", two labels missing | All correct |

| Qwen-Image 2.1<br>960x1440, 374 s | Z-Image Turbo<br>960x1440, 98 s |
|---|---|
| <img src="benchmarks/qwen-image-2.1-infographic-ml.jpg" width="260" alt="Qwen-Image 2.1 infographic"> | <img src="benchmarks/z-image-turbo-infographic-ml.jpg" width="260" alt="Z-Image Turbo infographic"> |
| All correct | "LEGARIIWN", "EVALUATE" appears twice |

## Diagram: a web request

Prompt: [`prompts/diagram-web.txt`](prompts/diagram-web.txt). It asks for client → load balancer → two apps, with both apps pointing down to one database.

### FLUX 3 Image Klein (1024x1024, 87 s)

All text correct. A stray line joins the two apps, and App 1 has no arrow to the database.

<img src="benchmarks/flux3-image-klein-diagram-web.jpg" width="450" alt="FLUX 3 Klein diagram">

### FLUX.2 klein 4B (1024x1024, 17 s)

"APP 2" and the "DATABASE" label are missing, and the arrows are wrong.

<img src="benchmarks/flux2-klein-4b-diagram-web.jpg" width="450" alt="FLUX.2 klein diagram">

### Krea 2 Turbo (1024x1024, 95 s)

All text correct. Several connections are wrong.

<img src="benchmarks/krea-2-turbo-diagram-web.jpg" width="450" alt="Krea 2 Turbo diagram">

### Qwen-Image 2.1 (1024x1024, 192 s)

All text correct. App 1 points to App 2 instead of the database.

<img src="benchmarks/qwen-image-2.1-diagram-web.jpg" width="450" alt="Qwen-Image 2.1 diagram">

### Z-Image Turbo (1024x1024, 55 s)

"QUQUEST", "LOSD" and "BATABAGE".

<img src="benchmarks/z-image-turbo-diagram-web.jpg" width="450" alt="Z-Image Turbo diagram">

## Run it yourself

Load an image model in TiinyOS, then:

```bash
jq -n --rawfile prompt docs/prompts/diagram-web.txt \
  --arg model black-forest-labs/flux-3-image-klein \
  '{model: $model, prompt: $prompt, size: "1024x1024", response_format: "b64_json"}' |
  curl -sS --max-time 1800 "${TIINY_BASE_URL:-http://openai.api.tiiny/v1}/images/generations" \
    -H "Authorization: Bearer $TIINY_API_KEY" -H "Content-Type: application/json" --data-binary @- |
  jq -j '.data[0].b64_json' | base64 --decode > diagram.png
```
