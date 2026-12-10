# powertoy — developer utilities

A single-file webapp with 320 everyday utilities for developers and power users.
Works offline from a plain `file://` open — no build, no install, no server.

## Run it

```bash
open index.html        # macOS — just open the file
xdg-open index.html    # Linux
```

Or host it on **GitHub Pages**, or run it as an **installable PWA**, a **Chrome extension**,
or a **native macOS app** — all fully offline. The hosted page links to the latest macOS
app release and shows the current version. See [PACKAGING.md](PACKAGING.md).

## Quality

- **`tests.html`** — integration suite: drives every tool in a live iframe with
  known-answer vectors (424 tests across all 320 tools). Open it to see a pass/fail report.

## Tools

| Group     | Tool                                | Anchor           |
|-----------|-------------------------------------|------------------|
| Encode    | Base64                              | `#base64`        |
| Encode    | URL encode                          | `#url`           |
| Encode    | HTML entities                       | `#entity`        |
| Encode    | JWT decode                          | `#jwt`           |
| Encode    | Hex encode                          | `#hex`           |
| Encode    | Base32                              | `#b32`           |
| Encode    | Unicode escape                      | `#uni`           |
| Encode    | ROT13 / Caesar                      | `#rot`           |
| Encode    | URL parser                          | `#urlparse`      |
| Encode    | Gzip / Deflate                      | `#gz`            |
| Encode    | Data URI                            | `#duri`          |
| Encode    | Base58                              | `#b58`           |
| Encode    | Binary text                         | `#bin`           |
| Encode    | JSON escape                         | `#jstr`          |
| Encode    | Punycode / IDN                      | `#puny`          |
| Encode    | Morse code                          | `#morse`         |
| Encode    | Shell quote                         | `#shquote`       |
| Encode    | Base85                              | `#b85`           |
| Encode    | Base62                              | `#b62`           |
| Encode    | MessagePack / CBOR                  | `#msgpack`       |
| Encode    | Protobuf decode                     | `#protobuf`      |
| Encode    | BSON ↔ JSON                         | `#bson`          |
| Encode    | Hexdump                             | `#hexdump`       |
| Encode    | QR code                             | `#qr`            |
| Encode    | URL cleaner                         | `#urlclean`      |
| Encode    | Barcode generator                   | `#barcode`       |
| Encode    | QR & barcode scanner                | `#scan`          |
| Code      | HTML format                         | `#htmlfmt`       |
| Code      | CSS format                          | `#cssfmt`        |
| Code      | XML format                          | `#xmlfmt`        |
| Code      | JSON diff                           | `#jsondiff`      |
| Code      | JSON flatten                        | `#jsonflat`      |
| Code      | JSON Schema                         | `#jschema`       |
| Code      | Data → SQL                          | `#sqlgen`        |
| Code      | Semver                              | `#semver`        |
| Code      | .gitignore generator                | `#gitignore`     |
| Code      | Commit message                      | `#commit`        |
| Code      | GitHub URL parser                   | `#ghurl`         |
| Code      | Regex escape                        | `#rxesc`         |
| Code      | Diagram                             | `#diagram`       |
| Code      | Web playground                      | `#playground`    |
| Code      | Code to image                       | `#codeimg`       |
| Code      | HTML → Markdown                     | `#htmlmd`        |
| Code      | List → SQL IN, array or quoted list | `#listfmt`       |
| Code      | Regex library                       | `#regexlib`      |
| Code      | Git branch name                     | `#gitbranch`     |
| Convert   | Color convert                       | `#color`         |
| Convert   | Color fade                          | `#fade`          |
| Convert   | Number base                         | `#radix`         |
| Convert   | Calculator                          | `#calc`          |
| Convert   | Number toolkit                      | `#numtool`       |
| Convert   | Bitwise calc                        | `#bitw`          |
| Convert   | Image resize                        | `#img`           |
| Convert   | IEEE 754 float                      | `#ieee`          |
| Convert   | Easing curve                        | `#bezier`        |
| Convert   | CSS gradient                        | `#gradient`      |
| Convert   | Box shadow                          | `#shadow`        |
| Convert   | Aspect ratio                        | `#aspect`        |
| Convert   | Favicon generator                   | `#favicon`       |
| Convert   | Contrast check                      | `#contrast`      |
| Convert   | Palette maker                       | `#palette`       |
| Convert   | Image palette                       | `#imgpal`        |
| Convert   | Image sharpen                       | `#sharpen`       |
| Convert   | Extract subject                     | `#cutout`        |
| Convert   | Scribble colorize                   | `#colorize`      |
| Data      | Chart maker                         | `#chart`         |
| Data      | CSV cleaner & editor                | `#csvstudio`     |
| Data      | CSV validator, profile & chart      | `#csvprofile`    |
| Data      | Merge & join CSV files              | `#csvjoin`       |
| Data      | Split a CSV file                    | `#csvsplit`      |
| Data      | Excel to CSV & JSON                 | `#xlsx`          |
| Data      | JSON tree viewer                    | `#jsontree`      |
| Data      | Table formatter                     | `#tablefmt`      |
| Design    | Border radius                       | `#radius`        |
| Design    | Text shadow                         | `#textshadow`    |
| Design    | Glassmorphism                       | `#glass`         |
| Design    | Neumorphism                         | `#neumorph`      |
| Design    | Neo-brutalism                       | `#brutal`        |
| Design    | CSS button                          | `#cssbtn`        |
| Design    | Blob shapes                         | `#blob`          |
| Design    | Fluid clamp()                       | `#clamp`         |
| Design    | px ↔ rem                            | `#pxrem`         |
| Design    | Type scale                          | `#typescale`     |
| Design    | Spacing scale                       | `#spacing`       |
| Design    | CSS grid                            | `#cssgrid`       |
| Design    | SVG optimizer                       | `#svgopt`        |
| Design    | SVG → PNG                           | `#svg2png`       |
| Design    | Colour-blindness check              | `#cblind`        |
| Design    | CSS patterns                        | `#pattern`       |
| Design    | Noise texture                       | `#noise`         |
| Design    | Mesh gradient                       | `#mesh`          |
| Design    | Font inspector                      | `#fontinfo`      |
| Design    | Font stacks                         | `#fontstack`     |
| Design    | Random colours                      | `#randcolor`     |
| Image     | EXIF viewer & remover               | `#exif`          |
| Image     | Image filters & adjust              | `#imgfilter`     |
| Image     | Crop, rotate & flip                 | `#imgcrop`       |
| Image     | Screenshot beautifier               | `#mockup`        |
| Image     | Watermark                           | `#watermark`     |
| Image     | Meme maker                          | `#meme`          |
| Image     | Image compare                       | `#imgcompare`    |
| Image     | Combine & sprite sheet              | `#combine`       |
| Image     | Split image into tiles              | `#imgsplit`      |
| Image     | Placeholder image                   | `#placeholder`   |
| Image     | Blur & pixelate regions             | `#imgredact`     |
| Image     | Paint                               | `#paint`         |
| Image     | Pixel art                           | `#pixelart`      |
| Image     | GIF maker                           | `#gifmaker`      |
| Image     | App icon generator                  | `#appicons`      |
| Image     | Image effects                       | `#imgfx`         |
| Image     | Remove background colour            | `#bgremove`      |
| Image     | Border, corners & circle crop       | `#imgframe`      |
| Image     | Add text to image                   | `#textimg`       |
| Image     | GIF frames, speed & reverse         | `#gifframes`     |
| Time      | Epoch time                          | `#time`          |
| Time      | Timezone convert                    | `#tz`            |
| Time      | Cron expression                     | `#cron`          |
| Time      | Date math                           | `#dmath`         |
| Time      | Duration convert                    | `#dur`           |
| Time      | World clock                         | `#worldclock`    |
| Time      | Stopwatch                           | `#stopwatch`     |
| Time      | Countdown timer                     | `#timer`         |
| Time      | Pomodoro                            | `#pomodoro`      |
| Time      | Countdown to date                   | `#countdown`     |
| Time      | Working days                        | `#workdays`      |
| Time      | Age calculator                      | `#age`           |
| Time      | Week number                         | `#weeknum`       |
| Time      | Relative time                       | `#reltime`       |
| Time      | Time calculator & timesheet         | `#timecalc`      |
| Units     | Convert (type it)                   | `#convert`       |
| Units     | Weight convert                      | `#wt`            |
| Units     | Length convert                      | `#len`           |
| Units     | Volume convert                      | `#vol`           |
| Units     | Area convert                        | `#area`          |
| Units     | Speed convert                       | `#spd`           |
| Units     | Fuel economy                        | `#fuel`          |
| Units     | Temperature                         | `#temp`          |
| Units     | Data size                           | `#data`          |
| Units     | Angle convert                       | `#angle`         |
| Units     | BMI                                 | `#bmi`           |
| Units     | Calorie needs (BMR/TDEE)            | `#calories`      |
| Units     | Pace calculator                     | `#pace`          |
| Units     | Electricity cost                    | `#power`         |
| Units     | Data size & transfer time           | `#bytes`         |
| Units     | PPI & print size                    | `#ppi`           |
| Math      | Percentage                          | `#percent`       |
| Math      | Fraction calculator                 | `#fraction`      |
| Math      | Quadratic equation                  | `#quadratic`     |
| Math      | Statistics                          | `#statistics`    |
| Math      | Average & weighted average          | `#average`       |
| Math      | GCD & LCM                           | `#gcdlcm`        |
| Math      | Prime numbers                       | `#primes`        |
| Math      | Factorial, nPr & nCr                | `#combin`        |
| Math      | Logarithm                           | `#logcalc`       |
| Math      | Golden ratio                        | `#golden`        |
| Math      | Random numbers                      | `#randnum`       |
| Math      | Rule of three & ratios              | `#proportion`    |
| Money     | Loan / EMI                          | `#loan`          |
| Money     | Mortgage                            | `#mortgage`      |
| Money     | Compound interest                   | `#compound`      |
| Money     | CAGR                                | `#cagr`          |
| Money     | SIP / monthly investing             | `#sip`           |
| Money     | Inflation                           | `#inflation`     |
| Money     | Savings goal                        | `#savegoal`      |
| Money     | Rule of 72                          | `#rule72`        |
| Money     | Discount                            | `#discount`      |
| Money     | Tip & split bill                    | `#tip`           |
| Money     | Unit price compare                  | `#unitprice`     |
| Money     | VAT / sales tax                     | `#vat`           |
| Money     | Margin & markup                     | `#margin`        |
| Money     | Break-even                          | `#breakeven`     |
| Money     | Ad metrics (CTR, CPC, ROAS)         | `#admetrics`     |
| Money     | ROI                                 | `#roi`           |
| Money     | Commission                          | `#commission`    |
| Money     | Salary converter                    | `#salary`        |
| Money     | Freelance rate                      | `#freelance`     |
| Money     | Invoice & business documents        | `#invoice`       |
| Money     | Simple interest                     | `#simpleint`     |
| Money     | Amount in words (cheques)           | `#amountwords`   |
| Ops       | User-Agent parser                   | `#ua`            |
| Ops       | CIDR subnet                         | `#cidr`          |
| Ops       | Chmod calculator                    | `#chmod`         |
| Ops       | curl convert                        | `#curl`          |
| Ops       | Connection                          | `#wifi`          |
| Ops       | Device info                         | `#device`        |
| Ops       | IPv6 calculator                     | `#ipv6`          |
| Ops       | IP converter                        | `#ipconv`        |
| Ops       | IP range → CIDR                     | `#iprange`       |
| Crypto    | Hash digest                         | `#hash`          |
| Crypto    | Encrypt / decrypt                   | `#aes`           |
| Crypto    | Password gen                        | `#pw`            |
| Crypto    | Random string                       | `#random`        |
| Crypto    | UUID & ID gen                       | `#uuid`          |
| Crypto    | TOTP code                           | `#totp`          |
| Crypto    | XOR cipher                          | `#xor`           |
| Crypto    | ASN.1 / DER decoder                 | `#asn1`          |
| Crypto    | PEM ↔ DER                           | `#pemder`        |
| Crypto    | Key pair generator                  | `#keygen`        |
| Crypto    | CRC32 / Adler32                     | `#crc`           |
| Crypto    | Bcrypt hash & check                 | `#bcrypt`        |
| Crypto    | HMAC                                | `#hmac`          |
| Crypto    | JWT signer                          | `#jwtsign`       |
| Crypto    | ID decoder                          | `#iddecode`      |
| Crypto    | Certificate decoder                 | `#x509`          |
| Crypto    | File checksum                       | `#filehash`      |
| Crypto    | Encrypt a file                      | `#filecrypt`     |
| Crypto    | SSH key generator                   | `#sshkey`        |
| Files     | ZIP create & extract                | `#zip`           |
| Files     | File inspector                      | `#fileinfo`      |
| Files     | File compare                        | `#filecmp`       |
| Files     | Duplicate finder                    | `#dupes`         |
| Files     | Batch rename                        | `#rename`        |
| Files     | Folder analyzer                     | `#folder`        |
| PDF       | Merge PDFs                          | `#pdfmerge`      |
| PDF       | Organize PDF pages                  | `#pdforganize`   |
| PDF       | Split & extract PDF                 | `#pdfsplit`      |
| PDF       | Add page numbers to PDF             | `#pdfnumbers`    |
| PDF       | Watermark PDF                       | `#pdfwatermark`  |
| PDF       | PDF info & metadata                 | `#pdfmeta`       |
| PDF       | Images to PDF                       | `#img2pdf`       |
| PDF       | Text to PDF                         | `#txt2pdf`       |
| PDF       | N-up, booklet & page size           | `#pdflayout`     |
| PDF       | Interleave scanned fronts & backs   | `#pdfinterleave` |
| PDF       | PDF header, footer & Bates numbers  | `#pdfstamp`      |
| PDF       | PDF inspector                       | `#pdfinspect`    |
| PDF       | Extract images from PDF             | `#pdfimages`     |
| PDF       | PDF to images                       | `#pdf2img`       |
| PDF       | PDF to text                         | `#pdftext`       |
| PDF       | Remove blank pages from PDF         | `#pdfblank`      |
| PDF       | Password-protect PDF                | `#pdfprotect`    |
| PDF       | Unlock PDF                          | `#pdfunlock`     |
| PDF       | Compress PDF                        | `#pdfcompress`   |
| PDF       | Flatten PDF forms & annotations     | `#pdfflatten`    |
| PDF       | Compare PDFs (text)                 | `#pdfcompare`    |
| PDF       | Sign PDF                            | `#pdfsign`       |
| PDF       | Markdown to PDF                     | `#md2pdf`        |
| Media     | Audio trim & convert                | `#audioedit`     |
| Media     | Voice recorder                      | `#recorder`      |
| Media     | Tone & noise generator              | `#tonegen`       |
| Media     | Tuner & pitch detector              | `#tuner`         |
| Media     | Tap tempo (BPM)                     | `#tapbpm`        |
| Media     | Screen recorder                     | `#screenrec`     |
| Media     | Webcam photo & video                | `#webcam`        |
| Media     | Video to GIF                        | `#video2gif`     |
| Media     | Video frame grabber                 | `#vframes`       |
| Media     | Text to speech                      | `#tts`           |
| Media     | Audio speed, pitch & silence        | `#audiofx`       |
| Media     | Join audio files                    | `#audiojoin`     |
| Media     | Spectrogram & frequency view        | `#spectrogram`   |
| Media     | DTMF tones (phone keypad)           | `#dtmf`          |
| Media     | Binaural beats                      | `#binaural`      |
| Media     | Trim, crop & resize video           | `#videoedit`     |
| Media     | Media file inspector                | `#mediainfo`     |
| Social    | Social post length checker          | `#postcheck`     |
| Social    | Thread splitter                     | `#thread`        |
| Social    | Hashtag & caption formatter         | `#hashtags`      |
| Social    | Social image maker                  | `#socialimg`     |
| Social    | Resize for social media             | `#socialsizes`   |
| Social    | Meta & Open Graph tags              | `#ogmeta`        |
| Text      | JSON format                         | `#json`          |
| Text      | Regex tester                        | `#rgx`           |
| Text      | Case convert                        | `#case`          |
| Text      | Text stats                          | `#stats`         |
| Text      | Text diff                           | `#diff`          |
| Text      | CSV ↔ JSON                          | `#csv`           |
| Text      | Query ↔ JSON                        | `#qs`            |
| Text      | XML ↔ JSON                          | `#xmljson`       |
| Text      | YAML ↔ JSON                         | `#yaml`          |
| Text      | TOML ↔ JSON                         | `#toml`          |
| Text      | PHP serialize ↔ JSON                | `#phpser`        |
| Text      | INI ↔ JSON                          | `#ini`           |
| Text      | .env / .properties ↔ JSON           | `#envprop`       |
| Text      | NDJSON ↔ JSON                       | `#ndjson`        |
| Text      | JSON5 / JSONC → JSON                | `#json5`         |
| Text      | Apple plist ↔ JSON                  | `#plist`         |
| Text      | SQL toolkit                         | `#sqlfmt`        |
| Text      | Line tools                          | `#lines`         |
| Text      | Regex replace                       | `#rrep`          |
| Text      | Lorem ipsum                         | `#lorem`         |
| Text      | JSON → types                        | `#j2t`           |
| Text      | JSON query                          | `#jsonquery`     |
| Text      | Markdown preview                    | `#md`            |
| Text      | Word to Markdown & text             | `#docx`          |
| Text      | Mock data                           | `#mock`          |
| Text      | Whitespace inspector                | `#ws`            |
| Text      | Slugify                             | `#slug`          |
| Text      | ASCII art                           | `#asciiart`      |
| Text      | Markdown TOC                        | `#mdtoc`         |
| Text      | Extract from text                   | `#extract`       |
| Text      | Text redactor                       | `#redact`        |
| Text      | Fancy text                          | `#fancy`         |
| Text      | Smart punctuation                   | `#smartq`        |
| Text      | Repetition finder                   | `#repeats`       |
| Reference | Keycode finder                      | `#keycode`       |
| Reference | HTTP status                         | `#http`          |
| Reference | ASCII table                         | `#ascii`         |
| Reference | Common ports                        | `#ports`         |
| Reference | Emoji search                        | `#emoji`         |
| Reference | MIME types                          | `#mime`          |
| Reference | HTTP headers                        | `#httpheaders`   |
| Reference | Git cheat sheet                     | `#gitref`        |
| Reference | Keyboard tester                     | `#kbtest`        |
| Toys      | Snake                               | `#snake`         |
| Toys      | 2048                                | `#g2048`         |
| Toys      | Minesweeper                         | `#mines`         |
| Toys      | Sudoku                              | `#sudoku`        |
| Toys      | Dice & pick                         | `#roll`          |
| Toys      | Metronome                           | `#metro`         |
| Toys      | Tetris                              | `#tetris`        |
| Toys      | Breakout                            | `#breakout`      |
| Toys      | Simon                               | `#simon`         |
| Toys      | Typing test                         | `#typing`        |
| Toys      | Word guess                          | `#wordguess`     |
| Toys      | Mastermind                          | `#mastermind`    |
| Toys      | Tic-tac-toe                         | `#ttt`           |
| Toys      | Connect Four                        | `#connect4`      |
| Toys      | Solitaire                           | `#solitaire`     |
| Toys      | Blackjack                           | `#blackjack`     |
| Toys      | Chess                               | `#chess`         |
| Toys      | Random team generator               | `#teams`         |

