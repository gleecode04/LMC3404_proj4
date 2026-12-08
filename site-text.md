# Site Text — "Is Your Software Safe?"

Full text content of `risk-loop/index.html`, extracted in page order. This is the infographic's own original copy (not third-party material), so it's safe to edit directly here and port changes back into the HTML by hand.

---

## Hero

**CASE FILE NO. 04**

# Is Your Software Safe?

Meet Alex. Alex is building **StudySwap**, an app for trading used textbooks. The kind of app anyone might actually use.

Alex has an AI assistant to help code faster. Here's how one careless shortcut becomes everyone's problem.

---

## Site Preview (mock of studyswap.app)

- Logo: **StudySwap**
- Search bar: "🔍 Search textbooks…"
- Listings: Intro to Psych, 4th Ed. — $25 · Calculus II — $40 · Organic Chemistry — $60

Caption: *This is StudySwap. A simple textbook marketplace, the kind of app anyone might actually use.*

---

## The Cast

| Badge | Role |
|---|---|
| **ALEX** | the developer |
| **THE ASSISTANT** | AI autocomplete |
| **THE INTRUDER** | unknown attacker |
| **JORDAN** | just wants a textbook |

---

## Exhibit 01: The Mistake

**Alex ships fast. The form looks fine.**

Alex asks the assistant to write the sign-up form for StudySwap. It hands back code that runs, so Alex ships it.

Mock of `studyswap.app/signup`: "Create your account" → username `alex_codes`, password `••••••••`, button "Sign Up"

*Here's what happens the second that button gets clicked.*

1. Alex builds the sign-up page.
2. The AI writes the password code. Looks fine. Ships it.
3. Jordan signs up. Password: `ilovelmc3403`
4. The app locks it the **WEAK** way: `md5(password)`
   - *Encryption should make a stolen password unreadable. This one doesn't.*
5. Saved forever as: `299ea496…ef85`

**Stat:** 40% of AI-written programs tested had a flaw just like this one.
Source: Pearce et al., 2025 → https://doi.org/10.1145/3610721

---

## Exhibit 02: The Exploit

**unknown404 has AI too.**

Not a genius. Just a tool, and a lot of patience.

1. unknown404 steals StudySwap's whole password list.
2. It's scrambled. Not the real password. *Yet.*
3. unknown404's tool tests millions of guesses a second.
   - This one step eats **56% of a hacker's total effort.** More than everything else combined.
   - Source: Guembe et al., 2022 → https://doi.org/10.1080/08839514.2022.2037254
4. The flaw: MD5 is predictable.
   - Same input. Same output. Every single time.

**⚡ Wait, isn't guessing slow?**
**No.** A regular gaming computer can test over **50 billion guesses a second.** At that speed, "guess everything" takes hours, not years.
And for common passwords, there's an even faster shortcut: since MD5 always gives the same output for the same input, people have already published huge free lookup tables online. No guessing required. Paste the stolen hash in, the real password pops out.

**The math, worked out** (so the tool just guesses, hashes, and checks for a match):
```
MD5( password123 )  = 482c811d…
MD5( iloveyou )      = f25a2fc7…
MD5( ilovelmc3403 )  = 299ea496…ef85   ✓ MATCHES
```
↑ The stolen hash slots in right here as the target. First guess to match it, wins.

6. MATCH. Real password: `ilovelmc3403`
7. unknown404 logs in as Jordan. For real.

**Mock of `studyswap.app/transfer`** (dramatized): logged in as **YOUHAVEBEENHACKED**, From: jordan_t's wallet, To: unknown404, Amount: **$500,000.00**, button "Confirm Transfer" → "✓ Transfer complete."
*(Dramatized for effect. No textbook app will actually let you transfer $500k, account takeover is the very real part.)*

**And that's the slow way in.** AI tools like DeepPhish skip all of this with fake login pages, no cracking required, and still fool about **1 in 5** people who see them.

### Pinned clipping: "This Has Happened Before"
> In 2012, LinkedIn's entire password file leaked. The passwords were locked with that same kind of outdated, unsalted hashing, SHA-1 instead of MD5, and crackers of the day could test over 63 billion guesses a second. Many were cracked within hours.

A real-world case, not one of the five studies cited below. (See `linkedin-2012-case.md` for full sourcing.)

---

## Exhibit 03: The User

**Jordan never sees any of this happen.**

Jordan just wanted to sell an old textbook.

Jordan's never heard of "hashing." Never will.

Jordan finds out the hard way: unknown404 is already logged in as "jordan_t."

And `ilovelmc3403`? Probably reused on three other accounts too. One small, half-forgotten app just became a key to everything else Jordan owns.

---

## Closing the Case (Exhibit 04 / Thesis)

**Here's what makes this worse than a one-time mistake.**

> "I don't remember if the key has to be prime or something but we'll find out... I will test this later but I'll trust my AI for now."
> — A real study participant, Perry et al., 2023

Alex never checked. The code looked fine.

That's the trap: AI assistants make code less secure, on average. And they make the person using them feel **more** confident. Not less.

**Stat:** 87% of the secure code researchers studied only stayed secure because a human heavily edited what the AI produced.
Source: Perry et al., 2023 → https://doi.org/10.1145/3576915.3623157

And that same AI can be poisoned or jailbroken by attackers directly. Next time, the "mistake" might not be an accident at all.
Source: Yao et al., 2024 → https://doi.org/10.1016/j.hcc.2024.100211

**The thesis:**
> "Tool risk and user risk reinforce each other."
>
> The fix isn't a smarter AI. It's a human who still checks the work.

⟲ ...and somewhere, another Alex is about to ship another sign-up form.

---

## Footer: Sources Cited

1. H. Pearce, B. Ahmad, B. Tan, B. Dolan-Gavitt, and R. Karri, "Asleep at the keyboard? Assessing the security of GitHub Copilot's code contributions," *Commun. ACM*, vol. 68, no. 2, pp. 96–105, Feb. 2025. https://doi.org/10.1145/3610721
2. N. Perry, M. Srivastava, D. Kumar, and D. Boneh, "Do users write more insecure code with AI assistants?," in *Proc. ACM SIGSAC Conf. Comput. Commun. Secur. (CCS '23)*, Nov. 2023. https://doi.org/10.1145/3576915.3623157
3. B. Guembe, A. Azeta, S. Misra, V. C. Osamor, L. Fernandez-Sanz, and V. Pospelova, "The emerging threat of AI-driven cyber attacks: A review," *Appl. Artif. Intell.*, vol. 36, no. 1, Dec. 2022. https://doi.org/10.1080/08839514.2022.2037254
4. Y. Fu, P. Liang, A. Tahir, Z. Li, M. Shahin, J. Yu, and J. Chen, "Security weaknesses of Copilot-generated code in GitHub projects: An empirical study," *ACM Trans. Softw. Eng. Methodol.*, vol. 34, no. 8, pp. 1–34, Feb. 2025. https://doi.org/10.1145/3716848
5. Y. Yao, J. Duan, K. Xu, Y. Cai, Z. Sun, and Y. Zhang, "A survey on large language model (LLM) security and privacy: The good, the bad, and the ugly," *High-Confidence Comput.*, vol. 4, no. 2, Jun. 2024. https://doi.org/10.1016/j.hcc.2024.100211
