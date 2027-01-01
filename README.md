# HyperSeven Studio

Music production for macOS. Write, play and shape every note, then mix and finish the song in the same app.

**[Product page](https://hypersevenlabs.com/en/studio)** · **[Download](https://github.com/dongyoun/hyperseven-studio/releases/latest)** · **[Manual](https://hypersevenlabs.com/en/studio-manual)** · [日本語](https://hypersevenlabs.com/ja/studio) · [한국어](https://hypersevenlabs.com/ko/studio)

- 98 instruments, 27 of them recorded from real ones: pianos, an electric piano, a pipe organ, basses, a double bass, guitars, strings, a cello, horns, a trumpet, a tenor saxophone, a flute, a low voice on "ah", vibraphone, thumb piano, drum kits and hand percussion
- Piano roll, chord pads, pedal, bends, moving controls, tempo changes, and meters such as 3/4, 6/8 and 7/8
- Tape and a guitar amp on every track, six-band EQ, group effects and a finish for the whole song
- Lyric transcription from a recording to text, timed lyrics or subtitles, on your Mac
- Export the song as WAV or AAC, separate tracks, MIDI or the whole project folder
- English, Japanese and Korean
- The songs you make are yours to release and sell

## Files

| File | For |
|---|---|
| `HyperSeven-Studio-<version>.dmg` | macOS 15 or later, Apple silicon and Intel. Allow about 4 GB of free space |
| `HyperSeven-Studio-<version>-update.zip` | The Update button in the app downloads this. It holds only the changed files, so use the `.dmg` to install |
| `HyperSeven-Studio-Tool-<version>-linux.tar.xz` | Linux, arm64 and x86-64. The command line and MCP server with the same instruments, no app window |
| `SHA256SUMS.txt` | Checksums |

The current version, addresses, sizes and checksums are also at <https://hypersevenlabs.com/latest-studio.json>.

## Command line and MCP

The app contains a command line, `hsstudio`, that also serves MCP over standard input and output.

```json
{ "mcpServers": { "hyperseven-studio": {
  "command": "/Applications/HyperSeven Studio.app/Contents/Helpers/hsstudio", "args": ["mcp"] } } }
```

On Linux, unpack the archive and use the path of `hyperseven-studio-tool/hsstudio`. `hsstudio guide` prints the whole notation on one page. Installation, a first song and the rules are in the [guide](https://hypersevenlabs.com/studio/agents.md).

## Terms and credits

This repository holds the releases, not the source. Use of the app follows the [terms](https://hypersevenlabs.com/en/terms). The sound files of the instruments, loops and example songs may be used in your music, but not taken out and shared as a sound library.

Electric piano samples are from [jRhodes3d](https://github.com/sfzinstruments/jlearman.jRhodes3d) by Jeff Learman ([CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)). The other recorded instruments come from CC0 recordings, listed with their authors in the app and in `Recorded-Notice.txt`.

Problems and ideas: [Issues](https://github.com/dongyoun/hyperseven-studio/issues) or hypersevenlabs@gmail.com

© 2026-2027 HyperSeven Labs
