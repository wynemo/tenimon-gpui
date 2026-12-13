# Tenimon GPUI patches

The upstream-0.2.2 tag contains the crates.io gpui 0.2.2 release without Cargo's VCS metadata. Run `git diff upstream-0.2.2 -- src` to review all source changes.

- Windows places DirectComposition below native WebView2 child windows, restores keyboard focus on clicks and translates character input for native children.
- Windows uploads scene arrays once per frame and reuses shader resource views across batches to reduce driver memory pressure.
- Windows and macOS clamp image sampling to each atlas tile. Window::paint_image_with_scaled_bounds accepts physical bounds so adjacent screen-sharing tiles meet exactly.
- macOS uses a transparent cursor to hide the local pointer over a shared desktop.
- Grid layout uses explicit f32 literals to avoid compiler warnings.

Tenimon Desktop pins a full commit in its Cargo.toml patch table. Update the revision and Cargo.lock together when adopting changes.
