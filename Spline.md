# [Spline](https://spline.design/)

**is a web-based 3D and 2D design tool created for the rapid development of interactive graphic content directly within a browser. It enables designers and developers to create 3D elements and seamlessly integrate them into websites, mobile applications, or game interfaces.**

## 1. On what technology is the system built?

* **Graphics Engine and Rendering:** Spline is a tool for creating interactive 3D and 2D content in real time. In a web environment, rendering is powered by modern web graphics technologies: **WebGPU** and **WebGL**.
* **Native Platforms:** For the Apple ecosystem, the system utilizes a native renderer based on **Apple Metal**, while for Android, it relies on **Vulkan**.
* **AI Integration:** The system supports advanced collaboration with AI agents via the **Spline MCP** protocol, enabling the generation and editing of 3D scenes through text prompts.

## 2. How it is implemented in the DOM

* In a web environment, a Spline scene can be embedded via a standard **<canvas>** element or using a custom web component, **<spline-viewer>**.
* Graphic rendering via WebGL/WebGPU takes place within a canvas element, allowing for the display of complex, interactive 3D graphics with high performance, without overloading the DOM tree with individual nodes.

## 3. Is there an API or library to assist with implementation?

**Yes, official runtimes and SDKs are available to developers for various platforms:**

* **JavaScript / TypeScript:** Official **@splinetool/runtime** package (Spline API).
* **React:** **@splinetool/react-spline** library for using 3D scenes directly as React components.
* **Mobile Development:** Official SDKs for **SwiftUI** (iOS) and **Jetpack Compose** (Android).

## 4. Implementation possibilities

**Spline allows for the integration of 3D graphics into the following types of projects**

* **Websites and Web Apps:** Interactive 3D hero sections, product viewers, gamified elements, and interfaces[1][7].
* **No-Code and CMS:** Direct integration into website builders such as **Webflow**[8].
* **Mobile Apps:** Use within native iOS and Android applications, with the ability to generate Xcode projects or APK / App Bundle builds.

## 5. Hosting Options

**Spline offers both cloud-based and self-hosted options:**

* **Spline Cloud / Embed:** You can publish a scene directly via the Spline Cloud by obtaining a public link or an embed code.
* **Self-hosting:** You can export the scene’s code and files and host them on your own platform, such as **GitHub Pages**, Vercel, Netlify, or AWS S3.




