# Gravity manipulation

Pull applies continuous Rigidbody2D force toward a targeting point, with distance falloff and bounded mass compensation. Reusable collider buffers and a body set support deduplication of compound colliders.

Repel captures muzzle pose and charge on release and executes the queued impulse in FixedUpdate. A directional overlap box selects targets. A read-only executed-shot snapshot synchronizes presentation and patrol response. Pause cancels charge, and drone disruption can reduce output.

## Validation targets

- Light and heavy cargo handling.
- Compound collider deduplication.
- Charge cancellation and pulse/VFX alignment.

These are regression targets, not verified runtime results.
