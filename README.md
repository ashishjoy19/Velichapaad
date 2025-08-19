

---

# 🌌 Velichapaad - Interactive Light Painting Mchine

An experimental **CNC-based light painting machine** that transforms **hand-drawn sketches** into glowing artworks using a **CoreXY motion system** and **wireless LED end effector**.
This project blends **CNC precision, real-time interaction, and creative expression** — a new genre of interactive digital signage.

---

## ✨ Features

* 🖊️ **Sketch to Light** – Draw on a tablet, and watch your strokes turn into glowing paths in real time.
* ⚡ **CoreXY CNC Motion** – Smooth, precise motion system for fluid light trails.
* 📡 **Wireless LED End Effector** – Powered by **Seeed Studio XIAO ESP32-C6** with **ESP-NOW**, eliminating cable drag.
* 🎨 **Long Exposure Magic** – Captures stunning **light paintings** via camera and software sync.
* 🚀 **Applications** – Photo kiosks, interactive branding, creative installations, and experimental art.

---

## 🛠️ Hardware Used

* **CoreXY CNC Frame** (custom-built)
* **ESP32 CNC Controller**
* **Seeed Studio XIAO ESP32-C6 (x2)**

  * One for CNC ↔ wireless bridge
  * One for LED end effector
* **WS2812B LED Strip**
* **Drawing Tablet + Camera Interface**

---

## 🧩 How It Works

1. User draws on the **tablet interface**.
2. Artwork is converted into **G-code** in real-time.
3. CNC CoreXY executes the path.
4. Wireless LED end effector paints glowing trails.
5. Camera captures the **light painting** in long exposure.

---

## 📸 Demo

(Insert GIFs / images of the machine + final light paintings here)

---

## 🚀 Getting Started

### Prerequisites

* Arduino IDE / PlatformIO
* ESP32 board support installed
* Python (for G-code processing & camera sync)

### Installation

```bash
git clone https://github.com/<your-username>/interactive-light-signage-cnc.git
cd interactive-light-signage-cnc
```

### Upload Code

1. Flash **XIAO ESP32-C6 (CNC Bridge)** with `/firmware/xiao_bridge/`
2. Flash **XIAO ESP32-C6 (LED End Effector)** with `/firmware/led_effector/`
3. Flash **ESP32 CNC Controller** with `/firmware/cnc_controller/`

---

## 🌍 Applications

* **Photo Kiosks** – Interactive souvenirs with glowing art.
* **Advertising Campaigns** – Brand messages as living light paintings.
* **Creative Installations** – Experimental art merging CNC + IoT.
* **Digital Signage** – A futuristic take on storytelling with light.

---

## 🙌 Acknowledgments

Built with ❤️ using:

* **Seeed Studio XIAO ESP32-C6**
* **ESP-NOW protocol**
* **WS2812B LEDs**
* **CoreXY CNC mechanics**

---



👉 Would you like me to also **make a clean folder structure suggestion** (like `firmware/`, `hardware/`, `docs/`, etc.) so your repo looks professional from the start?
