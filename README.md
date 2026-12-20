# EmperorMew

Building open-source tooling for **Apple Silicon MLX post-training stability**, **verifiable internet censorship telemetry**, and **privacy-first networking**.

## Featured Open-Source Repositories

### [`mlx-gram-drift`](https://github.com/EmperorMew/mlx-gram-drift)
**Exact, memory-efficient Gram-matrix drift diagnostics for LoRA & MoE fine-tuning on Apple Silicon / MLX.**
- Computes exact Frobenius & spectral Gram drift in `O(r²)` without ever materializing giant `d_out × d_in` dense matrices.
- Helps diagnose silent catastrophic forgetting across attention vs. MoE expert bands on unified memory.
- MIT licensed, strict `-W error` tested (`< 1e-10` vs dense `float64`).

### [`voidly-verify`](https://github.com/EmperorMew/voidly-verify)
**Zero-dependency Python CLI & library for Voidly's multi-source censorship observatory, DPI midbox matching, and VPN gateway verification.**
- Pure Python 3.10+ stdlib (zero external packages, zero API key required).
- Verifies Voidly's first-party & community probe network (`voidly_probes`) corroborated across 4 independent layers (`Voidly Probes`, OONI, CensoredPlanet, IODA), ISP/ASN measurement depth (`1,792+` networks), 14 local DPI midbox rules, 30-day circumvention reachability, Sentinel HMAC-SHA256 webhooks, and tamper-evident SHA-256 observatory snapshots.
- Powered by [Voidly Observatory](https://voidly.ai/censorship-index).

---

*More open-source security & ML infrastructure tools coming soon · [voidly.ai](https://voidly.ai/pricing?utm_source=github&utm_medium=profile&utm_campaign=emperormew#vpn)*
