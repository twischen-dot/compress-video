# Video Compress

A simple video compression tool using FFmpeg with H.265 encoding.

## Features

- High compression ratio (up to 90% reduction)
- Maintains good quality for mobile viewing
- Simple command-line interface

## Requirements

- FFmpeg installed (`brew install ffmpeg`)

## Installation

```bash
# Clone the repository
git clone https://github.com/twischen-dot/compress-video.git
cd compress-video

# Make executable
chmod +x compress-video

# Optionally, move to PATH
sudo mv compress-video /usr/local/bin/
```

## Usage

```bash
# Basic usage (recommended for mobile)
./compress-video input.mp4

# Specify output filename
./compress-video input.mp4 output.mp4

# Adjust quality (CRF: 20-high, 25-default, 30-mobile, 35-small)
./compress-video input.mp4 output.mp4 28
```

## CRF Values

| CRF  | Quality     | Use Case            |
|------|-------------|---------------------|
| 20   | High        | Archive backup      |
| 25   | Medium-High | Desktop viewing    |
| 30   | Medium      | Mobile viewing     |
| 35   | Low         | Minimum size       |

## License

MIT
