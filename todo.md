# Revision plan: a 50,000–60,000-word book

## Goal

Create a book of 50,000–60,000 words (target ~56,300) that introduces programmers with no background in politics, economics, or sociology to the progressive ideas in those disciplines they need in order to follow — and take part in — debates about regulating software, social media, and AI.

## What's wrong with the current draft

0. **Numbering forces commitment to order.** FIXME: Remove the digit-hyphen prefixes from chapters by changing the directory name and the entry in _quarto.yml and any cross-references (which are links to ../chapter/index.qmd).
1. **Weight is lopsided.** `2-markets` is 7,578 words — over twice any other chapter — and is three chapters' worth: rules and money; monopoly, IP, standards, subsidy, bubbles and fraud; and the forms a firm can take. The introduction, `3-thinking`, `7-change` and `8-finale` are thin. FIXME: break up 2-markets into three chapters.
2. **Central topics are missing or buried.** There is no chapter on free speech and content moderation (source: `free-speech-and-hate-speech.md`, 1,853 words; `pornography-debate.md`, 800). Privacy is one 1,370-word section of `5-belief` although `privacy.md` is 4,917 words. AI appears only in passing (`ai-happens.md`, 1,930 words, plus AI passages in `more-psychology.md` and `2-markets`). The future/longtermism material is 897 words in the book against 2,652 in `what-we-owe-the-future.md`. FIXME: Add the missing chapters and enlarge the short ones (e.g., the chapter on AI) using material from elsewhere.
3. **There is no statement of the book's stance.** The six-point *Stance* and the learning outcomes exist only in `workshop/index.qmd`; the reader never sees the theses the book is arguing for. FIXME: add "FIXME: explain stance" to the conculsion - I will fill that in.
4. **Examples are re-told.** The Bakan/Hare checklist, Social Credit, Bertillon/legibility, the tontine, the Triangle fire, the Halifax explosion, GDPR fines, Rosa Parks, and the sodomy-law history each appear in two chapters at full length. FIXME: replace redundant tellings with cross-references.
5. **Chapter anatomy is inconsistent.** `1-power` has a "Try This" box but no Takeaway callout or Exercises; `8-finale` has neither; the other chapters differ in exercise count and form. FIXME: take out "Try This", "Takeaway", and "Exercises" entirely from all chapters.

IMPORTANT: do *not* read or amend the glossary or bibliography at this time - fix content, then we'll go back and update supporting material.

1. **The new structure** (15 files, 13 numbered chapters) versus keeping nine chapters and folding the new topics into them. FIXME: Implement the table below.
2. **"What We Owe the Future" as its own chapter** (2,500 words) or as two sections of Belief. FIXME: make it a chapter.
3. **Reactionary tech politics** (Thiel/Yarvin/Gilder; Paxton/Eco on fascism) in chapter 10 or left out. FIXME: expand.
4. **Guns and pornography cases**: FIXME: guns to chapter 11 (regulation), pornography to chapter 8 (speech).

## Extra files outside this repository

