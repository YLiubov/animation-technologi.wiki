Welcome to the animation-technologi wiki!

# Rive: a game engine for graphics and interfaces
https://rive.app/

Rive is a platform for creating interactive graphics and animations for games, applications, and interfaces. It brings together tools for both designers and developers, with finished projects saved in a compact `.riv` format that works across various platforms.

## 1. On what technology is the system built?

* Rive: A program for creating motion graphics for games, applications, and websites. It leverages the computer’s graphics processor (GPU) to render visuals rapidly.
* Files: Completed projects are saved in the `.riv` format, while `.rml` serves as a text-based representation—convenient for both programmers and AI.
* Animation commands: Using AnimaScript, you can define how an image moves and reacts. These commands are executed within a separate, secure environment.

## 2. How it is implemented in the DOM

* On a website, Rive places content into a `<canvas>` — think of it as a blank drawing canvas.
* Runtime Rive renders the entire animation within this space, utilizing the graphics chip WebGL2.
* Since the visual elements aren't broken down into a multitude of separate website components, the animation can run more efficiently.

## 3. Is there an API or library to assist with implementation?

**The developers provide official open-source runtimes licensed under the MIT license (with no royalties or fees):**

* For plain JavaScript / TypeScript: The `@rive-app/canvas` or `@rive-app/webgl` package.
* For React: The `@rive-app/react-canvas` library.
* For other frameworks and platforms: Official SDKs for Vue, React Native, Flutter, iOS (Swift), Android (Kotlin), C++, Unity, and Unreal Engine.

## 4. What are the possibilities for implementation

**Rive can be integrated into virtually any digital environment:**

* Websites and Web Apps: From simple animated icons and buttons to interactive websites and browser-based WebGL games.
* No-Code / CMS Platforms: Native support for Webflow, Framer, and Wix Studio.
* Mobile and Desktop Applications: iOS, Android, macOS, Windows, and Linux.
* Game Engines and Consoles: Integration of user interfaces (HUDs/menus) and 2D/3D games in Unity and Unreal Engine, as well as rendering for PS5, Xbox, and Nintendo Switch.
* Embedded Systems and Devices: Automotive dashboards, Smart TVs, and other specialized displays.

## 5. Hosting Capabilities

**Since all animation and logic are contained within a single static **.riv** binary file, you have complete freedom in choosing your hosting solution:**

* Static hosting and CDNs: The `.riv` file can be hosted on **GitHub Pages**, Vercel, Netlify, Cloudflare Pages/R2, or AWS S3.
* Local bundle: The file can be placed directly into the project's assets folder (`/assets/`) within your application or website.
* Rive CDN / Marketplace: You can use direct links to published `.riv` assets from the Rive Community.

## 6. Minimal implementation example (for GitHub Pages)



