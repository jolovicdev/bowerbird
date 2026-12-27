# Bowerbird

<img src="crates/desktop/icons/source/icon.svg" alt="" width="112" align="right">

An open-source NotebookLM alternative where your files stay yours and every
quote is checked.

Add PDFs, books, web pages, YouTube videos and recordings, then ask
questions. Answers cite the passages they draw on, and each quoted phrase is
looked up in the source it cites. Notebooks are plain folders on your disk,
search, OCR and speech run on your machine, and answers come from any model
you choose.

![An answer about the Peace of Westphalia, with cited quotes in the margin](docs/screenshots/answer.png)

## Every quote is checked

Each citation in an answer carries the words it quotes. Bowerbird looks those
words up in the source the citation names: in the cited passage, or in
another passage of the same source, since a quote can run across a
passage boundary. A quote that isn't there, or that the answer attributes to
the wrong source, is marked unverified, and the footer counts how many were
found. A quote shortened with an ellipsis counts only when each of its
pieces is long enough to stand on its own and the pieces sit close together.

The check shows that the quoted words are in the source, not that the answer
reads them correctly. Click a citation to open the passage with the quoted
words highlighted, or, for a PDF, the printed page, and judge for yourself.

![The cited passage opened beside the answer, quoted words highlighted](docs/screenshots/passage.png)

## What leaves your machine

Notebooks, the search index, OCR, transcription and the voices of audio
overviews stay on your machine. Bowerbird sends no analytics and doesn't
check for updates. This is everything that goes out:

| What | Where it goes | When |
| --- | --- | --- |
| Your question, the earlier turns of that conversation, and the parts of your sources found for it | The model provider you choose, DeepSeek by default | Each question |
| The parts of your sources behind the notebook's overview | The same model provider | When you open a notebook whose sources changed |
| The parts of your sources a report or study material draws on | The same model provider | Each time you make one |
| A link you add | That website, and the sites its pictures are on | When you add it |
| A YouTube video you add | YouTube, for the video's captions | When you add it |
| A web search for sources | The search service set in Settings: your own SearXNG, DuckDuckGo, Brave, Tavily or Exa | Each search |
| Requests for the local models | Hugging Face and GitHub; each file is checked against its recorded SHA-256 | Each model's first use |
| A short test message, with nothing from your notebooks | The model provider you choose | Each time you press Test model and key in Settings |

