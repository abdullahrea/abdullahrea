### Abdullah Rehan

19-year-old iOS, Backend & ML Engineer based in Lahore, Pakistan (working remote worldwide).

I like building real apps, backends, and ML pipelines end-to-end and shipping fast.

---

### Things I Built

**CalVance** ([App Store](https://apps.apple.com/us/app/calvance/id6784618871) · [calvance.online](https://calvance.online))  
AI nutrition and fitness tracking iOS app built with SwiftUI, Supabase, PostgreSQL, and RevenueCat. Includes AI meal photo macro logging, USDA and Open Food Facts barcode scanning, offline-first sync, Curve25519 + AES-256-GCM encrypted multiplayer duels, a React/Vite web app, and a TypeScript admin panel.

**Dosea**  
Native SwiftUI (iOS 17 to 26, Liquid Glass) GLP-1 medication and nutrition tracker with a pharmacokinetic medication level-curve engine, injection-site rotation tracking, two-way Apple HealthKit sync, 90-day Doctor PDF and CSV/JSON exports, and live Supabase Edge Functions tested by XCTest and a 40-check Python E2E suite.

**Save Human**  
Civic iOS app (SwiftUI + Supabase PostGIS) helping locate verified blood banks and oncology care across Pakistan with walkable geodesic isochrones (under 500m / 1km / 2km) and live 8-blood-group shortage alerts.

---

### ML & Backend Systems

**Neural Video Restoration & Multi-GPU Pipeline**  
- Fine-tuned custom PyTorch NAFNet generator and discriminator checkpoints across a 3-stage cosine learning-rate curriculum on Colab T4 GPUs using mined motion pairs and synthetic matte packs synced via HuggingFace.
- Built a multi-stage computer vision pipeline combining calibrated inverse-alpha matting, ProPainter + RAFT optical-flow inpainting, YuNet ONNX face detection, and YOLOv8 + EasyOCR scene and pose tracking across 720p to 4K video (<2.6 outside-mask MAE).
- Wrote a crash-resumable SQLite GPU orchestrator keeping neural weights resident in VRAM across 6 concurrent T4/L4 GPUs, cutting compute cost 3.5× to 4.5×.

**Lectobe**  
Dockerized FastAPI RLHF and DPO annotation platform with 30-minute task leases, anti-cheat telemetry, LLM QA scoring, and a persistent TypeScript agent memory layer.

**Cloud Phone Farm**  
Multi-cloud device orchestrator running Android KVM fleets (AWS Graviton ARM64, bare-metal servers, GCP nested-KVM) and physical iOS WDA racks over zero-inbound reverse-WebSockets, WireGuard egress isolation, and live H.264 streaming.

---

### Stack

- **Languages:** Swift, Python, TypeScript, JavaScript, SQL (PLpgSQL), C, C++, Kotlin, Java, Bash, HCL
- **Mobile & Web:** SwiftUI, UIKit, Liquid Glass, StoreKit 2, RevenueCat, HealthKit, React, Next.js, Vite, Tailwind CSS
- **Backend & Infra:** FastAPI, Node.js, Bun, Supabase, PostgreSQL, PostGIS, Docker, Nginx, AWS, GCP, Vercel, WireGuard
- **AI & ML:** PyTorch, NAFNet, ProPainter, RAFT, YOLOv8, OpenCV, ONNX, EasyOCR, Vision LLMs, RLHF/Evals, HuggingFace

---

### Contact

- Email: [rehan.abdullah1@icloud.com](mailto:rehan.abdullah1@icloud.com)
- App: [CalVance on App Store](https://apps.apple.com/us/app/calvance/id6784618871) · [calvance.online](https://calvance.online)
