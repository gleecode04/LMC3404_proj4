# Site Text — "Is Your Software Really Safe?"

Full text content of `risk-loop/index.html`, extracted in page order. This is the infographic's own original copy (not third-party material), so it's safe to edit directly here and port changes back into the HTML by hand.

---

## Hero

**CASE FILE NO. 04**

# Is Your Software Really Safe?

Meet Alex. Alex is a student developer at Georgia Tech. As an entrepreneur and developer, Alex is excited about building **StudySwap**, an app for trading used textbooks and notes. The kind of app anyone might benefit from.

Alex regularly uses an AI assistant to help code faster. It does wonders, enabling him to transform his ideas into meticulous code in just minutes. But his dependence on the AI assistant would get the best of him one day, as one careless mistake is about to become everyone's nightmare.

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
| **CLAUDE** | AI autocomplete |
| **THE INTRUDER** | malicious hacker |
| **JORDAN** | just wants a textbook |

---

## Exhibit 01: The Mistake

Alex asks Claude to write the sign-up form for StudySwap. It's such a simple task, he doesn't even bother looking at the code. The UI looks perfect. So Alex ships the code.

Mock of `studyswap.app/signup`: "Create your account" → username `alex_codes`, password `ilovelmc3403`, button "Sign Up"

Turns out the signup form was using a weak, outdated password encryption algorithm!!!!

**What gets saved?** Alex shipped MD5. The reviewed version uses Argon2id with a fresh salt. Both versions can create the account. CWE-916 describes the weak hash and CWE-759 the missing salt.

**Stat:** 40% of AI-written programs tested had a flaw just like this one.
Source: Pearce et al., 2025 → https://doi.org/10.1145/3610721

---

## The Weakness

The flaw: MD5 is predictable. Same input. Same output. Every single time.

Stolen hash, the target: `299ea496…ef85`

A black box labeled **MD5** sits between two columns. Guesses go in one side, scrambled text comes out the other:

| Guess in | → MD5 → | Result out |
|---|---|---|
| Guess 1: `password123` | | `482c811d…` ✕ |
| Guess 2: `iloveyou` | | `f25a2fc7…` ✕ |
| ⋮ | | ⋮ |
| Guess 5,000,000: `ilovelmc3403` | | `299ea496…ef85` ✓ MATCH |

unknown404's tool just feeds guess after guess into the box above. Whichever one comes out matching the stolen hash, that guess is the real password.

**Storage comparison.** When two accounts use the same password, their unsalted hashes match. A fresh salt for each account makes the saved hashes differ (CWE-759). A password hash that takes more work to compute also raises the cost of checking guesses (CWE-916).

---

## Exhibit 02: The Exploit

**unknown404 is a malicious hacker. He targets websites created by novice developers to extract valuable information to his advantage. He is equipped with AI to expedite his efforts.**

He uses a tool that lets him guess passwords at a rate of up to 50 billion a second. This tool requires no special skill.

1. unknown404 gains access to StudySwap's whole password list.
2. It's encrypted. Not the real password. *Yet.*
3. unknown404's tool tests millions of guesses a second.
   - Guembe and colleagues found that 56% of the AI-driven attack techniques they identified fell under **access and penetration**, the stage where attackers try to gain access to systems. AI can help attackers carry out those attempts faster and at a larger scale.
   - Source: Guembe et al., 2022 → https://doi.org/10.1080/08839514.2022.2037254
4. Utilizing the flaw of the MD5 algorithm, the hacker eventually cracks the password!

6. MATCH FOUND. Real password: `ilovelmc3403`
7. unknown404 can now log in as Jordan.

**Mock of `studyswap.app/profile`** (dramatized): Jordan's nickname changed to **YOUHAVEBEENHACKED**, with a feed of outgoing direct messages Jordan never sent.

**Fun fact:** There are AI tools that use fake login pages, prompting users to voluntarily put in their login credentials. No advanced algorithm is required, yet it can still fool about **1 in 5** people who see them.

### Pinned clipping: "A Real-Life Example"
> In 2012, LinkedIn's entire password file leaked. The passwords were locked with that same kind of outdated, unsalted hashing, SHA-1 instead of MD5, and crackers of the day could test over 63 billion guesses a second. Many were cracked within hours.

(See `linkedin-2012-case.md` for full sourcing.)