## Notes

- JWT decoding accepts tokens with a leading `Bearer ` / `Authorization:` prefix.
- Encryption is AES-256-GCM with PBKDF2-SHA256 (200k iterations); the output blob is
  `base64(salt[16] ∥ iv[12] ∥ ciphertext+tag)` — decrypt with the same tool.
- Cron supports 5-field expressions plus `@daily`-style aliases, with next-run preview.
- Timezone list comes from the browser's own IANA database (`Intl.supportedValuesOf`).
- The PDF tools run on a built-in PDF reader/writer — no PDF.js, nothing uploaded. **Protect PDF**
  writes AES-256 (revision 6) encryption; **Unlock PDF** opens RC4-40/128, AES-128 and AES-256
  files with the user or owner password. **Sign PDF** places a picture of your signature (drawn,
  typed or photographed) — it is not a certificate-based digital signature. **Markdown to PDF**
  uses the 14 standard PDF fonts, so characters outside Windows-1252 show as “?” (the tool warns).
- The image tools are classical DSP, not models — nothing is downloaded and nothing is uploaded.
  **Image sharpen** does unsharp masking and CLAHE on the BT.601 luma channel and Richardson–Lucy
  deconvolution (Gaussian or linear-motion PSF) on linear-light luminance, so sharpening never
  introduces a colour fringe. **Extract subject** offers a magic wand (contiguous flood fill) and
  GrabCut — two 5-component RGB Gaussian mixtures and a Dinic min-cut over an 8-neighbour pixel
  graph — with the box optionally placed by spectral-residual saliency. **Scribble colorize** solves
  Levin–Lischinski–Weiss colour propagation on an image pyramid, so the grey channel is preserved
  exactly and only Cb/Cr are filled in.