/Users/gvwilson/third/src/2026/03/08/cognitive-pollution.md
/Users/gvwilson/third/src/2026/04/08/lessons-from-business.md
/Users/gvwilson/third/src/2026/04/08/lessons-from-crisis.md
/Users/gvwilson/third/src/2026/04/08/lessons-from-disasters.md
/Users/gvwilson/third/src/2026/04/08/lessons-from-maid.md
/Users/gvwilson/third/src/2026/04/13/a-bibliography.md
/Users/gvwilson/third/src/2026/04/18/changing-minds.md
/Users/gvwilson/third/src/2026/04/19/big-tech-cocaine-cartels.md
/Users/gvwilson/third/src/2026/04/20/big-tech-fraud.md
/Users/gvwilson/third/src/2026/04/21/big-tech-is-soviet.md
/Users/gvwilson/third/src/2026/04/22/big-tech-as-church.md
/Users/gvwilson/third/src/2026/04/23/big-tech-as-payola.md
/Users/gvwilson/third/src/2026/04/24/big-tech-as-stasi.md
/Users/gvwilson/third/src/2026/04/25/big-tech-as-beauty.md
/Users/gvwilson/third/src/2026/04/25/big-tech-as-fast-food.md
/Users/gvwilson/third/src/2026/04/25/cognitive-pollution-revisited.md
/Users/gvwilson/third/src/2026/04/25/software-taboos.md
/Users/gvwilson/third/src/2026/04/25/why-discrimination-persists.md
/Users/gvwilson/third/src/2026/04/26/big-tech-enclosure-movement.md
/Users/gvwilson/third/src/2026/04/27/big-tech-as-sharecropping.md
/Users/gvwilson/third/src/2026/04/27/big-tech-as-standard-oil.md
/Users/gvwilson/third/src/2026/04/28/big-tech-as-penny-press.md
/Users/gvwilson/third/src/2026/04/28/differential-legalization.md
/Users/gvwilson/third/src/2026/04/28/geography-of-industrial-harm.md
/Users/gvwilson/third/src/2026/04/29/big-tech-department-store.md
/Users/gvwilson/third/src/2026/04/29/guns-in-america.md
/Users/gvwilson/third/src/2026/04/29/myth-of-meritocracy.md
/Users/gvwilson/third/src/2026/04/29/pornography-debate.md
/Users/gvwilson/third/src/2026/05/01/big-tech-as-danwei.md
/Users/gvwilson/third/src/2026/05/01/labor-and-passion.md
/Users/gvwilson/third/src/2026/05/01/short-history-of-fads.md
/Users/gvwilson/third/src/2026/05/02/evolution-of-morality.md
/Users/gvwilson/third/src/2026/05/02/intellectual-property.md
/Users/gvwilson/third/src/2026/05/03/other-kinds-of-firms.md
/Users/gvwilson/third/src/2026/05/04/free-speech-and-hate-speech.md
/Users/gvwilson/third/src/2026/05/05/harmful-things.md
/Users/gvwilson/third/src/2026/05/05/moral-panic.md
/Users/gvwilson/third/src/2026/05/05/philanthrocapitalism.md
/Users/gvwilson/third/src/2026/05/06/algorithmic-justice.md
/Users/gvwilson/third/src/2026/05/06/public-subsidy-private-profit.md
/Users/gvwilson/third/src/2026/05/06/tax-avoidance.md
/Users/gvwilson/third/src/2026/05/07/eight-hours-and-after.md
/Users/gvwilson/third/src/2026/05/08/lessons-from-ozone.md
/Users/gvwilson/third/src/2026/05/08/taming-tobacco.md
/Users/gvwilson/third/src/2026/05/08/unsafe-at-any-algorithm.md
/Users/gvwilson/third/src/2026/05/09/big-tech-as-wrestling.md
/Users/gvwilson/third/src/2026/05/09/cleaning-up-the-rivers.md
/Users/gvwilson/third/src/2026/05/09/cooperatives.md
/Users/gvwilson/third/src/2026/05/09/land-reform.md
/Users/gvwilson/third/src/2026/05/10/big-tech-as-mlm.md
/Users/gvwilson/third/src/2026/05/10/big-tech-scientology.md
/Users/gvwilson/third/src/2026/05/10/big-tech-yakuza.md
/Users/gvwilson/third/src/2026/05/11/a-note-on-llms.md
/Users/gvwilson/third/src/2026/05/11/ransom-as-a-business-model.md
/Users/gvwilson/third/src/2026/05/12/behavioral-economics.md
/Users/gvwilson/third/src/2026/05/12/social-standing.md
/Users/gvwilson/third/src/2026/05/12/workplace-politics.md
/Users/gvwilson/third/src/2026/05/13/corporate-psychopathy.md
/Users/gvwilson/third/src/2026/05/14/manufacturing-obedience.md
/Users/gvwilson/third/src/2026/05/14/manufacturing-preferences.md
/Users/gvwilson/third/src/2026/05/14/regulatory-capture.md
/Users/gvwilson/third/src/2026/05/15/fascism.md
/Users/gvwilson/third/src/2026/05/15/technofascism.md
/Users/gvwilson/third/src/2026/05/17/creating-money.md
/Users/gvwilson/third/src/2026/05/17/empathy.md
/Users/gvwilson/third/src/2026/05/17/in-a-crisis.md
/Users/gvwilson/third/src/2026/05/17/not-so-selfish-after-all.md
/Users/gvwilson/third/src/2026/05/17/parkinsons-and-bullshit.md
/Users/gvwilson/third/src/2026/05/18/constructing-race.md
/Users/gvwilson/third/src/2026/05/18/representation.md
/Users/gvwilson/third/src/2026/05/19/identity.md
/Users/gvwilson/third/src/2026/05/20/glossary.md
/Users/gvwilson/third/src/2026/05/20/standards.md
/Users/gvwilson/third/src/2026/05/20/why-dont-you-just.md
/Users/gvwilson/third/src/2026/05/20/womens-work.md
/Users/gvwilson/third/src/2026/05/21/enshittification.md
/Users/gvwilson/third/src/2026/06/08/sex-and-drugs-and-guns-and-code-restart.md
/Users/gvwilson/third/src/2026/06/09/a-little-psychology.md
/Users/gvwilson/third/src/2026/06/09/how-we-got-here.md
/Users/gvwilson/third/src/2026/06/10/more-psychology.md
/Users/gvwilson/third/src/2026/06/11/harmful-models.md
/Users/gvwilson/third/src/2026/06/12/privacy.md
/Users/gvwilson/third/src/2026/06/13/who-gets-what-and-why.md
/Users/gvwilson/third/src/2026/06/14/more-analogies.md
/Users/gvwilson/third/src/2026/06/15/what-we-owe-the-future.md
/Users/gvwilson/third/src/2026/06/16/regulation-works.md
/Users/gvwilson/third/src/2026/06/17/how-change.md
/Users/gvwilson/third/src/2026/06/18/ai-happens.md

