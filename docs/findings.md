# Research findings and action plan

As of 29 December 2026.

## Recommendation

Start with epidemiology, on papers that use public health datasets. Build a workspace that links each claim in a paper to the code and data behind it. Spend six weeks on one working paper and about ten interviews, then decide whether to continue.

- **Why epidemiology:** medicine has the most AI flags of any field, very few papers share code, and journals are starting to ask for it.
- **Second field to explore:** economics. Its papers often come with code and data, so it is the easier place to test the software.
- **Why not machine learning first:** it already shares far more code, and the closest existing tools target it.
- **Main risk:** epidemiology papers often lack code, and their data is often restricted. Public datasets such as NHANES, the US national health survey, avoid the second problem but not the first.
- **Main change to the original idea:** getting code to run is becoming a commodity. The open part is helping a human reviewer judge whether the code supports the claim.

## Which fields have the most mistakes

The recent news about AI flagging papers is real, but it is mostly about recent papers, and most flags are unconfirmed. [Science Audit](https://scienceaudit.ai/) listed about 14,500 papers questioned over 30 days in late 2026. It says a listing is not a finding of error or fraud. The historic cases we found are isolated, such as [century-old boiling point measurements](https://www.ungerai.com/articles/scientific-paper-wrong-unit-of-trust.html).

| Field | Papers flagged | Per 100,000 articles since 2013 |
| --- | ---: | ---: |
| Biology | 3,512 | 140.3 |
| Neuroscience | 919 | 106.3 |
| Immunology | 538 | 66.8 |
| Medicine | 5,428 | 38.3 |
| Pharmacology | 138 | 32.3 |
| Physics and astronomy | 554 | 29.0 |
| Computer science | 324 | 10.2 |
| Engineering | 602 | 7.9 |

Source: [Sulat, 27 December 2026](https://news.sulat.com/2026/12/27/ai-science-paper-audits/), from Science Audit flags and OpenAlex article counts.

These figures show where checkers looked as much as where errors are. Journals that publish their data get checked most. Epidemiology is not listed separately.

In Science Audit's random sample of 1,458 papers with readable data, a second AI reproduced at least one inconsistency in 14%. Of 183 authors who replied to emails, 89 confirmed an error.

### Other ways to measure it

| Measure | What it shows | Result |
| --- | --- | --- |
| [Retractions, 2000 to 2024](https://arxiv.org/html/2511.21176v2) | Mostly fraud and fake peer review, not honest mistakes | Electrical engineering and computer science 34 per 10,000 papers; clinical and life sciences 15; physics 3.5 |
| [AI check of 2,500 machine learning papers](https://arxiv.org/html/2512.05925v1) | Mistakes in text and formulas, mostly minor | 4.7 per paper on average; experts confirmed 83% of the flags they checked |
| [Economics and political science reruns](https://meta-analysis.cz/reproducibility/paper/) | Whether shared code gives the published result | Over 85% reproduced; about 25% of studies had coding errors |
| [Biomedical notebooks](https://academic.oup.com/gigascience/article/doi/10.1093/gigascience/giad113/7516267) | Whether shared notebooks run | Of 10,388 rerun, 1,203 ran without errors and 879 gave identical results |
| [Health database studies](https://www.nature.com/articles/s41467-022-32310-3) | Whether epidemiology-style results can be rebuilt | 150 studies; typical result matched, but individual ones ranged from 0.3 to 2.1 times the original |
| [COVID-era disease modelling papers](https://medrxiv.org/content/10.1101/2023.10.11.23296911v1.full-text) | Whether code is shared and reproduces the paper | Of 100 random papers, 19 linked to code and 4 were fully reproduced |

No source we found ranks fields by quality of review. Agreement between two reviewers is low everywhere, with an [average correlation of 0.34](https://pmc.ncbi.nlm.nih.gov/articles/PMC11804526/), and appears no better in natural sciences than in social sciences.

### Epidemiology compared with machine learning

| | Epidemiology and health | Machine learning |
| --- | --- | --- |
| Code sharing | [9.5% in 2022](https://discovery.dundee.ac.uk/ws/portalfiles/portal/140252917/Pharmacoepidemiology_and_Drug_-_2024_-_Tazare_-_Sharing_Is_Caring_International_Society_for_Pharmacoepidemiology_Review.pdf) in one drug epidemiology journal; [about 0.1%](https://www.bmj.com/content/382/bmj-2023-075767) across medicine, 2016 to 2021 | [69% in 2024](https://arxiv.org/pdf/2606.16974) at AI conferences, counting papers that link to code |
| Reproduction by AI agents | [20 of 33](https://www.biorxiv.org/content/10.64898/2026.05.08.723611v1.full) recent biomedical papers | [24% of 423 runs](https://arxiv.org/html/2612.03381) on 47 papers |
| Main obstacle | Restricted data and missing code | Computing cost and complex setup |
| Competition | Few tools found | Several, including FactReview |

The two reproduction figures come from different tests, so they are not a direct comparison.

Epidemiology also has a visible quality problem that needs only public data. Simple one-factor studies using NHANES rose from [about 4 a year to 190 in the first nine months of 2024](https://pmc.ncbi.nlm.nih.gov/articles/PMC12061153/). In a depression example, 15 of 28 reported links lost significance after a standard correction.

## Where the idea is weak

1. **Reviewers may not be allowed to use it.** [Elsevier](https://www.elsevier.com/about/policies-and-standards/generative-ai-policies-for-journals) tells reviewers not to upload any part of a submitted manuscript into an AI tool. Start with published papers and preprints, or with authors checking their own work.
2. **Reviewers may not want more work.** At Springer Nature, only [about 25% of reviewers](https://www.chorusaccess.org/wp-content/uploads/SN-Open-Code-_-CHORUS-webinar_June2026.pdf) reported checking the code, even when it was offered in a ready-to-run container.
3. **Running is not the same as correct.** Code can run perfectly and still use the wrong method.
4. **Missing material is the bigger obstacle.** In a [political science study of 384 papers](https://yiqingxu.org/papers/2026_ai/AI_reproducibility.pdf), an AI workflow fully reproduced 94% of the papers whose code and data were accessible. Of the 147 that fell short, 133 had no package or restricted data.
5. **It is unclear who pays.** Reviewers are usually unpaid. Authors, journals and research institutions are more likely buyers.

## What already exists

| Type | Examples | What it leaves open |
| --- | --- | --- |
| AI paper checkers | [Refine, Reviewer3, q.e.d Science and others](https://peerreviewai.org/compare/ai-peer-review-tools), from free to about $50 a paper | Their descriptions cover the manuscript; none mentions running code |
| Mass audits | [Science Audit](https://scienceaudit.ai/), [Blacklight](https://blacklight.science/posts/papers-report-rng-data/) | They flag papers after publication and leave the judging to others |
| Claim and code checkers | [FactReview](https://github.com/DEFENSE-SEU/FactReview), [Paper-Reproducibility Agent](https://1a1a11a.github.io/2026_paper_reproduce/) | FactReview targets machine learning and is command-line only |
| Replication engines | [Institute for Replication](https://www.i4replication.org/blog/the-ai-replication-engine-first-experiments-and-whats-next) | Focused on social science; not yet public when last described |
| Runnable containers | [Code Ocean](https://www.chorusaccess.org/wp-content/uploads/SN-Open-Code-_-CHORUS-webinar_June2026.pdf), used by Springer Nature | Authors do the setup; claims are not linked to code |
| Human code checks | [CODECHECK](https://sje30.github.io/talks/codecheck26-04.html) | Confirms that code runs, not that the results are valid |

FactReview is the closest competitor. In its authors' own [36-paper study](https://arxiv.org/html/2604.04074v5), reviewers using it found 9.4 issues per paper instead of 5.6, in 25 minutes instead of 96.

**The gap to test** is a visual workspace for people who are not software engineers. It would handle R as well as Python, and say plainly what cannot be checked because code or data is missing.

## First version

Take one published epidemiology paper with public data and shared code, make it run in Docker, and link its main claims to the code behind them. The notebook-style editor, collaboration features and automatic GitHub export can wait.

The paper sits on the left. Clicking a claim opens the code that produced it, the rerun result and a status:

| Status | Meaning |
| --- | --- |
| Matches | The rerun gives the published number |
| Differs | The rerun gives another number, shown side by side |
| Cannot check | Code or data is missing, with the missing item named |
| Needs judgment | The code runs, but the method is a question for the reviewer |

**First paper:** public dataset, public R or Python code with a licence that allows reuse, runs on a laptop in minutes, and a method the team can judge.

**Second paper:** one with no shared code, the normal case in this field. Test whether an agent can rebuild one table from the methods section. Label the result as a reconstruction, not the authors' analysis.

**Rules:** run outside code in an isolated container, as [NeurIPS advises its reviewers](https://neurips.cc/Conferences/2025/ReviewerGuidelines). Use no unpublished manuscripts. Never call a paper wrong or fraudulent; show the difference and let a person decide.

## Customer interviews

| Who | How many | What to learn |
| --- | ---: | --- |
| Epidemiologists who review regularly | 4 | How they review today and where they give up |
| Journal editors or statistical editors | 2 | What they may allow, and whether they have a budget |
| Authors about to submit | 2 | Whether they would check their own paper first |
| People who already check code, such as CODECHECK volunteers | 2 | What takes the most time |

1. Tell me about the last paper you reviewed. What did you do, step by step?
2. How long did it take, and which part took longest?
3. When did you last doubt a result? What did you do about it?
4. Have you ever opened or run an author's code? What happened?
5. When code or data was missing, what did you do?
6. Which tools do you use when reviewing, and what does the journal allow?
7. Has a serious error got past you or a colleague? How was it found?
8. Who would have to approve a new tool, and who would pay?
9. Who else should we talk to?

Ask about past behaviour before showing anything. Show the demo only in the last five minutes.

## Six-week action plan

**Week 1: agree on the focus**

- [ ] Confirm or change the epidemiology focus
- [ ] List five papers to check and ten people to interview
- [ ] Pick the first paper

**Weeks 2 and 3: prove it by hand**

- [ ] Run the first paper's code in Docker and record every fix needed
- [ ] Link its five main claims to the code by hand
- [ ] Try FactReview on the same paper and note where it fails
- [ ] Hold the first four interviews

**Weeks 4 and 5: build the smallest demo**

- [ ] Show the paper beside the code on a simple page
- [ ] Automate the step that took longest by hand
- [ ] Test a second paper that has no shared code
- [ ] Hold six more interviews

**Week 6: decide** to continue, change direction or stop

Proposed targets, not industry benchmarks:

- At least 5 of 10 people describe checking results or code as a real problem, without being prompted.
- At least 3 agree to use the demo on a paper they choose.
- At least 1 editor or institution says how it could be allowed and paid for.
- A reviewer finds the code behind a claim faster with the demo than without it.

If reviewers like it but cannot use it, switch to authors checking their own papers before submission. [The BMJ](https://www.bmj.com/content/384/bmj.q324.full) now requires analysis code with all research it publishes, and the [American Journal of Epidemiology](https://academic.oup.com/aje/article/195/11/2681/8789968) wants code included at submission.
