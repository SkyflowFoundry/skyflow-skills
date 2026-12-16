# File and Media Options for Detect

How [De-identify file](../call-rest-apis/detect-api.md#post-deidentify-file---de-identify-a-file-async) treats each format, which configuration options apply, what comes back, and when to move to a pipeline. Field-level rules for `media` are in [detect-configurations.md](../call-rest-apis/detect-configurations.md#media).

## Format matrix

| Format (`dataFormat`) | Technique | Options that apply | Outputs (`processedFileType`) | Documented per-file limit | `VAULT_TOKEN` | Date shift |
|---|---|---|---|---|---|---|
| Text (`txt`) | Replace entities with tokens | `detect` | `REDACTED_FILE`, `ENTITIES` | 2 MB | Yes | Yes |
| CSV (`csv`) | Replace entities with tokens, field by field | `detect` | `REDACTED_FILE`, `ENTITIES` | 4 MB | Yes | Yes |
| JSON (`json`) | Replace entities with tokens, structure preserved | `detect` | `REDACTED_FILE`, `ENTITIES` | 8 MB | Yes | Yes |
| JSON Lines (`jsonl`) | Replace entities with tokens, line by line | `detect` | `REDACTED_FILE`, `ENTITIES` | 2 MB | Yes | Yes |
| XML (`xml`) | Replace entities with tokens | `detect` | `REDACTED_FILE`, `ENTITIES` | Not documented | Yes | Yes |
| Word, Excel, PowerPoint (`docx`, `xlsx`, `pptx`) | Text replaced with tokens; embedded images redacted | `detect`, `objectEntities` | `REDACTED_FILE`, `ENTITIES`, `OBJECT_ENTITIES` | DOCX 100 MB, XLSX 10 MB, PPTX 200 MB | Yes | Yes |
| Legacy Office (`doc`, `xls`, `ppt`) | Text replaced with tokens; embedded images redacted | `detect`, `objectEntities` | `REDACTED_FILE`, `ENTITIES` | Not documented | No | No |
| PDF (`pdf`) | `TEXT_LAYER`: tokens in the text layer. `OCR`: boxes over entities on rasterized pages | `detect`, `objectEntities`, `media.document.pdf` | `REDACTED_FILE`, `ENTITIES`, `OBJECT_ENTITIES` | 100 pages | No | No |
| Images (`jpg`, `jpeg`, `png`, `bmp`, `tif`, `tiff`, `gif`) | Redaction (black box or blur); optional OCR text | `detect`, `objectEntities`, `media.image` | `REDACTED_FILE`, `REDACTED_TEXT`, `ENTITIES`, `OBJECT_ENTITIES` | 100 MB | No | No |
| DICOM (`dcm`) | Redaction | `detect`, `objectEntities` | `REDACTED_FILE`, `ENTITIES` | Not documented | No | No |
| Audio (`mp3`, `wav`) | Bleep the audio **or** produce a de-identified transcript | `detect`, `media.audio` | `REDACTED_FILE` (bleeped audio) **or** `REDACTED_TRANSCRIPTION` / `REDACTED_DEEPGRAM_TRANSCRIPTION_DIARIZE_JSON`; plus `ENTITIES` | 100 MB | No | Yes (transcripts) |
| Email (`eml`) | Headers and body text replaced; each attachment processed by its own format's rules | `detect` (+ options for attachment formats) | Per part | Not documented | Headers and body only | Yes |
| ZIP (`zip`) | Each file in the archive processed by its own format's rules | Per contained format | Redacted archive and entity output | Each file's own limit | Per contained format | Per contained format |

Notes:

- Outputs listed are the possible types; which appear depends on settings (`returnEntities: NONE` drops `ENTITIES`; object entities appear only when enabled and found). Always select outputs by `processedFileType`.
- `VAULT_TOKEN` entries in a configuration don't fail on formats without vault-token support: those entities are redacted the way that format normally is, and nothing is written to the vault.
- Remove password protection before submitting; password-protected files return `400`. Corrupt Office files return `400` up front.
- Files above their type's limit are rejected before processing. Processing time depends on content as well as size: CSV column count, XLSX cell count, and scanned (OCR) PDF pages take longest.

## Input and output by `dataSource`

| `dataSource` | Input `value` | Output (`outputType`) | Use when |
|---|---|---|---|
| `BASE64` | Base64 file content, no line breaks | Base64 content in `processedFile` | Small files, quick tests |
| `PRESIGNED_URL` | `https` presigned URL on S3, Google Cloud Storage, or Azure Blob Storage | Presigned download URLs that expire in about 15 minutes; call Get run again for fresh ones | Larger files; files already in cloud storage |
| `SKYFLOW_ID` | `skyflow_id` of a vault record holding the file | Written to the configuration's `fileMapping` destination column (and entities to `entitiesDestination` if set) | Files stored in a Skyflow vault file column; Triggers. Not supported on Flow Vault. |

## Audio

Choose one output per configuration:

| Goal | `media.audio` |
|---|---|
| Bleeped audio file | `{"outputProcessedAudio": true, "outputTranscription": "NONE", "bleep": {"startPadding": 0.5, "stopPadding": 0.2, "frequency": 600, "gain": -3}}` |
| Plain transcript | `{"outputProcessedAudio": false, "outputTranscription": "TRANSCRIPTION"}` |
| Speaker-labeled transcript | `{"outputProcessedAudio": false, "outputTranscription": "DIARIZED_TRANSCRIPTION"}` |
| Clinical transcript (medical vocabulary) | `"MEDICAL_TRANSCRIPTION"` or `"MEDICAL_DIARIZED_TRANSCRIPTION"` with `outputProcessedAudio: false` |

- Both a bleeped file and a transcript: use two configurations and two runs. `outputProcessedAudio: true` with a transcription returns `400`.
- Bleep tuning: widen `startPadding`/`stopPadding` (0–20 s) if fragments of names leak at segment edges; lower `gain` (minimum -60) for a quieter tone; `frequency` 20–20000 Hz.
- Vault tokens aren't produced for audio; use counters or entity-only labels.

## PDF

| Goal | `media.document.pdf` |
|---|---|
| PDFs with selectable text (exports from Word, generated statements) | `{"processingMode": "TEXT_LAYER", "density": 200, "maxResolution": 3000}` |
| Scanned or image-only PDFs, faxes | `{"processingMode": "OCR", "density": 300, "maxResolution": 3000}` |

- `TEXT_LAYER` is faster and keeps file size; entities become tokens like `[NAME_1]` in the text layer. Text that's only in embedded images isn't caught.
- `OCR` rasterizes each page and boxes over entities; output can be much larger than the input. Raise `density` (max 1000) for small print, at the cost of time.
- Not sure which you have? If you can select and copy text in a viewer, use `TEXT_LAYER`; otherwise `OCR`.

## Images

| Goal | `media.image` |
|---|---|
| Redacted image, black boxes (default) | `{"outputProcessedImage": true, "outputOcrText": false, "maskingMethod": "BLACKBOX"}` |
| Redacted image, blurred | `{"outputProcessedImage": true, "outputOcrText": false, "maskingMethod": "BLUR"}` |
| Also return de-identified text read from the image | set `"outputOcrText": true` (adds `REDACTED_TEXT`) |

Add `detect.objectEntities` with `REDACT` for faces, signatures, license plates, or logos. Images support redaction only: no vault tokens or date shifting.

## Email (`eml`)

- Headers and body text are de-identified, with vault tokens where configured.
- Each attachment follows its own format's rules: a PDF or image attachment is redacted without vault tokens, and the request still succeeds.
- Re-identify file doesn't accept `eml`. To restore an email, send its text to Re-identify string.

## ZIP

Each file in the archive is processed according to its own format and that format's size limit. Unsupported members follow the unsupported-type rules, so test archives with representative contents first.

## When to move to Pipelines

Use a Detect pipeline instead of per-file API calls when:

- files exceed the per-file limits above,
- you have a bucket or SFTP folder of many files (batch jobs, backfills), or
- you need repeatable bulk runs with run reports (pipelines run on demand; start them from your own scheduler).

Detect pipelines are in beta and Skyflow-configured: you create the V2 Detect configuration (without `fileMapping`) and grant access to your datastore (for example an S3 bucket), Skyflow sets up the pipeline, and you run and monitor it through the public pipeline run APIs. See the [run-pipelines](../run-pipelines/SKILL.md) skill and [Pipelines](https://docs.skyflow.com/docs/workflows/pipelines).

## Related documentation

- [File formats and tokenization](https://docs.skyflow.com/docs/de-identification/capabilities/file-formats)
- [Performance and per-file limits](https://docs.skyflow.com/docs/de-identification/capabilities/performance)
- [Sanitize audio](https://docs.skyflow.com/docs/de-identification/deidentify-data/audio), [Sanitize images](https://docs.skyflow.com/docs/de-identification/deidentify-data/images), [Sanitize files](https://docs.skyflow.com/docs/de-identification/deidentify-data/files)
