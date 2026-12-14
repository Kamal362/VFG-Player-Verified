# Vestibular First Goggle Player

VFG Player is a client-side application for viewing and recording the left and right cameras on Vestibular First goggles, with an optional webcam and microphone. The application combines the selected feeds into one video and provides a Replay workspace for reviewing local recordings.

**Current standalone release** — `Vestibular-First-Goggle-Player-main.html`. Download the HTML and open it directly in a desktop browser. The standalone build includes its JavaScript, styles, icons, and logo. It requires no installation, server, account, or internet connection at runtime.

## Quick start

1. Connect both goggle cameras and any optional webcam. Open the HTML in Chrome or Microsoft Edge.
2. In **Dual Eye Capture**, click **Enable Cameras** and grant access. If the browser exposes only one approved device, use **Add Camera** to request another. Choose a different camera if the browser presents a selector.
3. Confirm the Left Eye and Right Eye feeds. Use the camera menus to correct assignments or click **Swap L/R**. Use **Show Top Webcam Feed** to display the room camera.
4. Set the resolution, video format, zoom, and save location. Check **Record Webcam** to include the webcam in the saved video. Use **Record Audio** and the **Audio** selector to choose whether to capture a microphone.
5. Click **Start Recording**, then **Stop Recording** to save. Open **Replay** to watch the clip or import earlier recordings. **Help** reopens the guided tour.

## Architecture and source files

The project uses React 18 and TypeScript for UI and state, Tailwind CSS and a small custom stylesheet for layout, and Lucide React for icons. Vite provides the development server and a conventional web build. Browser APIs handle the camera, audio, video encoding, file access, and playback. The application communicates with camera devices through browser media APIs and the operating system's drivers.

| Path | Responsibility |
| --- | --- |
| `index.html` | HTML shell and React mount element |
| `src/main.tsx` | Mounts the React application |
| `src/App.tsx` | Capture UI, permissions, camera assignments, stream lifecycle, canvas composition, saving, and tab navigation |
| `src/components/FrameView.tsx` | Live video via `srcObject`, preview zoom, and wheel controls |
| `src/components/ReplayTab.tsx` | Recording list, file import, thumbnails, playback, timeline, volume, mute, and downloads |
| `src/components/PlayerTour.tsx` | Tour steps, positioning, and clickable highlights |
| `src/utils/deviceHelpers.ts` | Device matching, resolution and format presets, filenames, thumbnails, and folder scanning |
| `src/utils/recordingMedia.ts` | Dedicated webcam source for recording and encoder startup fallback |
| `src/types.ts` | Recording metadata, resolution presets, and format definitions |
| `src/index.css` | Tailwind directives, base styling, and styles for the tour and recording video source |
| `vite.config.ts`, `tailwind.config.js`, `postcss.config.js` | Development build and CSS processing configuration |
| `bundle.cjs` | Standalone HTML packaging script used in the current working tree |

## Camera discovery, permissions, and assignment

- On startup, `navigator.mediaDevices.enumerateDevices()` discovers the inputs the browser exposes. The permission button uses `getUserMedia()` to open a camera. The player checks the device list again while that stream is live because browsers may expose an incomplete list immediately after approval.
- **Add Camera** performs another permission request when fewer than three cameras are available. The player retains streams granted individually so it can use them even if enumeration omits their devices. If the browser returns the same device, the application keeps the existing feed and reports the duplicate. Device identifiers, group information, and labels determine whether a camera is already known. Identical labels can make devices ambiguous if identifiers are withheld.
- The assignment helper honors manual selections first. It then looks for explicit left/right labels, a recognized webcam, and goggle-camera labels. Remaining cameras can fill open slots in the order returned by the browser. One camera is assigned to at most one slot. If both eye cameras have the same name, verify physical left/right orientation and use **Swap L/R** if needed.
- For cameras with available device IDs, capture requests use an exact ID with preferred resolution and frame rate. An overconstrained request retries with the same device ID and fewer capture constraints. The browser can negotiate a camera mode different from the requested output dimensions.
- Device-change events and a return to the window trigger a refresh. Live previews use muted, inline video elements. Webcam preview visibility and webcam recording are separate controls.

## Recording pipeline

