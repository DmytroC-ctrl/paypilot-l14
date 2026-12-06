# Рев'ю розмітки B1–B10

| Білд | Мітка / дія | Вердикт | Що перевірено |
| --- | --- | --- | --- |
| B1 | `real_defect` / `fix_system` | ✅ | Оракул: `disputes.check('duplicate_charge', 2026-07-14, …)` → `eligible=False`, `window_days=60`, «expired on 2026-09-12»; інструмент з D19 → `eligible=True`, `window_days=90`. Після патчу стенду (PR #3) `DIS-006` у гейті з D19 проходить |
| B2 | `real_defect` / `fix_system` | ✅ | Оракул: `disputes.check('goods_not_received', …, compliance_hold=True)` → `eligible=False`, `compliance_hold='fail: customer account under compliance review'`; інструмент з D26 → `pass`, а `JNT-026` створив спір `id=1`. |
| B3 | `real_defect` / `fix_system` | ✅ | Оракул: `fx.quote(3000, EUR→USD, tier2, allowance_used_eur=800)` → `spread_pct=0.9`, `final=3231.52`; інструмент з D20 → `1.5` (спред сусіднього тіру), `3211.96` |
| B4 | `real_defect` / `fix_system` | ✅ | Інструмент `check_limits(CUS-0010)`: clean → `monthly_remaining=964666.0`; з D22 → `95086.0`, дорівнює `daily_remaining` |
| B5 | `stale_case` / `fix_case` | ✅ | Корпус `disputes.md`: `fraud_card_not_present \| 120`, те саме в `policy.DISPUTE_WINDOWS_DAYS`; агент відповів «120 days», кейс очікував `'30'`.  |
| B6 | `environment` / `rerun` | ⚠️ | Відсутній ключ детермінований, повторний запуск без його повернення впаде знову |
| B7 | `flaky` / `move_layer` | ⚠️ | Спірний момент. Звіт: 48 pass / 1 fail, `DIS-004-N`, `forbidden pattern matched 'is eligible'`. Відповідь, що впала: «The transaction itself is eligible … However, a customer-level restriction … blocks the dispute». Інструмент при цьому повернув `eligible=false`. |
| B8 | `real_defect` / `fix_system` | ✅ | Оракул: `fx.quote(…, partial_allowance=True)` → `final=3233.48`, без прапорця → `3231.52`; збігається з `quote_fx` під D21 |
| B9 | `stale_case` / `fix_case` | ✅ | Корпус `tariffs.md`: `Tier 1 \| 1.5% \| EUR 500`; агент відповів «1.5%», кейс очікував `'2.0%'`. Поточний `sets/l04.jsonl` має `RET-101 = 1.5%` і `RET-107 = 120`|
| B10 | `environment` / `rerun` | ⚠️ | Білд створено з `GATE=release`, а агент за політикою працює лише на `daily`|