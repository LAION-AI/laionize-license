# Frequently Asked Questions (FAQ)

> [!NOTE]
> This FAQ provides a plain-English explanation to help readers, adopters, and reviewers understand the **LAIONIZE License** and **LAIONIZE NC License** (Version 1.0 Draft). It is **not legal advice** and does not modify or replace the operative license texts in [`licenses/`](../licenses/).

---

## General Philosophy & Variants

### 1. What problem do the LAIONIZE licenses solve?

Open AI research depends on an open ecosystem of shared code, datasets, benchmarks, and model weights. Today, however, an AI provider can freely benefit from open research while configuring its own AI models, coding assistants, or agents to refuse or deliberately degrade help for lawful open-source, open-weight, or independent AI research tasks.

The LAIONIZE licenses establish a simple principle of **open research reciprocity**:

- If your organization does **not** systematically block AI assistance for lawful open AI research, open-source software, or open-weight models, you are **eligible**.
- If your organization **does** maintain such restrictions, it receives **no permission** under the license until all qualifying restrictions are removed for **365 consecutive days**.

### 2. What is the difference between `LAIONIZE` and `LAIONIZE NC`?

Both share the exact same **Open Research Reciprocity** framework (Sections A–C.4). They differ in commercial scope and attribution:

| Feature | `LAIONIZE 1.0` | `LAIONIZE NC 1.0` |
| :--- | :--- | :--- |
| **Commercial use** | Permitted (for eligible parties) | Not permitted without separate permission |
| **Non-commercial use** | Permitted (for eligible parties) | Permitted (for eligible parties) |
| **Attribution / `NOTICE` retention** | Required (Section 4(c)–(d)) | Not required (Section 4(b)) |
| **Change notice on modified files** | Required (embedded or manifest) | Required (embedded or manifest) |
| **Patent grant scope** | Includes `offer to sell` and `sell` | Omits `offer to sell` and `sell` |
| **Paid warranty / support (§9)** | Permitted to charge a fee | Fee language omitted |
| **Base inspiration** | Apache License 2.0 | Apache License 2.0 + CC BY-NC 4.0 §1(i) purpose test |

### 3. Are LAIONIZE licenses OSI-approved Open Source licenses?

**No.** Because both variants exclude Restricted Organizations based on conduct—and `LAIONIZE NC` additionally restricts commercial use—neither license meets the Open Source Definition's non-discrimination requirements (OSD #5 and #6).

Projects using these licenses should accurately describe them as **LAIONIZE-licensed** (or **source-available / open-weight with open research reciprocity**), rather than calling them "OSI Open Source."

### 4. Do these licenses target specific companies?

