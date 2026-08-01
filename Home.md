<html>
<body>
<!--StartFragment--><html><head></head><body><p><img src="https://raw.githubusercontent.com/gtalbig/pico-w-guide/main/images/banner.png" alt="Raspberry Pi Pico W"></p>
&lt;div align="center"&gt;
<p><strong>A practical guide to the Raspberry Pi Pico W — from first flash to a Wi-Fi–connected board.</strong></p>
&lt;/div&gt;
<blockquote>
<p>[!NOTE]
This is an independent community guide. It is not affiliated with or endorsed by Raspberry Pi Ltd.</p>
</blockquote>
<hr>
<h2>On This Page</h2>
<ol>
<li><a href="https://claude.ai/chat/2b0805f1-274a-455f-972e-4ff01697e6f7#where-to-start">Where to Start</a></li>
<li><a href="https://claude.ai/chat/2b0805f1-274a-455f-972e-4ff01697e6f7#the-guide">The Guide</a></li>
<li><a href="https://claude.ai/chat/2b0805f1-274a-455f-972e-4ff01697e6f7#video-walkthrough">Video Walkthrough</a></li>
<li><a href="https://claude.ai/chat/2b0805f1-274a-455f-972e-4ff01697e6f7#downloads">Downloads</a></li>
<li><a href="https://claude.ai/chat/2b0805f1-274a-455f-972e-4ff01697e6f7#contact">Contact</a></li>
</ol>
<hr>
<h2>Where to Start</h2>
<p>If the board is new to you, follow the pages in order — each one builds on the last.</p>
<pre><code class="language-mermaid">flowchart LR
    A["Meet the&lt;br/&gt;Pico W"] --&gt; B["Working with&lt;br/&gt;MicroPython"]
    B --&gt; C["Installing&lt;br/&gt;MicroPython"]
    C --&gt; D["Blinking&lt;br/&gt;the LED"]
    D --&gt; E["Connecting&lt;br/&gt;to Wi-Fi"]
    E --&gt; F["Pinout&lt;br/&gt;Reference"]
    style A fill:#C8264E,stroke:#fff,color:#fff
    style B fill:#C8264E,stroke:#fff,color:#fff
    style C fill:#0891B2,stroke:#fff,color:#fff
    style D fill:#0891B2,stroke:#fff,color:#fff
    style E fill:#0891B2,stroke:#fff,color:#fff
    style F fill:#059669,stroke:#fff,color:#fff
</code></pre>
<hr>
<h2>The Guide</h2>

Page | What it covers
-- | --
[[Meet the Pico W]] | What the board is and where it fits
[[Working with MicroPython]] | How your code runs on the chip
[[Installing MicroPython]] | Flashing firmware onto a new board
[[Blinking the Onboard LED]] | Writing and running your first program
[[Connecting to Wi-Fi]] | Joining the board to a wireless network
[[Pinout and Specifications]] | Pins, specifications, and electrical limits