API keys go only to their own provider. Choose an
[Ollama](https://ollama.com) model running on your machine, or a model on a
server of your own, and questions and passages go nowhere else.

## What it does

- **Sources:** PDF, Word (.docx), EPUB, Markdown, plain text, web pages,
  YouTube captions, and audio or video recordings (MP3, M4A, WAV, MP4, MOV,
  MKV and more), which are transcribed on your machine with Whisper. Add
  them one at a time, as a folder, as a `.zip` archive, or as a YouTube
  playlist link, which adds up to 50 of its videos. Scanned PDFs are read
  with OCR on your machine (PP-OCRv5). The script is chosen in Settings:
  Latin, Cyrillic, Chinese and Japanese, Korean, Arabic, Devanagari, Greek,
  Thai, Tamil or Telugu. Pictures in web pages, Word documents and EPUBs
  are kept beside their captions.
- **Search by keyword and by meaning:** passages are found with SQLite FTS5
  (BM25) and with EmbeddingGemma vectors, fused by weighted reciprocal rank,
  so a question worded differently from the source still finds it.
  Questions can be asked in a different language from the sources. The same
  search is there to use directly, with no model call: inside a notebook
  (Ctrl+K) over its passages, notes and conversations, and from the library
  page across every notebook.
- **Notes:** save answers to notes, edit them, and add a note back as a
  source.
- **Reports:** a study guide, briefing, timeline, FAQ, or a report you
  describe, written into a note with citations.
- **Study material:** flashcards (with Anki export), quizzes, mind maps (SVG),
  data tables (CSV), slide decks (PPTX), infographics (SVG, PNG), and audio
  overviews in four formats, voiced on your machine with Kokoro.
- **Finding sources:** search the web through DuckDuckGo, SearXNG, Brave,
  Tavily or Exa, and add what you pick.
- **Export:** a conversation as Markdown with its citations as footnotes,
  a notebook's sources as BibTeX, and a whole notebook as a `.zip` of its
  plain files.
- **Runs where you work:** a web app served from your machine, a desktop app
  for Linux, macOS and Windows, and an Android app. Light and dark themes.

![A mind map of the notebook's sources, every topic open](docs/screenshots/mind-map.png)

<p>
  <img src="docs/screenshots/answer-dark.png" alt="The same answer in the dark theme" width="72%">
  <img src="docs/screenshots/phone.png" alt="The notebook on a phone" width="24%">
</p>

## Download

Builds for Linux (`.deb`, AppImage), macOS 13.4 or later (Apple Silicon
`.dmg`), Windows (portable `.zip`) and Android (64-bit ARM `.apk`) are
attached to each [release](https://github.com/jolovicdev/bowerbird/releases).
The macOS app is signed ad hoc, not notarized, so macOS blocks its first
launch: allow it under System Settings, Privacy & Security, Open Anyway. For a
home server or NAS there is a Docker image, see
[Run with Docker](#run-with-docker). To build from source, see
[Build and run](#build-and-run).

## Run with Docker

The image holds the server and its web app, for `amd64` and `arm64` Linux.
Save this as `compose.yaml`, put a password of at least 16 characters in
`BOWERBIRD_TOKEN`, and run `docker compose up -d`:

```yaml
services:
  bowerbird:
    image: ghcr.io/jolovicdev/bowerbird
    restart: unless-stopped
    ports:
      - "127.0.0.1:7477:7477"
    environment:
      BOWERBIRD_TOKEN: "change me: 16 or more characters"
    volumes:
      - bowerbird:/data
    extra_hosts:
      - "host.docker.internal:host-gateway"
volumes:
  bowerbird:
```

Open `http://localhost:7477` and sign in with that password. The browser stays
signed in for 30 days; changing `BOWERBIRD_TOKEN` signs every browser out.
`/data` holds the notebooks, `settings.toml` with your API keys, and the
search, OCR and speech models downloaded on first use.

To reach it from other devices, put HTTPS in front, so the password and your
notebooks never cross the network as plain text. With
[Caddy](https://caddyserver.com) on the same machine, this `Caddyfile` does it:

```text
notebooks.example.org {
	reverse_proxy localhost:7477
}
```

Or keep it on [Tailscale](https://tailscale.com), where `tailscale serve`
adds HTTPS inside your tailnet.

For a model server on the same machine, enter
`http://host.docker.internal:11434` under **Your own server** in Settings.
Inside the container, `localhost` is the container itself.

## How it works

1. A source is extracted to text with its heading tree: PDF bookmarks or
   font sizes, HTML and Markdown headings, EPUB and Word structure. Scanned
   PDFs and recordings are first read by OCR or Whisper in the background.
2. The text is split into passages and indexed in SQLite with FTS5. The
   source is searchable as soon as that finishes.
3. In the background, each passage gets an EmbeddingGemma vector. Until a
   passage has one, keyword search answers alone.
4. A question's keyword hits and nearest passages by meaning are fused, each
   hit brings its neighbors in the same section, and a source that ranks
   among the candidates gets its best passage even if it misses the top 8.
   **Deep search** also lets the model pick whole sections from the outline.
5. The model answers with citations to passage labels such as `B12`, and each
   quoted span is matched against that passage's text.

## Models

The default model is `deepseek-flash`. Any provider that
[genai](https://github.com/jeremychone/rust-genai) supports works, including
OpenAI, Anthropic, Gemini, DeepSeek, Mistral, Groq, xAI, OpenRouter and
Ollama. In Settings, enter the model name (prefix it with the provider, as in
`groq::model-name`, to choose the provider yourself) and paste the provider's
API key. A name in Ollama's `model:tag` form, such as `qwen3.8:27b`, stays
with Ollama. **Test model and key** sends one short message to check that they
work, and shows the provider's reason when they don't. **Browse models**
lists what a provider or your own server offers, so a name can be picked
instead of typed.

**Thinking** asks a reasoning model for less or more of it; Default sends
nothing and leaves the model as it is. A cloud model that thinks for 3
minutes without starting an answer is stopped. A model and thinking level
can be saved as a profile, picked for one question, or set for one notebook
under **Answer style**. An optional **helper model** takes the small calls
beside an answer: translating a search, picking Deep search sections and
writing web queries. Without one, they go to the model that answers.

To use a model server on another computer, such as Ollama, LM Studio or
llama.cpp, enter its address under **Your own server** in Settings, for
example `http://192.168.1.20:11434`. The models that would go to Ollama on this
device go there instead, through the OpenAI-compatible API these servers offer
at `/v1`: names no cloud provider uses, and any name with `ollama::` in front. This is how the phone app uses local models. Each of these servers
listens only on its own computer until told otherwise: start Ollama with
`OLLAMA_HOST=0.0.0.0`, turn on **Serve on Local Network** in LM Studio, or give
`llama-server` the option `--host 0.0.0.0`.

Keys are saved in `settings.toml`, readable only by your user account:
`~/.config/bowerbird/` on Linux and macOS, `%APPDATA%\bowerbird\` on Windows,
or the path in `$BOWERBIRD_CONFIG`. A key set as an environment variable,
such as `DEEPSEEK_API_KEY`, works too.

The local models download on first use into `~/.local/share/bowerbird/models`
(`%LOCALAPPDATA%\bowerbird\models` on Windows): EmbeddingGemma 4-bit for
search (200 MB) when the first source is added, the OCR models (12 MB for
Latin script, 8 to 16 MB more for each other script) for the first scanned
PDF, and the speech models when they are first used. Their
licenses, including the Gemma Terms of Use that cover EmbeddingGemma, are in
[THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).

## Your data

Each notebook is a folder in `~/Bowerbird`, or in `$BOWERBIRD_HOME`:

```text
<notebook>/
  notebook.toml            title, answer style, sources (order, letters)
  sources/                 originals as added, plus OCR text and transcripts
  notes/<id>.md            Markdown notes
  chats/<id>.jsonl         one conversation: questions, answers, citations
  studio/<id>.json         flashcards, quizzes and other study material
  guide.json               overview and suggested questions
  .bowerbird/index.sqlite  search index and vectors, rebuilt when missing
```

Copying the folder backs up or moves the notebook.

## Build and run

Needs Rust 1.95 or newer and Node.js 22.17 or newer. On Debian or Ubuntu,
install the build tools and the desktop app's libraries first:

```sh
sudo apt-get install cmake clang libwebkit2gtk-4.1-dev libayatana-appindicator3-dev librsvg2-dev
```

```sh
scripts/fetch-pdfium.sh                  # PDFium, which reads PDFs, into vendor/pdfium
export BOWERBIRD_PDFIUM_DIR="$PWD/vendor/pdfium/lib"
npm --prefix ui ci
npm --prefix ui run build
cargo run --release -p bowerbird-server
```

The server makes an access token at each start and prints a link with it.
Open the link in a browser, or open the address and sign in with the token as
the password. `BOWERBIRD_TOKEN` sets a token of your own instead, which the
server then doesn't print. It listens on
`127.0.0.1:7477`; `--addr` changes that, and anything other than a loopback
address exposes your notebooks to the network, protected only by the token,
so the server then refuses a token shorter than 16 characters. Links added through the server may only point at the public
internet, not at the server's own machine or its local network, unless it runs
with `--allow-private-links`. Leave that off when anyone else can reach the
server, directly or through a reverse proxy. The desktop app allows such links.

### Command line

The `bowerbird` command works on the same library:

```sh
cargo run --release -p bowerbird -- add history treaty.pdf https://en.wikipedia.org/wiki/Peace_of_Westphalia
cargo run --release -p bowerbird -- ask history "Who signed the treaty at Osnabrück?"
```

### Desktop app

On Linux, install [Tauri's prerequisites](https://v2.tauri.app/start/prerequisites/),
then:

```sh
ui/node_modules/.bin/tauri build --config crates/desktop/tauri.conf.json
```

The `.deb` and AppImage land in `target/release/bundle/`. On a Mac with
Apple Silicon, run `scripts/fetch-pdfium.sh` first and add
`--bundles app,dmg`; the `.dmg` lands in `target/release/bundle/dmg/`.

The Windows app cross-compiles from Linux with
[cargo-xwin](https://github.com/rust-cross/cargo-xwin) (needs clang 19 or
newer, lld and llvm):

```sh
scripts/windows.sh
```

The portable folder lands in `dist/bowerbird-windows`: `Bowerbird.exe` with
`DirectML.dll`, `pdfium\pdfium.dll` and the licenses beside it.

### Android

```sh
scripts/android.sh
```

Builds a 64-bit ARM APK. Needs the Android SDK and NDK, found through
`ANDROID_HOME` and `NDK_HOME`. The APK is signed with the release key that
`crates/desktop/gen/android/keystore.properties` names (`storeFile`, relative
to that folder, `keyAlias` and `password`; kept out of git), or with the
debug key when that file is missing.

## Tests

```sh
cargo test --workspace
npm --prefix ui run check
ui/node_modules/.bin/playwright install chromium     # once
cargo build -p bowerbird-server && npm --prefix ui run test:flows
cargo build -p bowerbird-server && npm --prefix ui run test:e2e
BOWERBIRD_LIVE=1 cargo test -p bowerbird-core --test live
BOWERBIRD_LIVE=1 cargo test -p bowerbird-core --lib -- "ocr::" "embed::" "retrieve::"
BOWERBIRD_LIVE=1 cargo test -p bowerbird-core --lib -- "youtube::" "search::"
```

`test:flows` runs the browser tests that need no API key: search, export,
the model list, profiles, and what the page does when a request goes wrong.
The app answers from a stand-in model server (`ui/tests/model-server.mjs`)
and keeps its library and settings in a throwaway folder. `test:e2e` and the
live test ask the default model real questions, so they need
`DEEPSEEK_API_KEY`. Both browser suites serve the UI from `ui/build`, so
build it first.

The live test also checks YouTube captions and playlists, web page extraction
and DuckDuckGo. The line after it downloads the OCR and search models and
reads a scanned page. The last line tries each way of reading YouTube and
DuckDuckGo by itself: the two caption clients, the playlist feed, and both
result pages. A feature with a second way keeps working when the first one
breaks, and only that line says so. YouTube and DuckDuckGo turn away many
data center addresses. A check that is refused or times out is skipped and
prints a `::warning::` line, which GitHub shows on the run; a page that
arrives and can't be read fails.

`cargo test -p bowerbird-core --release --lib -- --ignored vector_search_at_scale --nocapture`
times the search by meaning at 10k, 100k and 500k passages.

### Continuous integration

- `.github/workflows/ci.yml`, on every push and pull request: formatting,
  clippy with warnings as errors, the workspace tests, the browser tests that
  need no API key, the UI type check, and `cargo deny` for licenses
  (`deny.toml`) and advisories.
- `.github/workflows/live.yml`, weekly: the live tests that need no API key,
  and each reader of YouTube and DuckDuckGo by itself. Also on `v*` tags and
  manual runs.
- `.github/workflows/model.yml`, for releases and manual runs: the live test
  and the end-to-end tests that ask the default model real questions. Needs the
  `DEEPSEEK_API_KEY` repository secret.
- `.github/workflows/release.yml`, on `v*` tags and manual runs: the Linux,
  macOS, Windows and Android builds and the Docker image; a tag publishes the
  builds as a GitHub release and the image to `ghcr.io/jolovicdev/bowerbird`,
  once the model tests pass. It also runs weekly without macOS, whose runner
  minutes cost ten times as much. The APK gets the release key from the `ANDROID_KEYSTORE`
  (base64 of the keystore) and `ANDROID_KEYSTORE_PASSWORD` repository
  secrets.

## License

[MIT](LICENSE). The software by others in the releases, and the models the
app downloads, are listed with their licenses in
[THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).
[ARCHITECTURE.md](ARCHITECTURE.md) describes how the code fits together,
[CONTRIBUTING.md](CONTRIBUTING.md) how to send a change, and
[SECURITY.md](SECURITY.md) how to report a vulnerability.