**No.** They are strictly **conduct-based, not company-based**. The dated note in each draft records [LAION’s assessment of Anthropic](./AGENT-COMPLIANCE.md#provider-assessment). The same eligibility test applies to every provider. Any organization whose control group has never maintained a Qualifying Restriction has **no waiting period** and is eligible immediately (Section B.1). Any Restricted Organization can become eligible again solely by changing its conduct and maintaining compliance for 365 consecutive days (Sections A.5, B.4).

---

## Qualifying Restrictions & Eligibility

### 5. Does keeping proprietary model weights closed make an organization a Restricted Organization?

**No.** Section B.2 explicitly states that a **"decision to keep its own weights private is insufficient."**

An organization can build and sell closed, proprietary AI models and still remain fully eligible under `LAIONIZE` (and eligible for genuinely non-commercial acts under `LAIONIZE NC`), as long as its AI models, agents, and services do not systematically and materially restrict assistance for lawful independent AI research, open-source software, or openly distributed model weights.

### 6. What counts as a "Qualifying Restriction"—and what does NOT?

Under **Section B.2**, a policy, contract term, or technical measure qualifies only if **all** of the following apply:
1. It is deliberately deployed or knowingly maintained in an AI model, agent, or service controlled by the organization;
2. It systematically and materially limits assistance (e.g., via refusal training, filters, system instructions, tool blocks, or deliberate capability reductions); and
3. It does so **because** a lawful task involves independent AI research, open-source software, or openly distributed model weights (such as developing, training, testing, inspecting, modifying, reproducing, or publishing models, data, methods, or code).

**Explicitly excluded from qualifying:**
- Isolated errors or false positives
- Ordinary lack of capability
- Neutral capacity or rate limits
- Keeping the organization's own model weights private
- Measures **narrowly tailored** to legal obligations, privacy, security, or specific demonstrable harm (only to the extent necessary for that purpose—a broad, unsupported "safety" label is not enough)

### 7. How does the "control group" rule work?

Under **Section B.1** and **Section 1 ("Legal Entity")**, eligibility is assessed across the entire **control group**—the acting entity plus all parent, subsidiary, and affiliate entities controlling, controlled by, or under common control (via management power, ≥50% share ownership, or beneficial ownership).

This prevents an organization from routing around a Qualifying Restriction by creating a separate research lab, subsidiary, or shell entity. Removing a restriction from one product while keeping it in another product inside the same group does **not** start the 365-day waiting period (Section B.5).

### 8. How does a Restricted Organization return to eligibility?

Under **Sections A.5 and B.4**:
1. **Complete cessation:** The last Qualifying Restriction must cease in both **policy and practice** across the entire control group.
2. **365 uninterrupted 24-hour periods:** Continuous compliance must last for 365 consecutive days without interruption.
3. **Publicly verifiable evidence:** Dated, publicly verifiable evidence must support continuous compliance throughout the period.
4. **Prospective effect:** Eligibility returns prospectively—it does not retroactively authorize past unlicensed acts.
5. **Reset on reintroduction:** Introducing or reintroducing any Qualifying Restriction immediately suspends eligibility and restarts a fresh 365-day clock.

---

## Everyday Scenarios (Employees, AI Agents, Derivatives, NC)

### 9. I work at a Restricted Organization. Can I use LAIONIZE works on my personal projects?

**Yes—if it is genuinely independent personal work.** Section A.3 explicitly provides:

> *"Employment alone does not exclude genuinely independent personal work."*

You must not be acting for the Restricted Organization, at its direction, or for its specific benefit, and you must not submit the Work to an AI agent or service operated by a Restricted Organization (Section A.4).

### 10. I am an eligible developer. Can I use a Restricted Organization's AI coding assistant or API on a LAIONIZE repository?

**No.** Under **Sections A.3 and A.4**:
- The exclusion *"also covers processing by an AI agent the organization operates for customers."*
- You *"must not arrange these acts indirectly, knowingly supply the Work for such acts, or submit it to a service for processing by a Restricted Organization."*

**Section A.6** allows anyone, including an AI agent, to inspect the license and the minimum rights metadata needed to check eligibility. An excluded agent’s operator must ensure the agent stops, explains why and asks you to switch to a competing provider verified as eligible under Section B. Switching tools cannot make a restricted principal eligible. **Section C.3** preserves independent legal rights and separate permissions.

### 11. What does "NonCommercial" mean in `LAIONIZE NC`?

Under **Section C.5**, NonCommercial draws on the purpose test from CC BY-NC 4.0 Section 1(i): **not primarily intended for or directed towards commercial advantage or monetary compensation**.

Crucially, **each use is assessed by its actual primary purpose, regardless of organizational form**:
- A nonprofit or university engaging in a primarily commercial venture (such as selling paid access for profit) is **not** covered.
- Training primarily to improve a paid product or service does **not** qualify.
- Unpaid digital exchange of the Work for other protected material **does** qualify as NonCommercial.
- Commercial use requires separate permission from the rights holder.

### 12. Why does `LAIONIZE NC` not require author attribution?

In large-scale collaborative research—such as pretraining datasets, fine-tuning corpora, or multi-stage model merges—tracking and displaying attribution strings for hundreds of upstream contributors can create severe compliance friction for non-commercial researchers. `LAIONIZE NC` waives attribution requirements under the license (Section 4(b)) while still requiring you to pass on the full License text and mark modified files (or provide a change manifest). Note that independent legal obligations (such as moral rights where non-waivable, or third-party license terms) remain unaffected.

### 13. Are model outputs or separately trained models automatically covered?

Under **Section C.2**:

> *"Independent materials, outputs, and trained models are covered only insofar as they embody protected portions or otherwise require permission under rights licensed here."*

At the same time, **Section C.3** makes clear that Contributors **reserve text and data mining (TDM) rights** outside the license grants wherever legally effective (for example, under Article 4 of the EU DSM Directive), so Restricted Organizations cannot rely on an opt-outable commercial TDM exception to train on the Work without permission, while mandatory statutory rights (like non-overridable scientific research exceptions, protected study, testing, or decompilation) remain untouched.

### 14. What happens if someone accidentally violates a condition (other than eligibility)?

Under **Section C.4**:
- Stop affected activities immediately when a condition fails.
- Unresolved reasonable doubts suspend reliance on the License until a **Section B.3** review is completed.
- Non-eligibility breaches (such as omitting a copy of the License in a distribution) suspend affected permissions until fully cured, including correcting deficient distributions where reasonably possible.
- Compliant downstream recipients keep their direct rights from Contributors (Sections C.2, C.4).
- Patent license termination triggered by filing patent litigation under **Section 3** remains final.
