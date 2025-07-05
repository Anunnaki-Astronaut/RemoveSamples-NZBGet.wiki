<html><body>
<!--StartFragment--><html><head></head><body><h1>RemoveSamples-NZBGet Wiki</h1>
<p>Welcome to the comprehensive documentation for RemoveSamples-NZBGet, a modern NZBGet extension for intelligent sample file detection and removal.</p>
<h2>🎯 Overview</h2>
<p>RemoveSamples is a next-generation NZBGet extension that automatically detects and removes sample files and directories before your media managers (Sonarr/Radarr/Lidarr/Prowlarr) process the downloads. Built with modern development practices, it replaces older solutions with advanced detection algorithms and user-friendly configuration.</p>
<h2>🚀 Quick Start</h2>
<ul>
<li><strong><a>Installation Guide</a></strong> - Get up and running in minutes</li>
<li><strong><a>Configuration Reference</a></strong> - Understand all settings</li>
<li><strong><a>Workflow Integration</a></strong> - Optimize your post-processing pipeline</li>
</ul>
<h2>📖 Documentation</h2>
<h3>Getting Started</h3>
<ul>
<li><strong><a>Installation Guide</a></strong> - Step-by-step installation instructions</li>
<li><strong><a>Basic Configuration</a></strong> - Essential settings to get started</li>
<li><strong><a>First Run</a></strong> - What to expect on your first use</li>
</ul>
<h3>Advanced Topics</h3>
<ul>
<li><strong><a>Configuration Reference</a></strong> - Complete settings documentation</li>
<li><strong><a>Detection Logic</a></strong> - How sample detection works</li>
<li><strong><a>Workflow Integration</a></strong> - Integration with Sonarr/Radarr/etc.</li>
<li><strong><a>Performance Tuning</a></strong> - Optimize for your setup</li>
</ul>
<h3>Comparison &amp; Migration</h3>
<ul>
<li><strong><a>vs DeleteSamples.py</a></strong> - Why upgrade from the old script</li>
<li><strong><a>Migration Guide</a></strong> - Switching from other solutions</li>
</ul>
<h3>Troubleshooting &amp; Support</h3>
<ul>
<li><strong><a>Common Issues</a></strong> - Solutions to frequent problems</li>
<li><strong><a>FAQ</a></strong> - Frequently asked questions</li>
<li><strong><a>Debugging</a></strong> - Advanced troubleshooting techniques</li>
<li><strong><a>Getting Help</a></strong> - How to get support</li>
</ul>
<h3>Development</h3>
<ul>
<li><strong><a>Contributing</a></strong> - Help improve RemoveSamples</li>
<li><strong><a>Development Setup</a></strong> - Set up development environment</li>
<li><strong><a>Architecture</a></strong> - Technical implementation details</li>
</ul>
<h2>✨ Key Features</h2>
<h3>Smart Detection</h3>
<ul>
<li><strong>Pattern-based identification</strong> - Multiple filename patterns for comprehensive detection</li>
<li><strong>Size-based filtering</strong> - Configurable thresholds for video and audio files</li>
<li><strong>Directory cleanup</strong> - Removes entire sample directories</li>
</ul>
<h3>Modern Interface</h3>
<ul>
<li><strong>Dropdown configuration</strong> - No more editing configuration files</li>
<li><strong>Real-time feedback</strong> - Clear status messages and logging</li>
<li><strong>Professional integration</strong> - Seamless NZBGet experience</li>
</ul>
<h3>Robust &amp; Reliable</h3>
<ul>
<li><strong>Comprehensive testing</strong> - Full test coverage with automated CI/CD</li>
<li><strong>Error handling</strong> - Graceful handling of edge cases</li>
<li><strong>Performance optimized</strong> - Minimal impact on your system</li>
</ul>
<h2>🆚 Why Choose RemoveSamples?</h2>
<h3>vs DeleteSamples.py (Legacy Script)</h3>

Feature | DeleteSamples.py | RemoveSamples
-- | -- | --
Configuration | Manual file editing | Modern dropdown interface
Directory Removal | ❌ No | ✅ Yes
Extension Format | ❌ Legacy script | ✅ Modern NZBGet extension
Pattern Detection | ❌ Basic | ✅ Advanced multi-pattern
Audio Support | ❌ Limited | ✅ Full configurable support
Testing | ❌ None | ✅ Comprehensive test suite
Maintenance | ❌ Abandoned | ✅ Active development


<p><strong><a>See detailed comparison →</a></strong></p>
<h2>🔧 Quick Configuration</h2>
<pre><code>Extension Settings → RemoveSamples
├── Remove Directories: Yes
├── Remove Files: Yes  
├── Debug: No
├── Video Size Threshold: 150 MB
└── Audio Size Threshold: 2 MB
</code></pre>
<h2>📊 Sample Detection Examples</h2>
<h3>✅ Will Be Removed</h3>
<ul>
<li><code>Movie.Name.2023.sample.mkv</code></li>
<li><code>sample.mp4</code></li>
<li><code>preview_sample.avi</code></li>
<li><code>samples/</code> directory</li>
<li>Video files under size threshold</li>
</ul>
<h3>❌ Will Be Preserved</h3>
<ul>
<li><code>Movie.Name.2023.1080p.mkv</code> (normal size)</li>
<li><code>soundtrack.mp3</code> (no sample pattern)</li>
<li><code>behind-the-scenes.mp4</code> (above threshold)</li>
</ul>
<h2>🛡️ Security &amp; Quality</h2>
<p>RemoveSamples is built with enterprise-grade practices:</p>
<ul>
<li><strong>Automated security scanning</strong> with CodeQL</li>
<li><strong>Dependency vulnerability monitoring</strong> with Dependabot</li>
<li><strong>Comprehensive test coverage</strong> with automated CI/CD</li>
<li><strong>Professional code review</strong> workflow</li>
</ul>
<h2>📞 Support</h2>
<ul>
<li><strong>🐛 Bug Reports:</strong> <a href="https://github.com/Anunnaki-Astronaut/RemoveSamples-NZBGet/issues">GitHub Issues</a></li>
<li><strong>💬 Discussions:</strong> <a href="https://github.com/Anunnaki-Astronaut/RemoveSamples-NZBGet/discussions">GitHub Discussions</a></li>
<li><strong>🔒 Security Issues:</strong> anunnaki.astronaut@machinamindmeld.com</li>
<li><strong>📖 Documentation:</strong> You're here!</li>
</ul>
<h2>🏆 Recognition</h2>
<p><em>Submitted to NZBGet team for inclusion in the official extension repository.</em></p>
<hr>
<p><strong>Ready to get started?</strong> → <strong><a>Installation Guide</a></strong></p></body></html><!--EndFragment-->
</body>
</html># RemoveSamples-NZBGet Wiki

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