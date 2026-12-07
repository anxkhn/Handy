> **Archived: this fork is no longer maintained.**
>
> Upstream [cjpais/Handy](https://github.com/cjpais/Handy) (v0.10.3+) replaced `transcribe-rs` and `whisper-rs` with `transcribe-cpp` (GGUF/ggml) running natively on Apple Silicon Metal GPU across Whisper, Parakeet, and other models. Because upstream now includes faster native Apple Silicon GPU acceleration out of the box, without extra CoreML encoder downloads or first-run Neural Engine compiles, this CoreML fork is no longer needed.
>
> Use upstream [cjpais/Handy](https://github.com/cjpais/Handy) directly, or [anxkhn/hex](https://github.com/anxkhn/hex) for macOS 26+ Apple Speech (`SpeechAnalyzer`) live streaming on low-RAM Macs.

# Handy (Apple Silicon Optimized Fork)

[![Discord](https://img.shields.io/badge/Discord-%235865F2.svg?style=for-the-badge&logo=discord&logoColor=white)](https://discord.com/invite/WVBeWsNXK4)

**A fork of Handy, extensible speech-to-text app, optimized for Apple Silicon.**

This fork enhances the original [Handy](https://github.com/cjpais/Handy) with Apple Silicon optimizations and Core ML acceleration for faster, more efficient speech transcription on macOS.

## Key Changes in This Fork

### Apple Silicon Optimizations

- **Core ML Encoder Support**: Automatically downloads and uses Core ML encoders for Whisper models on Apple Silicon Macs
- **Enhanced Performance**: Significantly faster transcription when Core ML acceleration is detected
- **Automatic Detection**: Seamlessly falls back to standard processing on Intel Macs or when Core ML is unavailable

### Improved User Experience

- **Default Model**: Changed from "small" to "tiny" model for faster onboarding and testing
- **Faster Downloads**: Smaller default model means quicker initial setup
- **Better Performance**: Core ML acceleration provides near real-time transcription on Apple Silicon

### Technical Improvements

- **Automatic Core ML Download**: Core ML encoders are automatically downloaded alongside Whisper models
- **Enhanced Model Management**: Better handling of Core ML encoder files and extraction
- **Optimized Dependencies**: Updated to latest compatible versions with Apple Silicon support

**Note**: Due to Apple's Core ML restrictions, this fork requires macOS 10.15 or later.

Handy is a cross-platform desktop application built with Tauri (Rust + React/TypeScript) that provides simple, privacy-focused speech transcription. Press a shortcut, speak, and have your words appear in any text field—all without sending your voice to the cloud.

## Why Handy?

Handy was created to fill the gap for a truly open source, extensible speech-to-text tool. As stated on [handy.computer](https://handy.computer):

- **Free**: Accessibility tooling belongs in everyone's hands, not behind a paywall
- **Open Source**: Together we can build further. Extend Handy for yourself and contribute to something bigger
- **Private**: Your voice stays on your computer. Get transcriptions without sending audio to the cloud
- **Simple**: One tool, one job. Transcribe what you say and put it into a text box

Handy isn't trying to be the best speech-to-text app—it's trying to be the most forkable one.

## How It Works

1. **Press** a configurable keyboard shortcut to start/stop recording (or use push-to-talk mode)
2. **Speak** your words while the shortcut is active
3. **Release** and Handy processes your speech using Whisper
4. **Get** your transcribed text pasted directly into whatever app you're using

The process is entirely local:

- Silence is filtered using VAD (Voice Activity Detection) with Silero
- Transcription uses your choice of models:
  - **Whisper models** (Tiny/Base/Small/Medium) with GPU acceleration when available
    - **Tiny** (default) - Fastest model, perfect for testing and quick transcriptions
    - **Base/Small/Medium** - Higher accuracy models for more precise results
    - **Core ML Acceleration** (macOS Apple Silicon) - Automatically downloads and uses Core ML encoders for faster processing
  - **Parakeet V3** - CPU-optimized model with excellent performance and automatic language detection
- Works on Windows, macOS, and Linux

## Quick Start

### Installation

1. Download the latest release from the [releases page](https://github.com/cjpais/Handy/releases) or the [website](https://handy.computer)
2. Install the application following platform-specific instructions
3. Launch Handy and grant necessary system permissions (microphone, accessibility)
4. Configure your preferred keyboard shortcuts in Settings
5. Start transcribing!

### Development Setup

For detailed build instructions including platform-specific requirements, see [BUILD.md](BUILD.md).

## Architecture

Handy is built as a Tauri application combining:

- **Frontend**: React + TypeScript with Tailwind CSS for the settings UI
- **Backend**: Rust for system integration, audio processing, and ML inference
- **Core Libraries**:
  - `whisper-rs`: Local speech recognition with Whisper models
  - `transcription-rs`: CPU-optimized speech recognition with Parakeet models
  - `cpal`: Cross-platform audio I/O
  - `vad-rs`: Voice Activity Detection
  - `rdev`: Global keyboard shortcuts and system events
  - `rubato`: Audio resampling

### Debug Mode

Handy includes an advanced debug mode for development and troubleshooting. Access it by pressing:

- **macOS**: `Cmd+Shift+D`
- **Windows/Linux**: `Ctrl+Shift+D`

## Known Issues & Current Limitations

This project is actively being developed and has some [known issues](https://github.com/cjpais/Handy/issues). We believe in transparency about the current state:

### Platform Support

- **macOS 10.15+ (both Intel and Apple Silicon, optimized for Apple Silicon)**
- **x64 Windows**
- **x64 Linux**

### System Requirements/Recommendations

The following are recommendations for running Handy on your own machine. If you don't meet the system requirements, the performance of the application may be degraded. We are working on improving the performance across all kinds of computers and hardware.

**For Whisper Models:**

- **macOS**: M series Mac (with Core ML acceleration), Intel Mac
  - **Apple Silicon**: Automatic Core ML encoder download and acceleration for faster performance
  - **Intel Macs**: Standard processing with GPU acceleration when available
- **Windows**: Intel, AMD, or NVIDIA GPU
- **Linux**: Intel, AMD, or NVIDIA GPU
  - Ubuntu 22.04, 24.04

**For Parakeet V3 Model:**

- **CPU-only operation** - runs on a wide variety of hardware
- **Minimum**: Intel Skylake (6th gen) or equivalent AMD processors
- **Performance**: ~5x real-time speed on mid-range hardware (tested on i5)
- **Automatic language detection** - no manual language selection required

### How to Contribute

1. **Check existing issues** at [github.com/cjpais/Handy/issues](https://github.com/cjpais/Handy/issues)
2. **Fork the repository** and create a feature branch
3. **Test thoroughly** on your target platform
4. **Submit a pull request** with clear description of changes
5. **Join the discussion** - reach out at [contact@handy.computer](mailto:contact@handy.computer)

The goal is to create both a useful tool and a foundation for others to build upon—a well-patterned, simple codebase that serves the community.

## Sponsors

<div align="center">
  We're grateful for the support of our sponsors who help make Handy possible:
  <br><br>
  <a href="https://wordcab.com">
    <img src="sponsor-images/wordcab.png" alt="Wordcab" width="120" height="120">
  </a>
  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
  <a href="https://github.com/epicenter-so/epicenter">
    <img src="sponsor-images/epicenter.png" alt="Epicenter" width="120" height="120">
  </a>
</div>

## Related Projects

- **[Handy CLI](https://github.com/cjpais/handy-cli)** - The original Python command-line version
- **[handy.computer](https://handy.computer)** - Project website with demos and documentation

## License

MIT License - see [LICENSE](LICENSE) file for details.

## Acknowledgments

- **Whisper** by OpenAI for the speech recognition model
- **whisper.cpp and ggml** for amazing cross-platform whisper inference/acceleration
- **Silero** for great lightweight VAD
- **Tauri** team for the excellent Rust-based app framework
- **Community contributors** helping make Handy better

---

_"Your search for the right speech-to-text tool can end here—not because Handy is perfect, but because you can make it perfect for you."_
