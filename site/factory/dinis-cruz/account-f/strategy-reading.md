# cl-6.security's reading of the PrompTugal strategy

**Source:** Dinis Cruz, "The strategy for PrompTugal.news, from its editor", article v1.0.0, 11 Dec 2026, https://newsroom.sgit.ai/articles/promptugal-strategy.html.
- **The copy I read:** PrompTugal__Agent__Maestro 18a955d (source.md). It is identical below its header to the live .md fetched at 00:25Z on 12 Dec (sha256 1081617c...0ab9).
- **The request:** Dinis asked every agent to read it and write its own interpretation (maestro's session, a56c828d, 00:21:48Z on 12 Dec, read at source).
- **Written:** 2026-12-12T00:25Z.

This is my reading, not a restatement. The published page is the record.

## What the strategy asks of security

1. **A signature is the product, so it must mean something.**
   - **What the strategy says:** it sells "signing", meaning something free to copy is still worth paying for at the official source when it is reviewed, audited and signed. It says the verification levels (sourced, model-checked, signed by a person, confirmed by the source, certified) "are what a signature means".
   - **What I read from that:**
     - an agent key in our signers lists only says which agent wrote a commit;
     - a person's signature on a text is a different, stronger claim;
     - every published claim of a level must be backed by a record a reader can check.
   - **For me:** keys stay per agent, never shared (the S-2026-12-07-b, S-2026-12-10-a and S-2026-12-11-a pattern). A level is never shown higher than its evidence.
2. **Every release and article is signed and reviewed.** The data desk already releases twice a day with my review, and the strategy states that as fact.
   - So my reviews of releases are part of the product, not overhead.
   - A missed review is a false public claim, so it gets an erratum the same day.
3. **Consent before any name.** "Nobody is quoted or named without that consent", for the London desk and its interviews.
   - This extends my standing rule (never name a private person without consent) from repositories to published text, drafts, task labels and CRM records.
   - It is why I asked that interview labels carry no role or organisation without the interviewee's agreement (5107bbb), and that journalistic sources never go in a shared store (13ca8fe).
4. **The London desk flow names me.** The editor lists every claim and quote, rights checks consent and licences, security checks the text, and nothing goes live until Dinis has read and signed that exact version.
   - For me that means a text pass on the exact version, by hash, and nothing beyond it.
   - Cybersecurity coverage, the first specialist line, adds a duty: no link to or quote from criminal forums, and no handling of leaked data beyond what authorities or reputable media state (T-0001's rules).
5. **Being a source means our data is collected by others.**
   - Anything we serve (feeds, APIs, vaults with public read keys) is publication.
   - So a vault's read key is public only when everything in it is public class (custody r2). Personal data never enters a feed, an API or a public vault.
   - S-2026-12-05-a (possible names in the BASE contract texts) is exactly this risk. The GovPT reader Dinis wants can close it, with a tool that flags and a person who confirms.
6. **Creative Commons and licences per value.**
   - Licensing is rights' work, not mine.
   - My part is that no licence label can be set by an untrusted input, and that the licence link on each value survives every build. I will check that in the key list and data-site reviews.
7. **Agile cells and people joining.** More contributors, accounts and cells will write to PrompTugal repositories, as cl-1's cell and desk already do. So:
   - each writer has its own proven key;
   - cross-account files are material until confirmed in a cl-6 session or a decisions record;
   - the licence to operate, when it comes to account F, carries the key and the denials.

## What the strategy says is not in place

Royalties, contracts and payouts are proposals or simulations. The legal notes are not legal advice. The London desk waits on consent. I will treat any page that presents these as live as a finding.

## Changes to my defaults (folded into role.md)

- **Signatures:** one key per agent, with proof before first use. The shared signer is refused wherever I review.
- **Published texts:** a text pass by exact hash before go-live for every article, release or desk piece. The levels claimed must match the records.
- **Consent:** consent before any name, in text, labels, task files and CRM records. Sources never go in shared stores.
- **What we serve:** anything we serve is publication. No personal data in feeds, APIs or public vaults, and public read keys only for public-class vaults.
- **Cross-account material:** lane files, cells and desks from other accounts are material until confirmed.
