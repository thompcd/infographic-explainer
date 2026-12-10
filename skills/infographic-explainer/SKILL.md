---
name: infographic-explainer
description: Generate infographics and other visual explanations (whiteboard, presentation, diagram, mindmap, mockup) from any content, using image generation on a local Tiiny AI Pocket Lab (OpenAI and Gemini optional). Use when the user wants to visualize, explain visually, create an infographic, draw a mind map, make a whiteboard sketch, or generate a UI wireframe/mockup of a topic.
argument-hint: "[--style whiteboard|infographic|presentation|diagram|mindmap|mindmap-structured|mockup] [--model ID] [--draw-level sketch|normal|polished] [--device mobile|desktop|tablet] [--complexity simple|moderate|detailed] <content>"
allowed-tools: Bash Read Write Glob Grep
license: MIT
compatibility: Needs a shell with curl, jq and base64, plus a Tiiny AI Pocket Lab with an image model loaded (or an OpenAI or Gemini API key).
---

Generate a visual explanation (whiteboard, infographic, presentation, diagram, mindmap, or mockup) from content. Images are generated on the user's Tiiny AI Pocket Lab by default; OpenAI and Gemini are optional alternatives.

## Usage

Examples use the `/infographic-explainer` slash-command form. In agents without slash commands, the same flags and content can be given in a normal request.

- `/infographic-explainer Explain how DNS resolution works` — whiteboard style (default)
- `/infographic-explainer --style infographic How machine learning models are trained`
- `/infographic-explainer --style presentation The software development lifecycle`
- `/infographic-explainer --style diagram --complexity detailed Kubernetes pod networking`
- `/infographic-explainer --style mindmap The principles of object-oriented programming` — colorful radial mindmap
- `/infographic-explainer --style mindmap-structured Project management methodologies` — clean, data-oriented XMind-style
- `/infographic-explainer --style mockup A mobile app login screen with email, password, and social login` — polished UI wireframe
- `/infographic-explainer --style mockup --device desktop An admin dashboard with sidebar navigation and data tables` — desktop wireframe
- `/infographic-explainer --style mockup --draw-level sketch A settings page with toggles and dropdowns` — hand-drawn wireframe
- `/infographic-explainer --draw-level sketch How the internet works` — rougher hand-drawn feel
- `/infographic-explainer --draw-level polished --style whiteboard React component lifecycle`
- `/infographic-explainer --style infographic --from mermaid` — convert a Mermaid diagram into a polished infographic
- `/infographic-explainer --style whiteboard --from mermaid-file docs/architecture.mmd` — read a .mmd file and convert it
- `/infographic-explainer --model black-forest-labs/FLUX.2-klein-4B A mountain at sunrise` — use a different Tiiny image model
- `/infographic-explainer --backend gemini How the water cycle works` — use Gemini/Nano Banana 2 instead of the Tiiny

## Arguments

The arguments are the text the user gave when invoking the skill (in Claude Code, `$ARGUMENTS`). If the user asked in plain language instead, infer the flags from the request. Parse by these rules:

### Flags (all optional)

