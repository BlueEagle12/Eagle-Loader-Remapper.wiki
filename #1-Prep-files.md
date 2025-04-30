# GTA Map Import Guide

This guide explains how to prepare and import custom GTA maps using this tool.

## 📁 1. Copy Your Game Files

Place your relevant game directories (e.g., `data`, `models`, etc.) inside the `in/` folder.

For full conversions, you may copy your entire game directory.

![Copying Files](https://github.com/user-attachments/assets/446015e7-e0ed-4d02-85f2-644f266501cf)

---

## 🧹 2. Remove Default San Andreas Map References

Before importing, clean up unnecessary map data. Open your `gta3.dat` file and remove any `IPL` entries that load the default San Andreas map.

This prevents conflicts between your custom content and the original game data.

In this example, we’re removing interior references:

![Removing IPL Entry 1](https://github.com/user-attachments/assets/631c966f-f2e8-49cb-be09-990c5b359a24)  
![Removing IPL Entry 2](https://github.com/user-attachments/assets/285277c7-e3a9-4a49-a252-16ce56ea73e8)  
![Removing IPL Entry 3](https://github.com/user-attachments/assets/7bf62e51-f206-4ce3-a7f1-eca54eca88bc)

---

## 🚀 Final Steps

1. Run the resource on your MTA:SA server.  
2. Rename and copy the generated `out/` folder to a new resource name of your choice.  
3. Start both **Eagle Loader** and your newly outputted resource.  
4. Launch the server and test your map in-game.

📚 For full details on using Eagle Loader, refer to the [official Eagle Loader Wiki](https://github.com/BlueEagle12/MTA-SA---Eagle-Loader/wiki).

---
