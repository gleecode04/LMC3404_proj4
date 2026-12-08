# The LinkedIn 2012 Password Breach

A real-world case cited in the "Case File" infographic (`risk-loop/index.html`, Exhibit 02). Not one of the five academic studies the infographic otherwise cites, it's pinned to the page as a separate newspaper clipping.

---

## 1. Where it appears on the page

A rotated, aged-paper clipping, pinned at an angle next to Exhibit 02, styled to look like a newspaper cutting rather than one of the cream case-file panels:

```
           ╭──────────────────────────────────────────╮
          ╱   THIS HAS HAPPENED BEFORE                  ╲
         │                                                │
         │   In 2012, LinkedIn's entire password file     │
         │   leaked. The passwords were locked with        │
         │   that same kind of outdated, unsalted           │
         │   hashing, SHA-1 instead of MD5, and crackers    │
         │   of the day could test over 63 billion          │
         │   guesses a second. Many were cracked within     │
         │   hours.                                          │
         │                                                │
         │   A real-world case, not one of the five        │
         │   studies cited below.                          │
         │   [The Register, 2012 ↗]  [TechCrunch, 2016 ↗]  │
          ╲                                                ╱
           ╰──────────────────────────────────────────╯
              (tilted ~2°, aged-paper color, pinned)
```

---

## 2. Exact text used in the infographic

**Headline / kicker:**
> THIS HAS HAPPENED BEFORE

**Body text:**
> In 2012, LinkedIn's entire password file leaked. The passwords were locked with that same kind of outdated, unsalted hashing, SHA-1 instead of MD5, and crackers of the day could test over 63 billion guesses a second. Many were cracked within hours.

**Fine print:**
> A real-world case, not one of the five studies cited below.

---

## 3. Sources

| Outlet | Year | Title | Link |
|---|---|---|---|
| The Register | 2012 | "LinkedIn password leak: Salt their hide" | https://www.theregister.com/2012/06/06/linkedin_password_leak/ |
| TechCrunch | 2016 | "117 million LinkedIn emails and passwords from a 2012 hack just got posted online" | https://techcrunch.com/2016/05/18/117-million-linkedin-emails-and-passwords-from-a-2012-hack-just-got-posted-online |

---

## 4. Fact-check notes

- LinkedIn stored passwords as **unsalted SHA-1** hashes, not MD5. The infographic's fictional app ("StudySwap") uses MD5 as its example, so the clipping text is written to make clear this is the same *category* of mistake (weak, unsalted hashing), not the identical algorithm.
- The initial 2012 leak exposed roughly **6.5 million** unique password hashes, posted to a Russian forum by the alleged hacker.
- Password-cracking hardware in 2012 could compute over **63 billion SHA-1 hashes per second**; many passwords from the leak were reportedly cracked within hours of being posted.
- A much larger dump surfaced in **2016**, revealing the original breach actually affected roughly **117 million accounts**. Of about 177.5 million hashes in that dump, roughly 143.9 million were eventually cracked (per KoreLogic's analysis).
- LinkedIn began **salting** its password hashes after the 2012 incident.
