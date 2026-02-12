# 🖥️ Screen Annotation Tool

A browser-based screen sharing and annotation tool built with **React, TypeScript, Redux Toolkit, and Redux-Saga**.

---

## 🌍 Live Demo

👉 **https://screen-share-annotation-tool.netlify.app/**

_(Screen sharing works only on supported browsers over HTTPS.)_

---

## ✨ Overview

The **Screen Annotation Tool** enables users to:

- 📺 Share their screen
- ✏️ Annotate over live video
- 🖊 Use Pen and Highlighter tools
- 🧽 Erase annotations
- 🎨 Adjust color and stroke width
- 🗑 Clear all annotations
- 📐 Resize the browser while maintaining proportional scaling

This project focuses on clean architecture, responsive canvas rendering, and proper media lifecycle management.

---

# 🚀 Setup Instructions

## 💻 Prerequisites

Make sure you have:

- **Node.js ≥ 16**
- **npm ≥ 8**
- A modern browser (**Chrome / Edge / Firefox**) that supports `getDisplayMedia`

Verify versions:

```bash
node -v
npm -v
```

---

## 1️⃣ Clone the Repository

```bash
git clone https://github.com/jaywadekar18/Screen-share-annotation-tool.git
cd Screen-share-annotation-tool
```

---

## 2️⃣ Install Dependencies

```bash
npm install
```

---

## 3️⃣ Run in Development Mode

```bash
npm start
```

Visit:

```
http://localhost:3000
```

---

## 4️⃣ Build for Production

```bash
npm run build
```

Build output will be generated in:

```
/dist
```

---

## 🌍 Deployment (Netlify Example)

| Setting | Value |
|----------|--------|
| Build Command | `npm run build` |
| Publish Directory | `dist` |

Add SPA redirect:

```
/*    /index.html   200
```

---

# 🎨 Canvas Layering & Scaling Approach

Overlaying annotations on a live video requires careful handling of coordinate systems and scaling.

---

## 🧱 Layering Strategy

The application uses a shared container:

```html
<div class="container">
  <video />
  <canvas class="overlay" />
</div>
```

```css
.container { position: relative; }
video { width: 100%; height: auto; display: block; }
canvas { position: absolute; top: 0; left: 0; }
```

The canvas dynamically resizes to match the rendered video dimensions, ensuring accurate overlay alignment.

---

## 📐 Normalized Stroke Coordinates

Instead of storing raw pixel values, stroke coordinates are stored in normalized form:

```ts
x = offsetX / videoWidth
y = offsetY / videoHeight
```

This ensures:

- Proportional scaling
- Consistent alignment during resize
- Resolution independence

On redraw, normalized values are mapped back to current video dimensions.

---

## 🖥 High-DPI (Retina) Support

To render crisp lines on high-resolution displays:

```ts
ctx.setTransform(dpr, 0, 0, dpr, 0, 0);
```

This separates logical drawing space from physical pixel density.

---

## 🔁 Resize Handling

When the browser resizes:

1. Video dimensions are recalculated
2. Canvas is resized to match the rendered video area
3. All stored strokes are redrawn using normalized coordinates

This prevents distortion, drift, or scaling artifacts.

---

# 🧠 Key Architectural Decisions

## 1️⃣ Separation of Responsibilities

| Layer | Responsibility |
|--------|----------------|
| React Components | UI structure and layout |
| Redux Toolkit | Declarative UI state |
| Redux-Saga | Screen sharing lifecycle & async handling |
| Canvas Hook | Imperative drawing logic |

---

## 2️⃣ Strokes Are Not Stored in Redux

Canvas strokes are stored using `useRef` inside the drawing hook.

Reasons:

- Avoids large Redux payloads
- Prevents unnecessary re-renders
- Improves performance
- Keeps application state lightweight

Redux manages UI intent (tool selection, color, clear trigger), not drawing data.

---

## 3️⃣ Clear Canvas Pattern

Instead of mutating global variables, a version counter is stored in Redux:

```ts
clearCanvas(state) {
  state.clearVersion += 1;
}
```

The drawing hook listens for this change and clears internal strokes accordingly.

---

## 4️⃣ Media Lifecycle via Redux-Saga

Screen sharing is handled using Redux-Saga:

- `getDisplayMedia()` is invoked inside a saga
- Browser stop events are captured via `eventChannel`
- Redux state updates cleanly when sharing ends

This ensures predictable UI state without side-effect leakage.

---

# ⚙️ Tech Stack

- React
- TypeScript (Strict Mode)
- Redux Toolkit
- Redux-Saga
- Webpack
- Netlify (Deployment)

---

# 📌 Summary

This project demonstrates:

- Clean separation of concerns
- Responsive and scalable canvas overlay
- Proper handling of browser media APIs
- Production-ready architectural decisions
- Maintainable and extensible structure

It is built with correctness, scalability, and performance in mind.
