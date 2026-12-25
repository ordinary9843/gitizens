# World State

*Last updated: 2026-12-25 — [Law 281](laws/law-281.md)*

---

## Metrics

| Field | Value |
|-------|-------|
| Era | Modern Era |
| Laws enacted | 281 |
| Last enacted | 2026-12-25 |
| Treasury | 10,799 Git Coins |

### Policy

| Metric | Value |
|--------|-------|
| Education | 85/100 |
| Industry | 86/100 |
| Welfare | 89/100 |
| Green Policy | 95/100 |
| Defense | 86/100 |
| Pollution *(derived)* | 39/100 |

---

## Entities

### Institutions

| ID | Name | Built by | Trigger |
|----|------|----------|---------|
| `ins-001` | National University | [Law 005](laws/law-005.md) | education >= 55 |
| `ins-005` | Defense Ministry | [Law 216](laws/law-216.md) | defense >= 65 |
| `ins-006` | Academy of Sciences | [Law 225](laws/law-225.md) | education >= 80 |

### Districts

| ID | Name | Built by | Trigger |
|----|------|----------|---------|
| `dst-001` | City Park | [Law 006](laws/law-006.md) | green_policy >= 35 |
| `dst-003` | Nature Reserve | — | green_policy >= 65 |
| `dst-005` | Social Housing District | [Law 214](laws/law-214.md) | welfare >= 60 |

### Buildings

| ID | Name | Built by | Trigger |
|----|------|----------|---------|
| `bld-001` | Public School | [Law 001](laws/law-001.md) | education >= 25 |
| `bld-003` | Military Barracks | [Law 008](laws/law-008.md) | defense >= 30 |
| `bld-005` | Community Center | [Law 202](laws/law-202.md) | welfare >= 30 |
| `bld-006` | Eco-Research Center | [Law 232](laws/law-232.md) | green_policy >= 85 |

### Sectors

| ID | Name | Built by | Trigger |
|----|------|----------|---------|
| `sec-001` | Manufacturing District | [Law 007](laws/law-007.md) | industry >= 25 |
| `sec-007` | Industrial Complex | [Law 210](laws/law-210.md) | industry >= 55 |
| `sec-009` | Heavy Industry Zone | [Law 275](laws/law-275.md) | industry >= 80 |

---

## Archive

| ID | Name | Demolished by | Reason |
|----|------|---------------|--------|
| `bld-002` | Community Center | [Law 200](laws/law-200.md) | welfare < 22 |
| `bld-004` | Eco-Research Center | [Law 083](laws/law-083.md) | green_policy < 75 |
| `dst-002` | Social Housing District | [Law 082](laws/law-082.md) | welfare < 48 |
| `dst-004` | Social Housing District | [Law 188](laws/law-188.md) | welfare < 48 |
| `ins-002` | Defense Ministry | [Law 152](laws/law-152.md) | defense < 55 |
| `ins-003` | Academy of Sciences | [Law 091](laws/law-091.md) | education < 70 |
| `ins-004` | Defense Ministry | [Law 172](laws/law-172.md) | defense < 55 |
| `sec-002` | Industrial Complex | [Law 152](laws/law-152.md) | industry < 45 |
| `sec-003` | Heavy Industry Zone | [Law 085](laws/law-085.md) | industry < 70 |
| `sec-004` | Smog Zone | [Law 090](laws/law-090.md) | pollution < 48 |
| `sec-005` | Smog Zone | [Law 174](laws/law-174.md) | pollution < 48 |
| `sec-006` | Industrial Complex | [Law 200](laws/law-200.md) | industry < 45 |
| `sec-008` | Heavy Industry Zone | [Law 271](laws/law-271.md) | industry < 70 |
