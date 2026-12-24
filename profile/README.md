<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.png">
  <img alt="Shoal: give each AI agent its own computer" src="assets/banner-light.png">
</picture>

<p>
  <a href="https://dev.useshoal.com">Website</a> ·
  <a href="https://dev.useshoal.com/docs">Docs</a> ·
  <a href="https://dev.useshoal.com/docs/ways">Ways to use Shoal</a> ·
  <a href="https://github.com/shoalHQ/sdk">SDKs</a> ·
  <a href="https://dev.useshoal.com/changelog">Changelog</a>
</p>

Shoal gives each of your agents its own computer: files, a browser, a database, an inbox and more. The agent keeps the
same computer, so what it did last time is still there next time.

### Two ways to use it

| | |
|---|---|
| **Your agent** | Run the loop yourself, with any model or framework. Shoal serves the computer’s tools over MCP. |
| **Shoal’s agent** | Shoal runs the loop on the computer with your model key. It wakes on mail, calls and schedules, and reports back. |

### Start in a few lines

```python
# pip install useshoal
from shoal import Shoal

async def main():
    shoal = Shoal()  # reads SHOAL_API_KEY
    pc = await shoal.computer("agent-0042")
    server = pc.mcp()  # hand its tools to your agent
```

### SDKs

| Language | Install |
|---|---|
| Python | `pip install useshoal` |
| TypeScript | `npm install @useshoal/sdk` |
| React Native | `npm install @useshoal/react-native` |
| Go | `go get github.com/shoalHQ/sdk/go` |
| Ruby | `gem install useshoal` |
| Rust | `cargo add useshoal` |
| Java | `com.useshoal:shoal` |
| Android | `com.useshoal:shoal-android` |
| PHP | `composer require useshoal/shoal` |
| Swift | `https://github.com/shoalHQ/sdk` |
