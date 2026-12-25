# Hands Take Stage

A seated, hands-only sock puppet theatre for Meta Quest Browser, built with the Immersive Web SDK (WebXR).

**Play:** open https://driedsandwich.github.io/hands-take-stage/ in Quest Browser, press Enter VR, and raise your right hand.

**Try without a headset:** https://driedsandwich.github.io/hands-take-stage/?emu=1&panel=1 runs in a desktop or phone browser with emulated hands and on-screen buttons.

**Share a show:** after you make a take of up to 30 seconds, exit VR and press "Share this take". The show travels inside the link after the `#`, which browsers do not send to a server. Only puppet motion and the script are in the link: no camera view, no audio.

**For AI agents:** [llms.txt](llms.txt) describes the `window.puppetStage` API and URL parameters.

**Status:** entry for the Meta VR Start Developer Competition 2026. So far it has been tested in browser emulation (Meta's Immersive Web Emulation Runtime) and in desktop and phone browsers, not yet on a Quest headset or iPhone Safari.

**Built with:** Immersive Web SDK (MIT), three.js (MIT), and the Immersive Web Emulation Runtime (MIT, loaded only with `?emu=1`). All visuals and sounds are generated in code. Every bundled library and its license text: [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).
