# GTA Map Import Guide

This guide explains how to prepare and import custom GTA maps using this tool for use with MTA:SA and Eagle Loader.

---

## 📁 1. Copy Your Game Files

Place your relevant game directories (e.g., `data`, `models`, etc.) inside the `in/` folder.

> 💡 For full conversions, you may copy your entire game directory.

![Copying Files](https://github.com/user-attachments/assets/446015e7-e0ed-4d02-85f2-644f266501cf)

---

## 🧹 2. Remove Default San Andreas Map References

Open your `gta3.dat` file and remove any `IPL` entries referencing the default San Andreas map (e.g., interiors, main map zones, etc.). This prevents conflicts with your custom content.

![Removing IPL Entry 1](https://github.com/user-attachments/assets/631c966f-f2e8-49cb-be09-990c5b359a24)  
![Removing IPL Entry 2](https://github.com/user-attachments/assets/285277c7-e3a9-4a49-a252-16ce56ea73e8)  
![Removing IPL Entry 3](https://github.com/user-attachments/assets/7bf62e51-f206-4ce3-a7f1-eca54eca88bc)

---

## ⚙️ 3. Configure Resource

Open `config.lua` and configure the following:

- `authorName` — your name or team name
- `mapName` — the name you want shown for the map
- `offsetX`, `offsetY` — optional offset for the map position

> ⚠️ If using an offset, keep it within the bounds of **6000x6000 units** to avoid rendering and streaming issues.

---

## 🚀 4. Run and Deploy

1. Run the resource on your MTA:SA server.
2. Rename and copy the generated `out/` folder to a new resource name of your choice.
3. Start both **Eagle Loader** and your newly outputted resource.
4. Launch the server and test your map in-game.

📚 For full usage instructions, see the [Eagle Loader Wiki](https://github.com/BlueEagle12/MTA-SA---Eagle-Loader/wiki).

---

## 📦 5. (Optional) IMG Packaging

If **IMG support is enabled** in your config:

- You must package the output models/textures into three IMG archives:
  - `txd.img`
  - `dff.img`
  - `col.img`
- Place these files inside the `imgs/` folder within your final resource.

> 🧠 These archives must match the structure expected by Eagle Loader and be located correctly for streaming to work.

---