- Press `/` to search tools, or `⌘K`/`Ctrl-K` for the command palette; tools are deep-linkable via URL hash (e.g. `index.html#cron`).
- Smart paste: paste a JWT, epoch, JSON, curl command, CIDR, color, etc. anywhere (outside a field) and the app offers to open the right tool prefilled.
- App shell: an icon rail (Home, Library, Favorites, Recent, Settings), tools that open as **tabs**
  (`⌥1`–`⌥9` / `Alt+1`–`Alt+9` to switch, `⌥W` / `Alt+W` to close), and a status bar. On a phone the
  rail becomes a bottom bar. Every tool header has ☆ Pin, **Copy link** and **Reset** (forget what you typed).
- **Hide the tool list** for more room: the *Hide list* button on the rail, `⌥B` / `Alt+B`, clicking the
  highlighted rail icon, or Settings → Show the tool list. Any rail icon brings it back.
- **Settings** (`⌥,` / `Alt+,`, or the rail): start screen, tabs on/off, remember inputs, smart paste,
  tool descriptions, theme (system/light/dark), accent colour, density, text size, which groups the
  library shows, and starting JSON indent, PDF paper size and currency. Export/import settings as JSON
  (saved inputs only if you tick the box), clear recent tools or saved inputs, or reset everything.
  All stored in `localStorage` (`pt-prefs`), nothing leaves the browser.
- Tool chaining: every result has a **Send to →** button that pipes its output into another tool's input (e.g. Base64 decode → JSON format → JSON query).
- Dark mode: toggle in the header, or choose System / Light / Dark in Settings (System follows your OS).
- The last-used tool and your inputs are remembered locally between sessions.
- Every game has a **⛶ full-screen** toggle in its header; boards and canvases scale up to fill
  the screen (px-based games are zoomed for a bigger centred view).
- Multiplayer games: Tic-tac-toe, Connect Four, Chess and Mastermind offer **2 players**
  (pass-and-play on one device — in Mastermind one player sets the secret, the other cracks it),
  and Connect Four / Chess add **Online** — serverless peer-to-peer over WebRTC.
  No signaling server: each side gets a compact connection code shown both as text and as a
  **QR code**. The code is just the irreducible WebRTC handshake bits — the 32-byte DTLS
  fingerprint, the ICE ufrag/pwd, and up to two host candidates — packed as raw binary and
  base64url'd (~140 chars, about the crypto floor for a serverless code; a shorter numeric PIN
  would require a rendezvous server). Players paste the code or scan the QR with their camera
  (where `BarcodeDetector` is available), and the games connect directly on the same network
  (LAN-only, keeping the offline guarantee).
