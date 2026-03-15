# JPEG Recovery

## 📖 Description
This program recovers JPEG images from a forensic memory card image (`card.raw`) by scanning 512‑byte blocks and detecting JPEG headers. Each recovered file is saved sequentially as `000.jpg`, `001.jpg`, and so on.  

## ⚙️ How to Run
```bash
make recover
./recover card.raw

🧪 Example Output
Recovered files will appear in the same directory:
000.jpg
001.jpg
002.jpg
...

🎯 Skills Learned
• 	File I/O in C
• 	Memory management
• 	Image processing basics
• 	Working with binary data