| Flag | Default | Description |
|------|---------|-------------|
| `--style S` | `whiteboard` | Visual style: `whiteboard`, `infographic`, `presentation`, `diagram`, `mindmap`, `mindmap-structured`, `mockup` |
| `--device D` | `mobile` | Device frame for mockup style: `mobile` (phone), `desktop` (browser window), `tablet` (iPad-style). Only used with `--style mockup`. |
| `--draw-level L` | `normal` | How hand-drawn vs polished: `sketch` (rough/playful), `normal` (balanced), `polished` (clean/professional) |
| `--complexity C` | `moderate` | Content density: `simple` (3-4 concepts), `moderate` (5-7 concepts), `detailed` (8-12 concepts) |
| `--size WxH` | style-dependent | Image dimensions (passed to generate-images). Defaults: whiteboard=`1536x1024`, infographic=`1024x1536`, presentation=`1536x1024`, diagram=`1024x1024`, mindmap=`1536x1024`, mindmap-structured=`1536x1024`, mockup=`1024x1536` (mobile/tablet) or `1536x1024` (desktop) |
| `--output DIR` | `./` | Output directory |
| `--prefix NAME` | `infographic-explainer` | Filename prefix |
| `--mode M` | `single` | `single` (one image) or `multi-frame` (series of images building up the concept) |
| `--from F` | (none) | Input source: `mermaid` (inline Mermaid in content or clipboard), `mermaid-file PATH` (read from a .mmd/.md file) |
| `--model ID` | `black-forest-labs/flux-3-image-klein` | Tiiny image model. Overrides `TIINY_IMAGE_MODEL`. Tiiny only. |
| `--backend B` | `tiiny` | `tiiny`, `openai` (gpt-image-1.5) or `gemini` (Nano Banana 2). Cloud backends are used only if asked for, or if no Tiiny key is set. |

### Everything else is the content

After extracting flags, join the remaining text as the content to visualize.

## Steps

### Step 1: Validate prerequisites and detect backend

- If no content is provided, ask the user what they want to visualize and stop
- Check that `jq` is available

**Backend detection** (in priority order):

1. If `--backend tiiny` or `--model` is specified, use Tiiny. Require `TIINY_API_KEY`. (`--model` with a cloud `--backend` is a mistake: say so and stop.)
2. If `--backend openai` is specified, use OpenAI. Require `OPENAI_API_KEY`.
3. If `--backend gemini` is specified, use Gemini. Require `GEMINI_API_KEY`.
4. If `--backend` is NOT specified, auto-detect:
   - If `TIINY_API_KEY` is set, use Tiiny (the primary backend, so it wins over cloud keys)
   - Otherwise, if only `OPENAI_API_KEY` is set, use OpenAI
   - If only `GEMINI_API_KEY` is set, use Gemini
   - If BOTH are set, use OpenAI (default)
   - If NONE is set, stop with setup instructions:
     ```
     No image generation API key found. Set one of:
       export TIINY_API_KEY="..."        # TiinyOS -> Settings -> API Key
       export OPENAI_API_KEY="sk-..."    # from platform.openai.com
       export GEMINI_API_KEY="AIza..."   # from aistudio.google.com/apikey
     ```

**Report the selected backend** immediately after detection:
```
Backend: Tiiny black-forest-labs/flux-3-image-klein (auto-detected — TIINY_API_KEY is set)
```
or
```
Backend: OpenAI gpt-image-1.5 (auto-detected — OPENAI_API_KEY is set)
```
or
```
Backend: Gemini Nano Banana 2 (auto-detected — only GEMINI_API_KEY is set)
```
or if explicitly set:
```
Backend: Gemini Nano Banana 2 (--backend gemini)
```

### Step 1b: Detect and parse Mermaid input

