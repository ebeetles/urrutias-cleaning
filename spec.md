# Design Spec — Urrutia's House Cleaning

## Thesis
Urrutia's is a residential cleaning service run by Jessica — regular maintenance, move-in/move-out, deep cleans, and offices. Neighbors on Nextdoor consistently fave them. The page needs to feel fresh and approachable: clean lines, light colors, and the message that a clean home is one phone call away. No upselling, no contracts — just reliable cleaning that works around your schedule.

Single audience: San Jose homeowner or renter who's been putting off a deep clean or needs weekly help.
Single job: Call or text Jessica to book.

## Design Tokens

### Color
| Name | Hex | Role |
|------|-----|------|
| Cloud | `#F8FAFC` | Primary background |
| Mist | `#F1F5F9` | Section surfaces |
| Sage | `#86A789` | Primary accent — fresh, clean, calming |
| Lavender | `#B8B0D0` | Secondary accent — soft, warm |
| Slate | `#1E293B` | Primary text |
| Stone | `#64748B` | Secondary text |

Sage green = fresh + clean without being clinical. Purple-lavender accents soften it and make it feel like "home," not "hospital."

### Type
| Role | Face | Notes |
|------|------|-------|
| Display | **Quicksand** (600/700) | Round, friendly, approachable — fits the mom-and-pop vibe |
| Body | **Nunito** (400/600) | Soft, readable, pairs with Quicksand |
| Utility | **JetBrains Mono** (400) | Phone number, pricing callouts |

### Layout
Single column. Hero: bright clean room or a smiling cleaner. "Your home, spotless. No stress." → Services (regular, deep clean, move-in/out, office) → "How it works" (3 steps: book → we clean → enjoy) → Why neighbors love Urrutia's → Contact with phone and email. Sticky bottom bar with call button.

```
┌──────────────────────────┐
│ URRUTIA'S   📞 Book    │
├──────────────────────────┤
│ [Hero: bright clean      │
│  living room / kitchen]  │
│                           │
│ Your Home, Spotless.      │
│ No Stress.                │
├──────────────────────────┤
│ 🏠 Regular Maintenance    │
│ ✨ Deep Cleaning          │
│ 📦 Move In / Move Out    │
│ 🏢 Office Cleaning        │
├──────────────────────────┤
│ How it works:             │
│ 1. You call or text       │
│ 2. We show up on time     │
│ 3. You come home clean    │
├──────────────────────────┤
│ "Reliable, thorough,      │
│  and fairly priced"       │
│  — Nextdoor neighbors     │
├──────────────────────────┤
│ 📍 San Jose, CA           │
│ 📞 (408) 910-2327         │
├──────────────────────────┤
│ [STICKY: TAP TO BOOK → ] │
└──────────────────────────┘
```

## Content
- **Business:** Urrutia's House Cleaning
- **Owner:** Jessica
- **Phone:** (408) 910-2327
- **Email:** jessicaorrutiaperez85@gmail.com
- **Location:** San Jose, CA
- **Services:** Regular maintenance cleaning, deep cleaning, move-in/move-out, apartment cleaning, office cleaning
- **Tone:** Warm, reliable, mom-and-pop. "We make your home feel like home."
- **Unsplash keywords:** clean living room, fresh kitchen counter, cleaning supplies, sparkling bathroom, clean home