## Target structure and word budget

Fifteen files (introduction, thirteen numbered chapters, conclusion). Target ~56,300 words; tolerance 50,000–60,000. Counts include each chapter's exercises and callouts and exclude the home page, appendices, glossary, bibliography, workshop and slides. Chapters ±10%.

| # | Chapter | Built from | Now | Target |
|---:|---|---|---:|---:|
| 0 | Introduction | `0-intro` | 1,384 | 1,800 |
| 1 | Power and Institutions | `1-power` | 4,151 | 4,500 |
| 2 | Where Markets Come From | `2-markets` §§1–4 | ≈2,100 | 4,500 |
| 3 | Monopoly, Standards, and Public Money | `2-markets` §§5–11 | ≈4,300 | 5,500 |
| 4 | Other Ways to Organize a Firm | `2-markets` §12 + `7-change` "Alternatives That Scaled" | ≈1,200 | 2,500 |
| 5 | How People Actually Think | `3-thinking` | 3,858 | 4,500 |
| 6 | Inequality | `4-inequality` | 4,485 | 4,500 |
| 7 | Belief and Media | `5-belief` §§1–4, 7 | ≈2,100 | 3,500 |
| 8 | Free Speech and Content Moderation | new — from `free-speech-and-hate-speech.md`, `pornography-debate.md` | — | 3,500 |
| 9 | Privacy, Power, and the Self | `5-belief` "Privacy as Framing" + `privacy.md` | 1,370 | 4,000 |
| 10 | What We Owe the Future | `5-belief` "The Ideology of the Future" + `what-we-owe-the-future.md` + `8-finale` "What We Can Defend" | ≈1,150 | 2,500 |
| 11 | Regulation: Deciding What Is Harmful | `6-regulation` | 4,389 | 4,500 |
| 12 | AI and Automation | new — from `ai-happens.md` and related posts | — | 4,500 |
| 13 | Change: How It Actually Happens | `7-change` (minus Alternatives) | ≈3,350 | 4,000 |
| 14 | Conclusion | `8-finale` | 2,738 | 2,000 |
| | **Total** | | **36,877** | **56,300** |

Directory order after the split: `0-intro`, `1-power`, `2-markets`, `3-monopoly`, `4-firms`, `5-thinking`, `6-inequality`, `7-belief`, `8-free-speech`, `9-privacy`, `10-future`, `11-regulation`, `12-ai`, `13-change`, `14-finale`. Rename with `git mv`, then update `_quarto.yml` and every cross-link.

## Chapter briefs

### 0. Introduction — 1,384 → 1,800 (`0-intro/index.qmd`)

- **Keep** the two opening deaths (asbestos, MAID), the blackboard story, Andreessen/Marinetti, cognitive pollution, "why I'm writing", "look how far we've come".
- **Add** one line explaining the title; a short section "What this book argues" condensing the six-point *Stance* in `workshop/index.qmd` into 5–6 bullets; a "How to read this book" map naming the question each chapter answers, with a fast path to chapters 11–13. State the reader promise: no prior politics or economics; every idea comes with a story; the goal is to follow and enter the arguments.
- **Cut** trim the impostor-syndrome paragraph.
- **Source** `sex-and-drugs-and-guns-and-code-restart.md` (the fuller V2 opening).

### 1. Power and Institutions — 4,151 → 4,500 (`1-power/index.qmd`)

