# Performance & Release Engineering

[Project overview](../README.md) · [Testing](TESTING.md)

## Why this matters

A physics-heavy Unity game can accumulate UI, collision-query, effect and asset-loading overhead. Optimization should preserve game feel and be supported by measurements rather than unverified claims.

## P2 improvements

| Subsystem | Decision |
| --- | --- |
| HUD, radar and markers | Draw read-only IMGUI on Repaint; cache styles and unchanged text measurements |
| Crew dialogue | Cache wrapped dialogue until the line changes |
| Cargo | Maintain an enabled-body registry; compute outline radii from baked geometry without temporary polygons or runtime texture reads |
| VFX | Release CPU pixel buffers after uploading immutable textures; retain read/write only where necessary |
| Title canvas | Construct animated menu only when shown |
| Station artwork | Keep station-specific artwork out of the global UI texture cache |
| Diagnostics | Development-only routine traces and opt-in, bounded frame sampling |

These changes intentionally did not lower game resolution, scrap counts, physics timestep or scene quality. No before/after speedup percentage is claimed because no matched baseline capture was recorded.

## Recorded performance (earlier P2 Development run)

Owner device: Intel Core i5-11400H, NVIDIA RTX 3050 Laptop GPU, approximately 16 GB RAM; Unity 6000.3.27f1; Direct3D12; 1920×1080; vSync enabled; quality 5.

| Recorded stage | Weighted average FPS | Worst full-window p95 frame time |
| --- | ---: | ---: |
| C5 | 140.4 | 7.399 ms |
| Opening field | 138.8 | 7.431 ms |
| Sixth sector (Contract 11) | 137.5 | 7.560 ms |

Rates include captured windows with frames, including partial windows and hitches. Most steady windows approached 144 FPS. The Development capture also contains isolated worst frames of 541–1,720 ms. The owner noted switching focus occasionally; the capture cannot attribute a frame to focus loss, scene loading or simulation. Frame time includes display wait, not measured GPU time. A short session and incomplete process working-set data cannot establish leak-freedom.

The metrics are historical P2 measurements, not a benchmark of the final v1.0.0 package or all PCs.

## Release pipeline

```mermaid
flowchart TD
 A[Clean source and metadata] --> B[Back up campaign saves]
 B --> C[EditMode]
 C --> D[PlayMode]
 D --> E[Development build]
 E --> F[Release build]
 F --> G{Same revision and clean working tree?}
 G -->|Yes| H[Package Release runtime + notices]
 G -->|No| I[Preserve unexpected edits / report diff]
 H --> J[Manifest and SHA-256]
 J --> K[Owner smoke launch and rights review]
```

The pipeline builds Windows x64 using the configured Standalone scripting backend and retains separate build/asset footprint reports. It never packages the Development tools into the public runtime. The P4 QA run had 279 EditMode + 19 PlayMode passes and both builds succeeded. The Release build report total was 289,378,628 bytes (~276 MiB), not the size of the compressed archive.

Unity reserialized one empty YAML value during that run, which intentionally blocked final packaging. The subsequent fix canonicalizes the exact known representation and restores only narrowly checked, unstaged generated noise. Other user edits stay intact. A subsequent QA run passed both source checks and all 298 tests, but packaging exposed an incorrect unconditional IL2CPP runtime requirement. The build report now records the actual backend and the packager validates backend-specific runtime entries before and after archive creation. Final QA run QA-25491-23917 validated the Mono2x Windows runtime and candidate ZIP after all 298 tests, both builds and clean-source checks passed. The owner successfully tested the extracted demo and tagged Portfolio Demo v1.0.0. Asset-license/credits review for wider public distribution remains a separate gate.

## Tradeoffs

- Local physics buffers and registry iteration reduce repeated work but require explicit lifecycle and saturation tests.
- Texture ownership changes may not immediately release Unity-managed allocations; measure repeated transitions.
- Avoid adding speculative pooling or changing collision layers without identifying an actual hotspot.
- Validate Windows Release separately from Development preview. Keep the stable source milestone separate from later commercial features.

Evidence: owner-provided Windows QA reports and P2 Development performance TSV, dated 2026-12-26. The public study summarizes evidence without sharing internal logs or save files.
