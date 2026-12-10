Welcome to the LuX-Engine- wiki!
⚡ LuX Engine — Official Documentation (Wiki)

Welcome to the official Wiki for LuX Engine, a custom modified Friday Night Funkin' engine (fork) built upon the solid foundation of Forever Engine Feather and developed by LuX Crew.

📌 What is LuX Engine?

LuX Engine was created with the goal of combining the lightweight performance, stability, and clean codebase of Forever Engine Feather with modern visual features, extended modding compatibility, and unique interactive OS-level effects.
Current Status: The engine is currently in its Beta Phase (v1.1 DEMO / v1.1.x Patches). It is under active development and will receive frequent updates with new tools, optimizations, and bug fixes.

🛠️ Technical Base: Forever Engine Feather

Unlike bloated FNF engines, LuX Engine uses Forever Engine Feather as its core foundation, inheriting and enhancing its key strengths:
• Optimized Haxe & C++ Performance: Lightweight native compilation designed to maintain smooth and stable FPS even on mid-range or low-end PCs.
• Accurate Input System: Precise note registration, customizable judgements, and full support for Ghost Tapping, Downscroll, and Centered Notefield.
• Clean Architecture: Well-structured HaxeFlixel codebase that makes expanding the engine fast without sacrificing loading speeds.

✨ Exclusive Features of LuX Engine

In addition to keeping everything that makes Forever Engine Feather great, LuX Engine introduces original features that set it apart from any other FNF engine:

1. 🪟 Dynamic Window Borders (Windows DWM API)

LuX Engine interacts directly with the Windows window frame in real time based on your gameplay performance:
• 🔵 Blue: When you are winning and your health bar is high.
• ⚪ White: Neutral / standard state during gameplay.
• 🔴 Red: Visual alert when you are losing and your health enters the danger zone.

2. 🎯 Custom HUD with Centered Score

• The Score, Accuracy, and Misses counter is centered cleanly on screen for quick readability and a distinct visual identity compared to standard engines.
• Built-in Time Bar to track exact song progress in real time.

3. 📂 Modular Folder Modding (packs/) & Extended Compatibility

• Modular packs/ System: Organize characters, songs, and custom assets cleanly without overwriting base game files.
• Psych Engine-Style Character JSON Support: Easily import characters and configurations originally made for Psych Engine directly into Forever Engine Feather.
• HScript (.hx) Scripting Support: Code custom song events, mechanics, and real-time visual effects without recompiling the executable.

🚀 Roadmap (Upcoming Updates)

Since the project is in its Beta Phase, LuX Crew is actively working on the following improvements for upcoming patches and versions:
• [x] Real-time dynamic window border colors synced with the health bar.
• [x] Redesigned HUD featuring a centered score display and time bar.
• [x] Psych-style character .json loading support.
• Native Adobe Animate Texture Atlas (flxanimate) support to render spritemaps piece by piece.
• Additional visual customization toggles in the Options menu.
• Advanced memory cache and GPU management optimizations.

💻 Recommended System Requirements (Windows)

• OS: Windows 10 / Windows 11 (64-bit).
• Processor: Intel Core i5 / i7 or AMD equivalent.
• RAM: 8 GB recommended.
• Graphics: Dedicated GPU (NVIDIA / AMD) or OpenGL-compatible integrated graphics. (Tip: On laptops with hybrid graphics, set the executable to High Performance under Windows Display Settings -> Graphics).

👥 Credits & Development

• Engine Development & Direction: LuX Crew (LuXCrew-OFICIAL)
• Base Engine: Forever Engine Feather (Yoshubs / BeastlyGhost and Forever Engine contributors)
• Original Game: Friday Night Funkin' (The Funkin' Crew)
Found a bug or have a suggestion to improve LuX Engine? Feel free to open an Issue in this repository or leave a comment on our official YouTube channel!