- **Keep** all six sections; they carry the book's core vocabulary (three faces of power, institutions as rules, design as governance, platforms as quasi-governments, legibility, concentrated interests).
- **Add** 3–4 paragraphs from `big-tech-is-soviet.md` (Scott's *Seeing Like a State*; Walmart's and Amazon's internal planning) at the end of "Making People Legible". Add a second "Try This" box after "Concentrated Interests"; add the missing Takeaway callout and 6–8 Exercises from the workshop's lesson 1.
- **Cut / cross-reference** the Social Credit callout duplicates `4-inequality` — keep the full one in chapter 6 (Inequality), leave one sentence here. The Bakan/Hare psychopathy passage duplicates `3-thinking` — keep the full telling in chapter 5, leave one line here. Fix any remaining repeated identity sentences (the old Bertillon duplication is already fixed — do not redo it).
- **Sources** `workplace-politics.md`, `big-tech-as-danwei.md`, `identity.md`, `big-tech-yakuza.md`, `big-tech-as-church.md`, `big-tech-is-soviet.md`.

### 2. Where Markets Come From — ≈2,100 → 4,500 (`2-markets/index.qmd`)

- **Move in** the first four sections of `2-markets`: Markets Are Made of Rules; The Corporation Is a Legal Grant; Four Ways Markets Fail; The Commons and the Lock-In.
- **Add (~2,300 words):**
  - Money: two paragraphs on bank-created money, the 2008 contraction, quantitative easing, and one on cryptocurrency, from `creating-money.md`; the "a bank is not a warehouse" framing.
  - The firm: a paragraph on joint-stock companies (the Dutch East India Company, 1602) and limited liability as a state grant; keep the Delaware flip and dual-class shares.
  - Market failure: keep the automation demand externality here in one paragraph, with a pointer to chapter 12 for the full treatment; add Polanyi's embeddedness (the workshop cites `Polanyi2001`; the chapter does not) and a "deregulation is re-regulation" paragraph.
  - Commons: expand Ostrom's eight principles with the real commons (medieval England, Alpine meadows, Japanese forests, Valencia and Bali); keep sharecropping and the green-bubble lock-in.
- **Move out** IP, standards, subsidy, enshittification, bubbles, fraud, the monopolist's playbook → chapter 3; "Other Ways to Organize a Firm" → chapter 4.
- **Sources** `creating-money.md`, `big-tech-as-sharecropping.md`, `big-tech-enclosure-movement.md`, `a-little-psychology.md` (the commons and the ultimatum-game sections).

### 3. Monopoly, Standards, and Public Money — ≈4,300 → 5,500 (`3-monopoly/index.qmd`)

- **Move in** the remaining `2-markets` sections: The Monopolist's Playbook; Intellectual Property as Invention; Setting the Standard; Public Subsidy, Private Profit; Enshittification; Bubbles and Greater Fools; Fraud Is a Business Model.
- **Add:**
  - `big-tech-department-store.md`: Sears' Kenmore/Craftsman, Amazon Basics and seller data, the front-running comparison, the House Judiciary testimony discrepancy — one paragraph in "The Monopolist's Playbook" or "Fraud".
  - `enshittification.md`: the Grab case (Southeast Asia), investor dynamics, and a one-line pointer to the DMA/UPI paragraph in chapter 11.
  - `more-psychology.md`: the Japan 1989 callout and Galbraith's "capacity of human beings to ignore evidence" line in "Bubbles and Greater Fools"; keep "this time it's different".
  - Split "Public Subsidy, Private Profit" with a short subsection heading for tax avoidance (the material is already there).
- **Cut** thin citation clusters; keep one full telling of the tontine here (chapter 11 gets a one-line callback).
- **Sources** `big-tech-as-standard-oil.md`, `intellectual-property.md`, `standards.md`, `public-subsidy-private-profit.md`, `tax-avoidance.md`, `big-tech-as-wrestling.md`, `short-history-of-fads.md`, `big-tech-fraud.md`, `ransom-as-a-business-model.md`, `big-tech-department-store.md`, `enshittification.md`.

### 4. Other Ways to Organize a Firm — ≈1,200 → 2,500 (`4-firms/index.qmd`)

- **Move in** `2-markets` "Other Ways to Organize a Firm" and `7-change` "Alternatives That Scaled".
- **Keep** the firm menu (sole proprietorship, partnership, LLC, public benefit corporation, cooperative, credit union), Mondragón, Raiffeisen, Vienna's Gemeindebau, Amul, Desjardins; waqf, keiretsu, Mittelstand, Hindu Undivided Family; the Delaware flip and dual-class shares; "nothing to sell", the horizon problem, indivisible reserves; McDonald's franchise and the platform parallel; the "usual excuse".
- **Add** the detail from `cooperatives.md` and `other-kinds-of-firms.md`: Mondragón's 80,000 workers and 2008; Eroski and Laboral Kutxa; Raiffeisen's scale; the Karl-Marx-Hof; Amul's 3.6 million farmer-members; Desjardins' ~8 million members and CAD 400 billion; consumer co-ops (Migros and Coop); Shopify's dual-class shares.
- **Cross-reference** worker codetermination stays in chapter 13's "Worker Power" (where it is a labor achievement) and gets one sentence here.
- **Sources** `other-kinds-of-firms.md`, `cooperatives.md`, `more-analogies.md` (McDonald's), `big-tech-as-fast-food.md`.

### 5. How People Actually Think — 3,858 → 4,500 (`5-thinking/index.qmd`)

- **Keep** all sections; this is the psychology toolkit.
- **Add:**
  - Arendt's "banality of evil" beside Milgram (Eichmann as bureaucrat, not monster).
  - Vaughan's "normalization of deviance" as a callout in "Moral Disengagement" (Challenger O-rings; near-misses read as proof of safety; the shift to "proof of danger").
  - Mitsubishi's two-decade safety cover-up and Volkswagen Dieselgate (11 million cars; the engineers knew what the defeat software was for) beside "we just build hammers".
  - `more-psychology.md`: the "customer is never meant to arrive" line on preference construction.
- **Cut** the Bakan/Hare checklist stays full here; chapter 1 becomes a pointer. If long, turn the "successful psychopathy" details into a callout.
- **Sources** `harmful-things.md`, `more-psychology.md`, `manufacturing-obedience.md`, `corporate-psychopathy.md`.

### 6. Inequality — 4,485 → 4,500 (`6-inequality/index.qmd`)

- **Keep** Weber's three dimensions; cumulative advantage; audit studies; racial categories; credit bureaus; "just"; meritocracy; professional exclusion; philanthrocapitalism; the gendered economy.
- **Add** (from `constructing-race.md`, `womens-work.md`): 2–3 paragraphs on caste (the colonial census hardening jati, Ambedkar, the Mandal Commission) and Wilkerson's caste parallel.
- **Cut** trim "Professional Exclusion" (760 words); keep one Aadhaar telling (full in chapter 1, pointer here); keep the Social Credit callout here and point to it from chapter 1.
- **Sources** `myth-of-meritocracy.md`, `why-discrimination-persists.md`, `womens-work.md`, `who-gets-what-and-why.md`, `constructing-race.md`, `why-dont-you-just.md`.

### 7. Belief and Media — ≈2,100 → 3,500 (`7-belief/index.qmd`)

- **Keep** From Gatekeepers to Platforms; Paid Placement; Framing and Agenda; Manufacturing Consent; Fragmentation and Panic.
- **Move out** "The Ideology of the Future" → chapter 10; "Privacy as Framing" → chapter 9.
- **Add:**
  - The five filters of the propaganda model in full (ownership, advertising, sourcing, flak, ideology) and the platform-era filters (engagement, algorithmic amplification, influencer economies) — the section is currently 173 words.
  - `representation.md`: cultivation theory (Gerbner), the 3:1 speaking-roles statistic, the Rooney Rule, the self-perpetuating loop.
  - `changing-minds.md`: the backfire-effect caveat.
  - A short paragraph on hearings as theatre (the heel rotation; Zuckerberg's testimony) from `big-tech-as-wrestling.md`.
- **Sources** `big-tech-as-penny-press.md`, `representation.md`, `changing-minds.md`, `big-tech-as-wrestling.md`.

### 8. Free Speech and Content Moderation — 0 → 3,500 (`8-free-speech/index.qmd`, new)

- **Spine** `free-speech-and-hate-speech.md` (1,853 words): Mill's harm principle and why it is hard to apply; diffuse harms of speech (the blood libel; Radio Milles Collines in Rwanda; Nazi propaganda and Streicher); the postwar European settlement versus the US tradition (Espionage and Sedition Acts, Debs, *Brandenburg v. Ohio*); Popper's paradox of tolerance; the counter-case that hate-speech law is turned on the vulnerable (India's Section 124A, Turkey's "insulting Turkishness", breach-of-peace laws against civil-rights marchers); the Danish cartoons and *Charlie Hebdo*; *Whatcott* in Canada; platform moderation as private governance (Myanmar and Facebook; Trump's ban; no framework fits).
- **Add** `pornography-debate.md` (800 words): obscenity law (Hicklin, Miller), the feminist debates (MacKinnon and Dworkin versus Rubin and Duggan), revenge porn, online access for LGBTQ+ youth, and why age verification is blunt.
- **Keep it even-handed**: the source states both sides of each argument; preserve that. Do not add material not drawn from the corpus without flagging it.
- **Placement** after Belief, before Privacy.

### 9. Privacy, Power, and the Self — 1,370 → 4,000 (`9-privacy/index.qmd`, new)

- **Grow** from `privacy.md` (4,917 words) plus the existing "Privacy as Framing" (1,370).
- **Sections:**
  1. What privacy is not (Igo; the household as the old unit; Ottoman *harim*; *uchi/soto*; Indigenous collective privacy; Jenkins).
  2. The psychology of private space (Goffman's front and back stage; Snowden's chilling effect; the Stasi — 90,000 officers and 180,000 informants for 16 million people; child stars; charivari, struggle sessions, doxxing).
  3. The freedom to become (Mary Gray's rural queer youth; pseudonymity and George Eliot; samizdat; Hijra; Simone Browne; "nothing to hide").
  4. The moral arguments (Warren and Brandeis 1890; the feminist critique, marital rape; the communitarian critique and British India; poor and immigrant families).
  5. Privacy protects power (Swiss banking secrecy; Zucman's $7.6 trillion; the Panama and Pandora Papers — Marcos, Mobutu, Pinochet; NDAs — Weinstein, Epstein; the tobacco documents; Abu Ghraib memos and Khashoggi; state secrecy and forced transparency).
  6. The surveillance economy ("Paying for the Privilege"; consent as a legal argument; platform data used by states).
  7. Transparency and its limits (India's RTI Act; South Africa's TRC; the right to be forgotten).
- **Cross-reference** the Bertillon/pass/Aadhaar history is chapter 1's; don't repeat it. Close on "privacy for persons, transparency for institutions".
- **Cut from the source** what duplicates chapters 1, 5 and 7 (the identity-and-legibility section, the Myanmar paragraph, overlapping surveillance-economy paragraphs).

### 10. What We Owe the Future — ≈1,150 → 2,500 (`10-future/index.qmd`, new)

- **Grow** from `what-we-owe-the-future.md` (2,652 words) plus "The Ideology of the Future" (897) and "What We Can Defend" (251).
- **Sections:** the case for (utilitarian, rights, Rawls, Burke; the Welsh planting of 700,000 trees in 1987); the non-identity problem (Parfit); the legal gap (*Oposa v. Factoran*, 1993; Welsh and Hungarian commissioners; entrenchment); the case against and the cynicism problem (discount rates; 700 million in present need); longtermism and the future used against the present (MacAskill; Torres and Gebru's TESCREAL; Musk, OpenAI, Andreessen; Berlin's monism); the material basis of democratic accountability (Piketty; Amodei's warning); what we can defend (the windchimes; "don't foreclose options"; trusteeship).
- **Optional subsection**: reactionary tech politics from `technofascism.md` (Thiel and Yarvin, Gilder, neoreaction) with `fascism.md`'s Paxton/Eco criteria as the caution against loose use of the word — in the corpus, absent from the book; decide.
- **Move out of `8-finale`** "What We Can Defend" here; the conclusion keeps a one-line callback.

### 11. Regulation: Deciding What Is Harmful — 4,389 → 4,500 (`11-regulation/index.qmd`)

- **Keep** Harm Is Contested; Two Models of Harm; The Uncertainty Playbook; When Regulation Works; The Ozone Hole That Closed; Settlement Versus Solution; Moral Panics and Wrong Diagnoses; The Bridge; Exercises.
- **Add:**
  - Expand "Harm Is Contested" (223 words) with `differential-legalization.md` (Prohibition; Anslinger's racial-anxiety campaign; Portugal 2001; crack versus OxyContin) and a condensed `guns-in-america.md` (the NRA's 1977 turn; *Heller* and *Bruen*; the Mulford Act; Dunblane, Port Arthur, Christchurch; why the US equilibrium persists).
  - A capture section from `regulatory-capture.md` (708 words): Stigler 1971; Deepwater Horizon and the Minerals Management Service; the revolving door; Greenspan's "flaw"; cognitive capture; the AI companies' EU AI Act submissions and OpenAI's 2024 safety resignations; and cases where capture was resisted.
  - `geography-of-industrial-harm.md` (689 words): Bhopal, the Basel Convention, e-waste — pollution havens — as a short section or three paragraphs.
- **Cut** trim duplicates that move to chapter 14 (sodomy-law history) and chapter 3 (the tontine becomes a callback).
- **Sources** `differential-legalization.md`, `guns-in-america.md`, `regulatory-capture.md`, `geography-of-industrial-harm.md`, `regulation-works.md`, `moral-panic.md`.

### 12. AI and Automation — 0 → 4,500 (`12-ai/index.qmd`, new)

- **Purpose**: the applied AI chapter the goal calls for; it uses the tools of every earlier chapter.
- **Sections** (from `ai-happens.md`, 1,930 words, plus additions):
  1. What AI is, and what automation does (LLMs trained on text produced without consent; plausible output; no reasoning [@Torres2024]; *New York Times* v. OpenAI and Microsoft, December 2023; US manufacturing 19.4M jobs in 1979 → 12.8M by 2023; Acemoglu on half the rise in US inequality since 1980).
  2. The demand problem (the "AI layoff trap", Hemenway Falk and Tsoukalas; Henry Ford; "excessive automation"; Block's March 2025 layoffs and the 25% stock rise).
  3. In the long run (Case and Deaton's deaths of despair; towns that never recovered; Anthropic's internal finding on junior engineers and AI agents).
  4. The business model and the IP problem (cheap API access; OpenAI's ~$5B loss in 2024; the enshittification parallel; training data; who can afford a decade of litigation).
  5. The standard playbook (former employees in regulatory positions; EU AI Act exemption proposals from Anthropic, Google and OpenAI; OpenAI's safety-team resignations; "edge cases"; "AI won't replace you; someone using AI will").
  6. What collective action has achieved (WGA 2023; SAG-AFTRA; GDPR's ~$4B in fines and worldwide compliance; the EU AI Act; Canada, Brazil, South Korea, the UK).
- **Cross-reference** the AI bubble and ransomware stay in chapter 3; automated moderation points to chapter 8.
- **Add** from `more-psychology.md` the AI bubble paragraphs if chapter 3 gets too full.

### 13. Change: How It Actually Happens — ≈3,350 → 4,000 (`13-change/index.qmd`)

- **Keep** How Change Happens; Worker Power; The Technologist's Role; The Reform Menu; Five Tools; Exercises.
- **Move out** "Alternatives That Scaled" → chapter 4; leave a two-line cross-reference.
- **Add** from `how-change.md` (3,965 words) and `8-finale`:
  - The campaign case studies: Indian independence, Polish Solidarity, the anti-apartheid divestment campaign, the British suffragettes.
  - Economic disruption as the mechanism: the Montgomery bus boycott's revenue and South African borrowing costs — full telling here; the conclusion gets the callback.
  - `land-reform.md`: Bolivia 1952, Guatemala 1954, Chile 1973 ("exporting the coup").
  - `labor-and-passion.md` and `more-analogies.md`: Grab and Gojek driver strikes; the UK Supreme Court's 2021 Uber decision; union-avoidance consulting.
- **Sources** `how-change.md`, `land-reform.md`, `labor-and-passion.md`, `eight-hours-and-after.md`, `more-analogies.md`.

### 14. Conclusion — 2,738 → 2,000 (`14-finale/index.qmd`)

- **Keep** the Rosa Parks opening; the Chenoweth study of 323 campaigns and the 3.5% figure; Five Tools; Where Do We Start?; the closing note.
- **Move out** "What We Can Defend" (windchimes) → chapter 10.
- **Add** from `empathy.md` (1,396 words): Samuel Moyn's "last utopia" (the UDHR as a sideshow; Amnesty International; the Helsinki Accords; human rights as the modest utopia that survived), Allport's contact conditions; from `evolution-of-morality.md`: the MAID case (the Netherlands, 2002; Canada, 2015–16) and the full sodomy-law history (chapter 11 gets the pointer).
- **Cut** all duplication with chapter 13 (economic disruption, the five tools are summarised, not re-argued). End on "start where you are, use what you have, help who you can."

## Cross-cutting passes

1. **One home per example.** Keep the full telling once and a one-line callback elsewhere:
   - Bakan/Hare psychopathy checklist — chapter 5 (pointer in 1).
   - Social Credit System — chapter 6 (pointer in 1).
   - Legibility, Bertillon, the pass system, Aadhaar — chapter 1 (pointers in 9 and 11).
   - The tontine — chapter 3 (pointer in 11).
   - The Triangle Shirtwaist fire — chapter 13 (pointer in 11).
   - The Halifax explosion — chapter 7 (pointer in 13).
   - GDPR's $4B in fines — chapter 11 (pointer in 12).
   - Rosa Parks and the NAACP — chapter 14 (pointer in 13).
   - Sodomy-law history — chapter 14 (pointer in 11).
   - Ostrom and the commons — chapter 2 (pointers in 1 and 5).
2. **Uniform chapter anatomy.** Every chapter, including chapter 1 and the conclusion: a question subtitle; a syllabus box with 2–4 learning objectives; an opening question or story; a Takeaway callout; 5–7 Exercises; 1–3 one-line "Try This" micro-exercises in dense sections; a closing two-sentence beat echoing the opener.
3. **The stance, in the open.** After the introduction's "What this book argues", each chapter's final paragraph names the live debate it equips the reader for (e.g. chapter 3: breakups and interoperability; chapter 11: the EU AI Act and the DMA; chapter 12: AI and jobs; chapter 8: age verification and moderation).
4. **A debate map appendix.** Add a short back-matter page mapping 8–10 current debates (EU AI Act; DMA and interoperability; GDPR and biometrics; age verification; end-to-end encryption; open-weight models; AI and jobs; algorithmic hiring; online safety; AI training data and copyright) to the chapters that give the reader the tools for each.
5. **Reference apparatus.**
   - Glossary: `glossary/index.qmd` has 56 entries; the source glossary has 168. Add the entries the revised chapters actually use (e.g. harm principle, obscenity law, Miller test, longtermism, backfire effect, caste) and remove unused ones.
   - Bibliography: `references.bib` has 136 entries; the source bibliography has 238. Add every citation introduced by the new chapters (e.g. Polanyi, Parfit, MacAskill, Moyn, Allport); run `make check-bib`, `check-links`, `check-glossary`, `check-formatting`, `check-typos`.
   - Convert the source files' `[Key]` citations to Quarto `[@Key]` throughout.
6. **Readability passes** (carried forward from the old notes where not already applied): cut dense example stacks and add a "so what" line; lead with the surprising fact; restore the narrator's voice after chapter 1; thin citation clusters; end chapters on a beat; vary sentence rhythm; add micro-exercises.
7. **Housekeeping.** Set the full title and subtitle in `_quarto.yml` (currently "SDGC"); fix the three stale links in `slides/index.qmd`; update cross-links in `workshop/index.qmd` after the renames; keep `workshop/` and the slide decks frozen until the text settles, then regenerate them.
8. **Word-count gate.** After each phase, run `wc -w` over the chapter files; record the total here; don't let any chapter drift more than 25% from target.

## Sequence

1. **Split and renumber.** Split `2-markets` into 2-markets, 3-monopoly, 4-firms; move "Alternatives That Scaled"; rename directories; update `_quarto.yml`; no new prose. Check total ≈36,900.
2. **New chapters.** Draft 8-free-speech, 9-privacy, 10-future, 12-ai from the source posts; trim to target. Check total ≈48,000.
3. **Expand and trim the rest.** Add the carried-forward items to chapters 0–7 and 11, 13, 14; bring each to its target and cut the duplicates. Check total ≈56,300.
4. **Editorial pass.** Chapter anatomy, readability checklist, titles, cross-references, exercises, micro-exercises, closing beats.
5. **Apparatus.** Glossary, bibliography, debate map, link repairs, `make check`, `make site`; a full read-through.

## And in addition

- **Olympus / corporate psychopathy anecdotes** — `a-little-psychology` — the 2011 Olympus fraud (Michael Woodford fired after uncovering $1.7B in concealed losses), the Wirecard-style "organization with a mind of its own," and the argument that fiduciary duty legally strips a corporation of conscience all belong with the existing "institutions produce behavior" discussion (they show structures, not individuals, doing the harm).
- **At-will employment and the "family" metaphor's perks** — `inequality` — Amazon's "Day 1 culture," Google's free meals/nap pods, and the definition of at-will employment flesh out the existing Musk/selector/family passage about what "we're a family" actually means.
- **Isaiah Berlin's pluralism** — `inequality` — "liberty and equality, security and freedom cannot be maximized simultaneously; liberal democracy manages the permanent tension" pairs naturally with the existing Lasswell definition of politics.
- **Colonial enclosure (Ireland, India, sub-Saharan Africa, the Americas)** — `harmful-models`, `how-we-got-here` — the claim that colonial law refused to recognize collective/customary tenure, declaring it "waste or Crown land," extends the existing Enclosure Acts discussion to its global form.
- **Grilagem (Brazilian Amazon land fraud)** — `harmful-models` — forged records laundering indigenous/public land into private title belongs with the enclosure material.
- **Coal patches, plantation stores, and Latin American mining camps** — `more-analogies` — the recurring "company town" organizational form (company housing, scrip, tied credit) is a direct extension of the existing Pullman passage.
- **The China "Social Credit System"** — `inequality` — a score derived from past behavior deciding present civic participation is the endpoint of the existing legibility/credit-bureau discussion.
- **Bertillon's anthropometry (1879)** — `privacy-power-self` — the first large-scale "body as database" belongs in the legibility section as the technical origin story of identity management.
- **Voter suppression through identity documents** — `privacy-power-self` — poll taxes, literacy tests, photo-ID laws, the internment of Japanese-Americans, and the Voting Rights Act of 1965 belong in the legibility section as the "registration enables participation but is weaponized against it" dilemma.
- **Aadhaar (India, 2009)** — `privacy-power-self` — a 1.3-billion-person biometric register that both reduces fraud and creates new exclusions (and cannot be "reset" if breached) is the sharpest present-day legibility case.
- **Gates/Walton/Broad K–12 reform** — `inequality` — charter schools, standardized testing, and Common Core pushed by unelected foundations (and the 2017 Desmond-Hellmann "learning experience" letter) belong beside the existing Gates Foundation/WHO point on philanthrocapitalism.
- **"Email, RSS, and the open hyperlink were commons"** — `harmful-models` — the framing that social platforms converted shared infrastructure into walled gardens belongs with the commons/enclosure material (it connects enclosure to the web).
