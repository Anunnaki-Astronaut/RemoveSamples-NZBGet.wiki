# RemoveSamples-NZBGet Wiki

Welcome to the comprehensive documentation for RemoveSamples-NZBGet, a modern NZBGet extension for intelligent sample file detection and removal.

## 🎯 Overview

RemoveSamples is a next-generation NZBGet extension that automatically detects and removes sample files and directories before your media managers (Sonarr/Radarr/Lidarr/Prowlarr) process the downloads. Built with modern development practices, it replaces older solutions with advanced detection algorithms and user-friendly configuration.

## 🚀 Quick Start

- **[Installation Guide](Installation-Guide)** - Get up and running in minutes
- **[Configuration Reference](Configuration-Reference)** - Understand all settings
- **[Workflow Integration](Workflow-Integration)** - Optimize your post-processing pipeline

## 📖 Documentation

### Getting Started
- **[Installation Guide](Installation-Guide)** - Step-by-step installation instructions
- **[Basic Configuration](Basic-Configuration)** - Essential settings to get started
- **[First Run](First-Run)** - What to expect on your first use

### Advanced Topics
- **[Configuration Reference](Configuration-Reference)** - Complete settings documentation
- **[Detection Logic](Detection-Logic)** - How sample detection works
- **[Workflow Integration](Workflow-Integration)** - Integration with Sonarr/Radarr/etc.
- **[Performance Tuning](Performance-Tuning)** - Optimize for your setup

### Comparison & Migration
- **[vs DeleteSamples.py](Comparison-DeleteSamples)** - Why upgrade from the old script
- **[Migration Guide](Migration-Guide)** - Switching from other solutions

### Troubleshooting & Support
- **[Common Issues](Common-Issues)** - Solutions to frequent problems
- **[FAQ](FAQ)** - Frequently asked questions
- **[Debugging](Debugging)** - Advanced troubleshooting techniques
- **[Getting Help](Getting-Help)** - How to get support

### Development
- **[Contributing](Contributing)** - Help improve RemoveSamples
- **[Development Setup](Development-Setup)** - Set up development environment
- **[Architecture](Architecture)** - Technical implementation details

## ✨ Key Features

### Smart Detection
- **Pattern-based identification** - Multiple filename patterns for comprehensive detection
- **Size-based filtering** - Configurable thresholds for video and audio files
- **Directory cleanup** - Removes entire sample directories

### Modern Interface
- **Dropdown configuration** - No more editing configuration files
- **Real-time feedback** - Clear status messages and logging
- **Professional integration** - Seamless NZBGet experience

### Robust & Reliable
- **Comprehensive testing** - Full test coverage with automated CI/CD
- **Error handling** - Graceful handling of edge cases
- **Performance optimized** - Minimal impact on your system

## 🆚 Why Choose RemoveSamples?

### vs DeleteSamples.py (Legacy Script)
| Feature | DeleteSamples.py | RemoveSamples |
|---------|-----------------|---------------|
| **Configuration** | Manual file editing | Modern dropdown interface |
| **Directory Removal** | ❌ No | ✅ Yes |
| **Extension Format** | ❌ Legacy script | ✅ Modern NZBGet extension |
| **Pattern Detection** | ❌ Basic | ✅ Advanced multi-pattern |
| **Audio Support** | ❌ Limited | ✅ Full configurable support |
| **Testing** | ❌ None | ✅ Comprehensive test suite |
| **Maintenance** | ❌ Abandoned | ✅ Active development |

**[See detailed comparison →](Comparison-DeleteSamples)**

## 🔧 Quick Configuration

```
Extension Settings → RemoveSamples
├── Remove Directories: Yes
├── Remove Files: Yes  
├── Debug: No
├── Video Size Threshold: 150 MB
└── Audio Size Threshold: 2 MB
```

## 📊 Sample Detection Examples

### ✅ Will Be Removed
- `Movie.Name.2023.sample.mkv`
- `sample.mp4` 
- `preview_sample.avi`
- `samples/` directory
- Video files under size threshold

### ❌ Will Be Preserved  
- `Movie.Name.2023.1080p.mkv` (normal size)
- `soundtrack.mp3` (no sample pattern)
- `behind-the-scenes.mp4` (above threshold)

## 🛡️ Security & Quality

RemoveSamples is built with enterprise-grade practices:
- **Automated security scanning** with CodeQL
- **Dependency vulnerability monitoring** with Dependabot  
- **Comprehensive test coverage** with automated CI/CD
- **Professional code review** workflow

## 📞 Support

- **🐛 Bug Reports:** [[GitHub Issues](https://github.com/Anunnaki-Astronaut/RemoveSamples-NZBGet/issues)](https://github.com/Anunnaki-Astronaut/RemoveSamples-NZBGet/issues)
- **💬 Discussions:** [[GitHub Discussions](https://github.com/Anunnaki-Astronaut/RemoveSamples-NZBGet/discussions)](https://github.com/Anunnaki-Astronaut/RemoveSamples-NZBGet/discussions)
- **🔒 Security Issues:** anunnaki.astronaut@machinamindmeld.com
- **📖 Documentation:** You're here!

## 🏆 Recognition

*Submitted to NZBGet team for inclusion in the official extension repository.*

---

**Ready to get started?** → **[Installation Guide](Installation-Guide)**