# HackFlow — Pitch Memo (1-pager)

> AI-powered mentor-mentee matching engine cho hackathon, bootcamp & team-based tech events ở SEA.
> **Stage:** Seed · **Ask:** $300K · **Team:** Duc Manh, Sĩ, Duy Hiếu (HUST)
> **Audience:** Seed VC focus EdTech / AI infra / SEA (Antler, Iterative, Wing VC, AppWorks, Do Ventures)

---

## 1. Problem

Hackathon, bootcamp, và mentorship program ở Việt Nam và SEA matching mentor-mentee thủ công qua Google Form + Google Sheet. Organizer tốn **10–20 giờ/event** để match 50–100 cặp; chất lượng phụ thuộc trực giác của 1–2 người. Hậu quả: mismatch về kỹ năng / timezone / mục tiêu, **mentor drop-off cao trong 2 tuần đầu**, mentee không nhận được guidance phù hợp với giai đoạn họ đang ở.

## 2. Insight

Matching không phải skill overlap. Nó là **bilateral compatibility** giữa ba layer mà tool hiện tại bỏ qua: (1) structured constraints (timezone, availability, capacity), (2) MCQ preferences (communication style, mức độ structure), và (3) **narrative intent** ("tôi muốn học cách scope một MVP trong 48h" vs "tôi muốn pitch deck feedback"). 60% tín hiệu match nằm trong narrative — chính là phần con người đọc kỹ nhất khi match thủ công, và là phần single-score cosine similarity bỏ sót.

## 3. Solution

3-tier matching engine:
- **Tier 1 — Hard filter** trên structured fields (timezone, expertise level, capacity).
- **Tier 2 — Soft score** với compatibility matrix trên MCQ preferences.
- **Tier 3 — Narrative embedding** dùng `paraphrase-multilingual-MiniLM-L12-v2` + Qdrant.

Composite scorer → **Gale-Shapley** đảm bảo stable assignment với capacity constraints. **CV auto-extraction** (LLM) giảm 60% friction onboarding. Tech: FastAPI · Next.js · Supabase · Qdrant · Redis.

## 4. Why now

1. Multilingual embeddings đủ tốt cho tiếng Việt từ 2024 — narrative tier mới khả thi.
2. LLM API giá giảm ~10× trong 18 tháng → CV extraction & narrative drafting affordable ở scale.
3. Hackathon/bootcamp ecosystem SEA bùng nổ sau 2023 (VinUni, FUNiX, Google DSC, Antler residency, các bootcamp Web3/AI).

## 5. Traction

- MVP matching engine end-to-end hoàn chỉnh, validated trên 50 mentor + 50 mentee synthetic profiles (Gemini-generated, dedup + bias-checked).
- Composite scorer v2 + Gale-Shapley deployed sau feature flag `USE_V2_SCORER`.
- Tech stack production-ready, Alembic migrations + Qdrant schema stable.
- **Pilot pipeline:** đang trao đổi với hackathon organizers ở VN cho Q3 2026.

> **Disclaimer:** Chưa có paying customer. Số liệu pilot và LTV/CAC sẽ có sau Q3 2026.

## 6. Ask

**$300K seed — 12-month runway:**
- 3 paid pilot programs với hackathon organizers VN (Q3-Q4 2026)
- Build organizer dashboard + post-event analytics
- Hire 1 ML engineer + 1 full-stack
- **Series A signal target:** 10 paying organizers · 5K matched pairs · $15K MRR

---

## Team

- **Duc Manh** — Product Lead & Backend. HUST Talent Program (B.Eng. ECE, 2026). Research: recommendation systems, LightGCN, LLM-enhanced embeddings (MovieLens 20M). Co-author academic work.
- **Sĩ** — [vai trò]
- **Duy Hiếu** — [vai trò]
