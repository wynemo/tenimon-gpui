# Tenimon GPUI 0.3.0

This branch contains the five official crates.io packages patched for Tenimon Desktop. Compare with the upstream-0.3.0 tag to review changes to cursor visibility, WebView2 keyboard focus and image sampling. Each crate carries its own Apache 2.0 license.

GPUI 0.3.0 already places the Windows composition target below child windows, translates native keyboard messages and uploads scene arrays once per frame. Its image API snaps both visible edges to physical pixels.

Pin all five packages to the same revision in Tenimon Desktop. The unmodified gpui_platform dispatcher comes from crates.io.