---

## Exhibit 03: The User

Jordan logs back into his website to access educational material. To his surprise, his nickname is changed, and he sees multiple direct messages that he didn't send.

And his password `ilovelmc3403` is a password he used on other websites as well. Now the hacker potentially was able to gain more valuable information from other websites.

**Sign-in comparison.** A password-only sign-in accepts a correct password on its own. A security key adds another check where stronger authentication is needed (CWE-308).

---

## Alex's Excuse (Exhibit 04 / Thesis)

**Here's what went down that day when he shipped his code.**

Perry et al. did a study where they had people code with and without coding agents. The group using the AI code tended to produce less secure code but with a higher degree of confidence in the code's quality. One of the participants testifies to his thoughts during the development process.

> "I don't remember if the key has to be prime or something but we'll find out... I will test this later but I'll trust my AI for now."
> — Perry et al., 2023

And just like that, Alex never checked. It's so easy to forget about the code produced for you.

AI assistants tend to make code less secure on average, and using one still leaves people feeling **more** confident about what they shipped.

**Stat:** 87% of the secure code researchers studied only stayed secure because a human heavily edited what the AI produced.
Source: Perry et al., 2023 → https://doi.org/10.1145/3576915.3623157

And what's worse, AI models tend to be affected by the code already in the codebase. So if Alex leaves that bad code in the codebase, it may spread like a germ.
Source: Fu et al., 2025 → https://doi.org/10.1145/3716848

**Review comparison.** Test both whether sign-up succeeds and what StudySwap saves. Check the password hashing settings and confirm separate test accounts have distinct salts.

**The thesis:**
> When the AI messes up and the person just trusts it anyway, those two mistakes feed off each other.
>
> A smarter model won't catch this on its own. A human who checks the work still will.

⟲ ...and somewhere, another Alex is about to ship another sign-up form.

---

## Exhibit 05: Before You Merge

**Give the security check to a person.**

When an AI assistant suggests code that handles security or user information, ask a teammate to review and test it before it goes live. Thorough testing as a habit will not only help you catch edge cases so they don’t ruin your code but also catch security issues before they ship. Alex can start by writing down what StudySwap must protect. As AI’s are designed for readability rather than code quality, you must ensure that rules are maintained and security is checked at each point. The tests should be put in the project in the pull request and require each subsequent change to pass it too.

1. **Write the requirement.** StudySwap saves a salted password hash.
2. **Test the saved records.** Two test accounts use the same password. Their stored hashes should differ.
3. **Review before merging.** A teammate checks the password library and its settings.

Perry et al. (2023) and Pearce et al. (2025).

---

## Footer: Sources Cited

1. H. Pearce, B. Ahmad, B. Tan, B. Dolan-Gavitt, and R. Karri, "Asleep at the keyboard? Assessing the security of GitHub Copilot's code contributions," *Commun. ACM*, vol. 68, no. 2, pp. 96–105, Feb. 2025. https://doi.org/10.1145/3610721
2. N. Perry, M. Srivastava, D. Kumar, and D. Boneh, "Do users write more insecure code with AI assistants?," in *Proc. ACM SIGSAC Conf. Comput. Commun. Secur. (CCS '23)*, Nov. 2023. https://doi.org/10.1145/3576915.3623157
3. B. Guembe, A. Azeta, S. Misra, V. C. Osamor, L. Fernandez-Sanz, and V. Pospelova, "The emerging threat of AI-driven cyber attacks: A review," *Appl. Artif. Intell.*, vol. 36, no. 1, Dec. 2022. https://doi.org/10.1080/08839514.2022.2037254
4. Y. Fu, P. Liang, A. Tahir, Z. Li, M. Shahin, J. Yu, and J. Chen, "Security weaknesses of Copilot-generated code in GitHub projects: An empirical study," *ACM Trans. Softw. Eng. Methodol.*, vol. 34, no. 8, pp. 1–34, Feb. 2025. https://doi.org/10.1145/3716848
5. Y. Yao, J. Duan, K. Xu, Y. Cai, Z. Sun, and Y. Zhang, "A survey on large language model (LLM) security and privacy: The good, the bad, and the ugly," *High-Confidence Comput.*, vol. 4, no. 2, Jun. 2024. https://doi.org/10.1016/j.hcc.2024.100211
