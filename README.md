🖊️ Screen Share Annotation Tool

A browser-based tool to share your screen and draw annotations in real time using pen, highlighter, and eraser tools — built with React, TypeScript, Redux Toolkit, Redux-Saga, and Webpack.

It demonstrates responsive canvas overlay, state management separation, and robust media handling suitable for production-level applications.

🚀 Setup Instructions
💻 Prerequisites

Make sure you have:

Node.js ≥ 16

npm ≥ 8

A modern browser (Chrome/Edge/Firefox) for screen sharing

🔧 Install Dependencies
git clone https://github.com/jaywadekar18/Screen-share-annotation-tool.git
cd Screen-share-annotation-tool
npm install

▶️ Start Development Server
npm start


Navigate to:

http://localhost:3000


It opens the app with hot-reload during development.

📦 Build for Production
npm run build


This outputs optimized assets under the dist/ directory ready for deployment.

☁ Deploy to Netlify

Push your repository to GitHub.

Create a new site in Netlify.

Set Build command:

npm run build


Set Publish directory:

dist


Add SPA redirect:

/* /index.html 200

🎨 Canvas Layering & Scaling Approach

Drawing over a live screen feed requires precise handling of coordinate spaces and responsive scaling.

📌 Layering Strategy

The UI provides two overlapping layers:

<div class="container">
  <video id="video" />
  <canvas id="overlay" />
</div>


The <video> displays the screen stream.

The <canvas> sits above the video to capture and render annotations.

CSS ensures that both elements share the same size and position:

.container { position: relative; }
video { width: 100%; height: auto; display: block; }
canvas { position: absolute; top: 0; left: 0; }

📐 Proportional Scaling

When the video resizes (browser resize/orientation changes), the canvas must stay aligned and scaled.

This is achieved through:

Normalized Coordinates

Instead of storing pixel values, each stroke point is stored as a normalized percentage of the video dimensions:

normX = offsetX / videoWidth
normY = offsetY / videoHeight


DPI Awareness

To ensure crisp rendering on high-DPI screens:

ctx.setTransform(dpr, 0, 0, dpr, 0, 0);


This scales the canvas internally while keeping drawing coordinates in CSS pixel space.

Accurate Redraw on Resize

On resize:

The canvas adjusts to match the rendered video size,

All normalized points are mapped back to current video dimensions,

This ensures drawings scale proportionally without distortion.

🧠 Key Architectural Decisions
🧩 Separation of Concerns

Redux Toolkit is used to manage declarative UI state:

Selected tool (pen/highlighter/eraser)

Stroke color

Stroke width

Annotation enable/disable

Clear annotations trigger

Redux-Saga manages the screen sharing lifecycle:

Requesting permission via getDisplayMedia

Handling browser-initiated stop events

Dispatching Redux actions on success/error

Canvas drawing logic is encapsulated in a custom hook (useCanvasDrawing), keeping imperative rendering separate from application state.

📦 Why Canvas Doesn’t Store Strokes in Redux

Storing raw strokes in Redux would cause:

Frequent state updates

Performance bottlenecks

Unnecessary re-renders

Instead, strokes are kept in mutable refs inside the drawing hook. Redux only signals intent (e.g., clear canvas) with a version counter (clearVersion) that triggers redraw logic.

🔁 Clear Canvas via Redux

A clear action increments a counter:

clearCanvas(state) { state.clearVersion += 1; }


Canvas hook listens to this and wipes its internal strokes, without mutating Redux state for stroke data.

This keeps state management clean and performant.

🎛 Use of EventChannel for Media Events

redux-saga uses eventChannel to wrap MediaStreamTrack.onended into a Saga signal. This cleanly connects browser events to Redux:

const channel = eventChannel<boolean>(emit => {
  track.addEventListener("ended", () => emit(true));
  return () => track.removeEventListener("ended", handler);
});


This avoids global polling or leaks.

🔧 UI & UX Enhancements

Toolbar fixed at bottom for easy access

Emoji cursor indicators based on tool (e.g., ✏️ for pen, 🧽 for eraser)

Responsive controls for color and width

Clear all annotations button

Touch + mouse input support

📌 Notes & Limitations

Screen sharing requires HTTPS (Netlify provides this by default)

Some mobile browsers may not support getDisplayMedia

Current implementation only supports a single shared screen

🏁 Summary

This repository demonstrates:

✔ Clean separation of state, side effects, and rendering
✔ Scalable, proportional canvas overlay
✔ Responsive and high DPI drawing
✔ Professional architectural decisions
✔ A fully deployable modern frontend tool
