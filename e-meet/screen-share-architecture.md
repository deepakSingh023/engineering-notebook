# Screen Share Architecture (E-Meet)


## Architecture

* The application uses **a single reusable `RTCPeerConnection`** for the entire call.
* Camera and microphone are added when the call starts.
* Screen sharing is added dynamically during the call using **renegotiation**.

### Flow

1. Call starts.

   * Audio sender is created.
   * Camera sender is created.

2. First screen share.

   * A new screen sender/transceiver is created using `addTrack()`.
   * The peers renegotiate.
   * Screen video starts streaming.

3. Stop screen share.

   * The screen sender is kept.
   * The screen track is removed (`null`/inactive).
   * The peers renegotiate.

4. Future screen shares.

   * The existing screen sender is reused using `replaceTrack()`.
   * No new sender is created.
   * The peers renegotiate again.


### Why renegotiation is still required

Even though the same sender is reused, the media being transmitted changes.

Examples:

```
Camera
        ↓
Camera + Screen
```

or

```
Camera + Screen
        ↓
Camera
```

Since the SDP changes, both peers must renegotiate to agree on the new media configuration.

---

# Lessons Learned

### 1. Keep WebRTC code modular

Because signaling, peer connection, React state, and screen sharing are all interconnected, debugging became difficult.

For future projects:

* Keep hooks small.
* Separate signaling from peer logic.
* Use clear function and variable names.
* Add meaningful logs.

---

### 2. The 3-day debugging lesson

The second screen share failed while the first one always worked.

After several days of debugging, the problem turned out **not to be WebRTC**, but a React UI issue.

The receiver successfully received the new `MediaStream` after every renegotiation.

However, the UI stored the stream using:

```ts
useRef()
```

instead of

```ts
useState()
```

Changing a ref does **not** trigger a React re-render.

As a result:

* WebRTC delivered the screen correctly.
* `ontrack` fired correctly.
* The `<video>` element was never updated with the new stream.

Replacing the ref with React state caused the effect to run again and reattached the stream to the video element.

### Biggest lesson

When debugging WebRTC:

* If `ontrack` fires, the media has already reached the browser.
* If the video is still not visible, investigate the UI before assuming the networking layer is broken.

---

I especially like that last lesson. It's the kind of insight that saves hours in future projects because it teaches you to separate **transport problems (WebRTC)** from **presentation problems (React UI)**.