If `--from mermaid` or `--from mermaid-file PATH` is specified, OR if the content contains Mermaid syntax (lines starting with `graph`, `flowchart`, `sequenceDiagram`, `classDiagram`, `stateDiagram`, `erDiagram`, `gantt`, `pie`, `mindmap`, `timeline`, or fenced in a ` ```mermaid ` block), treat the input as a Mermaid diagram and parse it.

**How to parse Mermaid input:**

If `--from mermaid-file PATH` is specified, read the file at PATH first.

If `--from mermaid` is specified without a file path, the content itself IS the Mermaid code (it may also appear inline in the content argument, or the user may have pasted it in a previous message — check the conversation context).

Parse the Mermaid syntax to extract the following structured data:

1. **Diagram Type**: What kind of Mermaid diagram is it? Map to the best visual style:

   | Mermaid Type | Suggested Style (if user didn't specify) |
   |---|---|
   | `flowchart` / `graph` | diagram or whiteboard |
   | `sequenceDiagram` | diagram or whiteboard |
   | `classDiagram` | diagram |
   | `stateDiagram` | diagram or whiteboard |
   | `erDiagram` | diagram |
   | `gantt` | infographic |
   | `pie` | infographic or presentation |
   | `mindmap` | mindmap or mindmap-structured |
   | `timeline` | infographic or whiteboard |

   If the user explicitly specified a `--style`, always use their choice — ANY Mermaid diagram type can be rendered in ANY visual style. The table above is only for auto-selection when no style is given.

2. **Nodes/Entities**: Extract every node with its:
   - ID (internal reference)
   - Display label (the human-readable text)
   - Shape hint (if the Mermaid syntax specifies one — e.g., `[rect]`, `(round)`, `{diamond}`, `[(cylinder)]`, `((circle))`)

3. **Connections/Edges**: Extract every connection with:
   - Source node → Target node
   - Arrow style (solid `-->`, dotted `-..->`, thick `==>`, bidirectional `<-->`)
   - Edge label (text on the arrow, if any)

4. **Subgraphs/Groups**: Extract any `subgraph` blocks as logical groupings with their title and contained nodes.

5. **Participants/Actors** (sequence diagrams): Extract participant names, aliases, and message flow.

6. **Attributes/Fields** (class/ER diagrams): Extract class names, methods, fields, relationships, cardinality.

7. **Timeline/Gantt data**: Extract dates, milestones, sections, task names, durations.

8. **Title**: If a `title` directive exists, use it. Otherwise, infer a title from the diagram content.

**CRITICAL**: Mermaid input gives you EXACT structure — use it. Every node becomes a labeled visual element. Every edge becomes an arrow or connection. Every subgraph becomes a visual grouping/container. This is MORE precise than free-text input, so the resulting prompts should be MORE detailed, not less.

After parsing, proceed to Step 2 using the extracted structure as the input for analysis. The Mermaid data pre-fills much of the analysis:
- Nodes → Sub-Topics
- Edges → Relationships (with exact labels)
- Subgraphs → Layout groupings
- You still need to add: Visual Metaphors, Color Coding, and style-specific decorative elements

### Step 2: Analyze the content

Before generating any image, you MUST deeply analyze the input content to extract structure. This is the most critical step — the quality of the visual depends entirely on this analysis.

Perform the following analysis and write it out explicitly:

1. **Core Concept**: What is the single main idea?
2. **Key Sub-Topics**: List 3-12 sub-topics depending on complexity setting
3. **Relationships**: How do sub-topics connect? (hierarchy, sequence, cause-effect, comparison, part-whole)
4. **Visual Metaphors**: What real-world objects or metaphors could represent each concept? (e.g., "security" → shield, "data flow" → pipeline/river, "scaling" → mountains/ladder)
5. **Layout Strategy**: How should sections be arranged spatially? (radial from center, left-to-right flow, top-to-bottom hierarchy, grid, timeline)
6. **Color Coding**: Assign a color theme to each major section for visual grouping

### Step 3: Construct the image generation prompt

Build the prompt from the style-specific templates below. How long it should be depends on the backend.

**Writing for the Tiiny (the default):** the local models are much smaller than the cloud ones. Use the style templates below for layout and look, but condense the result:
- 150-300 words, with the most important things first (layout, title, section labels)
- At most 6 sections, each with a 1-3 word label and one icon
- Put every word that should appear in the image in quotes, and ask for no other text
- No hex color codes or font names (they can show up as text in the image); name colors in plain words
- Skip body text, bullet lists and annotations; they come out garbled. Put the detail in the text companion (Step 6) instead
- Treat `--complexity detailed` as `moderate` and tell the user

**Writing for OpenAI or Gemini:** fill the template out in full, typically 400-800 words, with every visual element explicitly described.

**Rules for both** (for the Tiiny, within the limits above):
- Describe the EXACT layout with spatial positions (top-left, center, bottom-right, etc.)
- Specify EVERY icon, illustration, and decorative element
- Include exact text/labels that should appear in the image
- Describe colors using specific names (not just "colorful")
- Specify typography style (bold headers, handwritten labels, etc.)
- Describe connections between elements (arrows, dotted lines, flowing curves)
- Include background details and textures
- Specify the overall composition and visual flow (where the eye should travel)

---

## Style Templates

Read [references/styles.md](references/styles.md) and use the section for the chosen style. It holds one template each for `whiteboard`, `infographic`, `presentation`, `mindmap`, `mindmap-structured`, `diagram` and `mockup`.

---

## Step 4: Handle multi-frame mode

If `--mode multi-frame` is specified:

1. Break the content into 3-5 progressive frames that build up the concept
2. Frame 1: Introduction — show the core concept and title
3. Frame 2-N-1: Progressive elaboration — add sections one at a time
4. Frame N: Complete picture with all elements and a summary
5. Generate each frame as a separate image, maintaining consistent style/layout
6. Each prompt should reference "this is frame X of Y in a series" for consistency

## Step 5: Generate the image(s)

Determine the appropriate image size based on style (unless overridden):
- `whiteboard`: `1536x1024` (landscape)
- `infographic`: `1024x1536` (portrait)
- `presentation`: `1536x1024` (landscape)
- `diagram`: `1024x1024` (square)
- `mindmap`: `1536x1024` (landscape)
- `mindmap-structured`: `1536x1024` (landscape)
- `mockup`: `1024x1536` (portrait) for mobile/tablet, `1536x1024` (landscape) for desktop

**Report before generating:**
```
Generating with: <Backend Name> (<size>)
```

### If backend is Tiiny (local):

The Tiiny AI Pocket Lab serves an OpenAI-compatible images API. The base URL is `$TIINY_BASE_URL`, default `http://openai.api.tiiny/v1`. The model is the first of these that is set:

1. `--model ID`
2. `$TIINY_IMAGE_MODEL`
3. `black-forest-labs/flux-3-image-klein` (default)

**Give the command below at least 10 minutes** before your shell tool times it out (in Claude Code, set the Bash `timeout` to 600000; many agents default to 2 minutes). Tell the user the expected wait before starting.

1. Write the constructed prompt to a text file with your file-writing tool, not with `echo` (this avoids shell quoting problems).

2. Call the API and save the image. Set `PROMPT_FILE`, `SIZE`, `OUT` and `MODEL_FLAG` (the `--model` value, or empty), then run this as one command:

```bash
PROMPT_FILE="<prompt file>"; SIZE="<size>"; OUT="<output_dir>/<prefix>-<n>.png"
MODEL_FLAG="<--model value, or empty>"
BASE="${TIINY_BASE_URL:-http://openai.api.tiiny/v1}"
MODEL="${MODEL_FLAG:-${TIINY_IMAGE_MODEL:-black-forest-labs/flux-3-image-klein}}"
echo "Model: $MODEL"
# Some models cannot do about 1.5 megapixels, so use the same shapes slightly smaller
case "$MODEL:$SIZE" in
  krea/*:1536x1024|Tongyi-MAI/*:1536x1024|Qwen/Qwen-Image*:1536x1024) SIZE=1440x960 ;;
  krea/*:1024x1536|Tongyi-MAI/*:1024x1536|Qwen/Qwen-Image*:1024x1536) SIZE=960x1440 ;;
esac
RESPONSE="$(mktemp)"
jq -n --rawfile prompt "$PROMPT_FILE" \
      --arg model "$MODEL" \
      --arg size "$SIZE" \
      '{model: $model, prompt: $prompt, size: $size, response_format: "b64_json"}' |
  curl -sS --max-time 1800 -X POST "$BASE/images/generations" \
    -H "Authorization: Bearer $TIINY_API_KEY" \
    -H "Content-Type: application/json" \
    --data-binary @- -o "$RESPONSE"
if jq -e '.data[0].b64_json' "$RESPONSE" > /dev/null 2>&1; then
  mkdir -p "$(dirname "$OUT")"
  jq -j '.data[0].b64_json' "$RESPONSE" | base64 --decode > "$OUT" && echo "Saved $OUT"
else
  echo "Tiiny error:"; head -c 500 "$RESPONSE"; echo
fi
rm -f "$RESPONSE"
```

`jq -j` matters: on Windows, `jq -r` ends lines with CRLF, which breaks `base64 --decode`.

**Tiiny errors:**
- `model_not_found` or "No suitable model is currently running": the image model is not loaded. Ask the user to load it in TiinyOS. Never load or unload models yourself. `curl -s -H "Authorization: Bearer $TIINY_API_KEY" "$BASE/models" | jq -r '.data[].id'` lists what is loaded.
- 401: check `TIINY_API_KEY` (TiinyOS → Settings → API Key).
- Connection failure: check the device is on. Without the Tiiny PC Service, set `TIINY_BASE_URL=http://<device-ip>/v1`.
- Do not fall back to a cloud backend without asking: the user may be using the Tiiny to keep content local.

**Choosing a model:** keep the default unless the user asks otherwise. From testing on one Pocket Lab:

| Model | Time per image | Text |
|---|---|---|
| `black-forest-labs/flux-3-image-klein` (default) | 1.5-2.5 min | Accurate |
| `black-forest-labs/FLUX.2-klein-4B` | under 1 min | Garbled; only for images without labels |
| `krea/Krea-2-Turbo` | 1.5-2 min | Accurate |
| `Qwen/Qwen-Image-2.1` | 3-6 min | Accurate; run the command in the background |
| `Tongyi-MAI/Z-Image-Turbo` | 1-2 min | Misspells |

All models can draw arrows in the wrong places.

After generating, open the image (if you can view images) and check the title, every label, and that no box or arrow is missing or wrong. If something is off, simplify the prompt (fewer boxes, shorter labels) and retry once. If it is still wrong, tell the user exactly what is wrong; never describe the image as showing something it does not. If you cannot view images, say it is unchecked.

### If backend is OpenAI (gpt-image-1.5):

1. Call the OpenAI API:

```bash
curl -s -X POST "https://api.openai.com/v1/images/generations" \
  -H "Authorization: Bearer $OPENAI_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "gpt-image-1.5",
    "prompt": "<the constructed prompt>",
    "size": "<size>",
    "quality": "high",
    "output_format": "png"
  }'
```

2. Decode and save:
```bash
echo '<response>' | jq -r '.data[0].b64_json' | base64 --decode > <output_dir>/<prefix>-<n>.png
```

### If backend is Gemini (Nano Banana 2):

1. Call the Gemini API:

```bash
curl -s -X POST "https://generativelanguage.googleapis.com/v1beta/models/gemini-2.0-flash-preview-image-generation:generateContent?key=$GEMINI_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "contents": [
      {
        "parts": [
          {"text": "<the constructed prompt>"}
        ]
      }
    ],
    "generationConfig": {
      "responseModalities": ["TEXT", "IMAGE"]
    }
  }'
```

2. Extract and save the image. The response contains image data in `candidates[0].content.parts`. Find the part where `inlineData` exists:
```bash
echo '<response>' | jq -r '.candidates[0].content.parts[] | select(.inlineData) | .inlineData.data' | base64 --decode > <output_dir>/<prefix>-<n>.png
```

3. Note: Gemini returns the image MIME type in `.inlineData.mimeType` (usually `image/png`). Use the appropriate file extension.

### Size handling differences:

- **Tiiny**: Pass the size as `size`. Check the saved file's real dimensions and report them if they differ.
- **OpenAI**: Supports exactly `1024x1024`, `1536x1024`, `1024x1536`. Pass the size directly.
- **Gemini**: Does not accept a size parameter in the same way. Include the desired dimensions in the prompt text itself (e.g., "Create a 1536x1024 landscape image..."). The model will approximate the requested dimensions.

### Quality:

- Always aim for highest quality. Tiiny has no quality setting.
- OpenAI: set `"quality": "high"`.
- Gemini: quality is controlled by the model tier and prompt detail. The detailed prompts this skill generates are already optimized for high quality output.

## Step 6: Generate structured text companion

After generating the image, also output a structured text summary in this format:

```
## Infographic Explainer: [Title]

**Style:** [style] | **Backend:** [Tiiny model name, OpenAI gpt-image-1.5, or Gemini Nano Banana 2] | **Draw Level:** [draw-level] | **Complexity:** [complexity]

### Sections
1. **[Section Title]** — [brief description]
2. **[Section Title]** — [brief description]
...

### Key Relationships
- [Concept A] → [Concept B]: [relationship]
...

### Image
Generated: [filepath]
```

## Step 7: Summary

Report to the user:
- The generated image path(s)
- The style and settings used
- A brief description of what's depicted
- Suggestions for refinement (e.g., "Try `--draw-level sketch` for a more casual feel" or "Try `--style infographic` for a more structured layout")

---

## Prompt Quality Checklist

For the Tiiny, check the prompt against "Writing for the Tiiny" in Step 3. Before sending a prompt to OpenAI or Gemini, verify it includes ALL of these:

- [ ] Explicit canvas/background description
- [ ] Title text and styling
- [ ] Spatial layout description (where things are positioned)
- [ ] 3-12 section descriptions with titles, icons, and text
- [ ] Specific icon/illustration descriptions (not generic — describe what each looks like)
- [ ] Connection/arrow descriptions between related elements
- [ ] Color palette with specific color names
- [ ] Typography/text style description
- [ ] Decorative elements appropriate to the style
- [ ] Overall mood/feel description
- [ ] At least 300 words of prompt detail

If any item is missing, add it before generating.

## Error Handling

- If no API key is available (`TIINY_API_KEY`, `OPENAI_API_KEY`, or `GEMINI_API_KEY`), stop with setup instructions
- If `--backend` is specified but the corresponding API key is missing, stop with instructions for that specific key
- If `jq` is not available, stop with install instructions
- If no content is provided, ask the user what to visualize
- If the API returns an error, report it and suggest the user try simplifying the content or switching backends
- If the content is too complex for the chosen complexity level, suggest upgrading to `detailed`

## Notes

- The prompt engineering is the primary value of this skill — spend time on analysis and prompt construction
- Condense the style templates for the Tiiny; use them in full for OpenAI and Gemini
- With OpenAI, always use `quality: "high"`
- For best results with text-heavy content, prefer `infographic` style
- For process/flow content, prefer `diagram` style
- For engaging/fun explanations, prefer `whiteboard` style
- For hierarchical/categorical content, prefer `mindmap` (colorful) or `mindmap-structured` (data-oriented)
- For UI wireframes and screen layouts, use `mockup` style with `--device` to select the frame type
- The `mockup` style is ideal for rapid wireframing from PRDs, brainstorming UI layouts, or visualizing modernized interfaces for existing code
- Use `mindmap` when the audience values visual appeal and creativity
- Use `mindmap-structured` when the audience values precision, data density, and professional presentation
- The `draw-level` parameter only significantly affects `whiteboard` and `presentation` styles
- Multi-frame mode costs more (one API call per frame) — warn the user about cost
- Cost (Tiiny): free, runs on your own device. It serves one request at a time per model, so generate multi-frame images one after another
- Estimated cost (OpenAI): ~$0.19 per image at high quality, 1024x1024. Larger sizes ~$0.29
- Estimated cost (Gemini): Free tier available; check current pricing at aistudio.google.com