<hr>
<h2>Contact</h2>
&lt;div align="center"&gt;
<p><a href="mailto:gtal5555@gmail.com?subject=Pico%20W%20Guide"><img src="https://img.shields.io/badge/Email-gtal5555@gmail.com-C8264E?style=for-the-badge&amp;logo=maildotru&amp;logoColor=white" alt="Email"></a></p>
<p><strong><a href="mailto:gtal5555@gmail.com?subject=Pico%20W%20Guide">gtal5555@gmail.com</a></strong> · Guy Tal</p>
&lt;/div&gt;</body></html><!--EndFragment-->
</body>
</html>![Raspberry Pi Pico W](https://raw.githubusercontent.com/gtalbig/pico-w-guide/main/images/banner.png)

<div align="center">

**A practical guide to the Raspberry Pi Pico W — from first flash to a Wi-Fi–connected board.**

</div>

> [!NOTE]
> This is an independent community guide. It is not affiliated with or endorsed by Raspberry Pi Ltd.

---

## On This Page

1. [[Where to Start](https://claude.ai/chat/2b0805f1-274a-455f-972e-4ff01697e6f7#where-to-start)](#where-to-start)
2. [[The Guide](https://claude.ai/chat/2b0805f1-274a-455f-972e-4ff01697e6f7#the-guide)](#the-guide)
3. [[Video Walkthrough](https://claude.ai/chat/2b0805f1-274a-455f-972e-4ff01697e6f7#video-walkthrough)](#video-walkthrough)
4. [[Downloads](https://claude.ai/chat/2b0805f1-274a-455f-972e-4ff01697e6f7#downloads)](#downloads)
5. [[Contact](https://claude.ai/chat/2b0805f1-274a-455f-972e-4ff01697e6f7#contact)](#contact)

---

## Where to Start

If the board is new to you, follow the pages in order — each one builds on the last.

```mermaid
flowchart LR
    A["Meet the<br/>Pico W"] --> B["Working with<br/>MicroPython"]
    B --> C["Installing<br/>MicroPython"]
    C --> D["Blinking<br/>the LED"]
    D --> E["Connecting<br/>to Wi-Fi"]
    E --> F["Pinout<br/>Reference"]
    style A fill:#C8264E,stroke:#fff,color:#fff
    style B fill:#C8264E,stroke:#fff,color:#fff
    style C fill:#0891B2,stroke:#fff,color:#fff
    style D fill:#0891B2,stroke:#fff,color:#fff
    style E fill:#0891B2,stroke:#fff,color:#fff
    style F fill:#059669,stroke:#fff,color:#fff
```

---

## The Guide

| Page | What it covers |
|------|----------------|
| [[Meet the Pico W]] | What the board is and where it fits |
| [[Working with MicroPython]] | How your code runs on the chip |
| [[Installing MicroPython]] | Flashing firmware onto a new board |
| [[Blinking the Onboard LED]] | Writing and running your first program |
| [[Connecting to Wi-Fi]] | Joining the board to a wireless network |
| [[Pinout and Specifications]] | Pins, specifications, and electrical limits |

> [!TIP]
> Every page links to the next, and the sidebar on the right stays with you throughout.

---

## Video Walkthrough

The full flash → blink → connect flow, start to finish.

<div align="center">

[![Watch the Pico W walkthrough](https://raw.githubusercontent.com/gtalbig/pico-w-guide/main/images/video-thumbnail.png)](https://www.youtube.com/watch?v=jyfxGpDIYdk)

▶ **[[Watch on YouTube](https://www.youtube.com/watch?v=jyfxGpDIYdk)](https://www.youtube.com/watch?v=jyfxGpDIYdk)**

</div>

---

## Downloads

| File | Format | Description |
|------|:------:|-------------|
| [`[blink.py](https://github.com/gtalbig/pico-w-guide/blob/main/files/blink.py)`](https://github.com/gtalbig/pico-w-guide/blob/main/files/blink.py) | Python | Onboard-LED blink program |
| [`[wifi_connect.py](https://github.com/gtalbig/pico-w-guide/blob/main/files/wifi_connect.py)`](https://github.com/gtalbig/pico-w-guide/blob/main/files/wifi_connect.py) | Python | Minimal Wi-Fi connection script |
| [[Pico W Quick Reference](https://github.com/gtalbig/pico-w-guide/raw/main/files/Pico-W-Quick-Reference.pdf)](https://github.com/gtalbig/pico-w-guide/raw/main/files/Pico-W-Quick-Reference.pdf) | PDF | One-page printable reference |

---

## Contact

<div align="center">

[![Email](https://img.shields.io/badge/Email-[gtal5555@gmail.com](mailto:gtal5555@gmail.com?subject=Pico%20W%20Guide)-C8264E?style=for-the-badge&logo=maildotru&logoColor=white)](mailto:gtal5555@gmail.com?subject=Pico%20W%20Guide)

**[gtal5555@gmail.com](mailto:gtal5555@gmail.com?subject=Pico%20W%20Guide)** · Guy Tal

</div>