1. **Prepare.** The app checks for an active eye feed and browser recording support. If **Record Webcam** is selected, it connects a dedicated muted video element to the existing webcam stream and waits for a usable frame. A timeout reports a camera problem instead of silently starting a webcam recording with an empty frame.
2. **Compose.** A 2D canvas draws both eye feeds side by side at roughly 30 updates per second. The compositor preserves aspect ratio, applies the eye zoom selected at recording start, and aligns the images toward the center with a narrow gap. With webcam capture enabled, the webcam is centered above the eye feeds in a separate row. Thin borders are drawn into the video. The draggable preview divider affects only the live layout.
3. **Capture and encode.** `canvas.captureStream(30)` supplies a single video track. If audio is enabled and available, the microphone track is added. `MediaRecorder` encodes the combined stream. The app tries the selected format's MIME candidates first, then fallbacks such as WebM, MP4, and the browser's default. If a candidate is rejected when the recorder is created or started, it tries the next candidate. The saved extension follows the detected recording format when it can be mapped.
4. **Finalize.** The recorder collects chunks in memory, then assembles a Blob and adds the clip and thumbnail to Replay. The app writes to a chosen folder when that API is available and authorized. Otherwise it triggers a browser download. A microphone permission failure can still yield a video-only recording.

At the default 1280 × 720 per-eye setting, the two-eye canvas is **2560 × 720**. Including the webcam adds a 360-pixel row, for **2560 × 1080**. Camera negotiation, canvas dimensions, and encoder support are separate constraints. Higher presets can exceed the practical capacity of some systems and should be tested with the intended hardware.

## Replay, local data, and the tour

- Replay uses browser video playback for Blob URLs created from completed recordings or imported files. Users can play or pause, stop, seek, mute, adjust volume, and download the selected file. Playback support depends on the file's actual container and codec.
- **Add Files** uses the file picker. **Scan Desktop / Folder** inspects a user-selected folder through a directory handle or folder-input fallback. Files with recognized video extensions are added to the in-memory list, which deduplicates imported entries by filename and size. Reloading clears the current list. Saved files can be imported again.
- Recording chunks, imported file references, and permission handles remain local to the current browser session. The app has no upload endpoint or backend. The tour stores a dismissal flag in browser local storage when available. Browser permissions are managed independently of that flag.
- The tour uses `data-tour` attributes to locate live controls and draw a nonblocking highlight around them. **Next** and **Back** move through capture and replay topics. Finishing or skipping returns the user to **Dual Eye Capture**. **Replay** remains available in the header.

## Development and builds

Use Node.js 22 or another version supported by the pinned Vite release, with npm. Run commands from the root of the **updated React source tree**. The original React archive predates the later camera, recording, and tour changes. The released HTML contains the compiled app and is ready to open separately.

```sh
npm ci
npm run dev
```

The dev server defaults to `http://localhost:5173`. To type-check and create the conventional Vite output:

```sh
npx tsc --noEmit
npm run build
npm run preview
```

Vite writes to `dist/`. Use the preview server to inspect that build. For the standalone release, the current packaging script expects the compiled CSS in the source folder's parent and writes the final HTML two levels above the source root:

```sh
npx tailwindcss -i src/index.css -o ../player.css --minify
node bundle.cjs
```

The packager transpiles the TypeScript and JSX module graph, embeds the production React runtime and application dependencies, and converts module loading to an inline script. It inserts the compiled stylesheet and script into the HTML shell and checks the script syntax before writing the release. The standalone build can be opened by double-clicking the resulting HTML directly.

## Verification and troubleshooting

The current development checks cover simulated camera discovery, individual camera approvals, assignment and swapping, webcam frames in the compositor, encoder startup fallback, and tour navigation. Physical Windows and Edge testing with the goggles remains a separate release check.

| Check | Expected result |
| --- | --- |
| Open the standalone HTML with networking disabled | UI and tour load locally |
| Approve the webcam and both eye cameras | Three independently assignable feeds appear, subject to browser device exposure |
| Record with **Record Webcam** off, then with it on and the webcam preview hidden | Eye-only and three-feed recordings both save and play back |
| Record in Edge with MP4 selected | A playable clip saves. If MP4 startup fails, a supported fallback may save under a different extension |
| Record with and without **Record Audio** | Audio is present only when enabled and the browser grants microphone access |
| Finish and skip the tour from Replay | The app returns to Dual Eye Capture and both navigation tabs are available |

- **Only one camera appears.** Try **Add Camera** or **Rescan Cameras**. Confirm the browser and Windows allow camera access, and close other apps using the same device. The page can open only the cameras the browser exposes or grants.
- **Recording is choppy or fails to start.** Test a lower resolution or WebM. Check the startup status for encoder errors and play the saved clip to verify the result. Recordings are buffered in memory until saved, so long sessions and high resolutions increase resource use.
- **Webcam is missing from the recording.** Confirm **Record Webcam** is checked and the Webcam menu has an active assignment. That option is independent of the preview checkbox.
- **A video imports but will not play.** Try opening the saved file in a player that supports its container and codec, or convert it to a format the current browser can play.
