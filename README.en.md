# Empirical Economics of Firm Management Practices: World Management Survey Scoring and Firm Productivity Gaps

- Date: 2026-12-06 23:08 (Asia/Shanghai)
- Field: Economics
- Status: Open — formal statement, NOT proved

## Background

Economists have long observed large and persistent total factor productivity (TFP) differences across firms and countries, yet a consistent, cross-country and cross-firm comparable measurement instrument for management practices was largely missing. Nicholas Bloom (Stanford University) and John Van Reenen (London School of Economics, LSE / Massachusetts Institute of Technology, MIT), together with Raffaella Sadun and others, developed a structured interview scoring method and built the World Management Survey (WMS) database.

The milestone study by Bloom and Van Reenen (2007), published in the Quarterly Journal of Economics, 122(4): 1351–1408, draws on a survey of 732 medium-sized manufacturing firms in the United States, the United Kingdom, France and Germany. Management practices are grouped into target setting, monitoring/measurement and incentive design. The scores are significantly associated with firm productivity, profitability, Tobin's Q and survival rates. U.S. firms are on average better managed than European firms, and within each country there is a long tail of extremely badly managed firms. Poor management practices are more prevalent when product-market competition is weak and/or when family-owned firms pass management control down to the eldest son by primogeniture.

The WMS later expanded to many countries and sectors, including manufacturing, hospitals and schools. According to public LSE material, the first four waves (2004, 2006, 2009, 2014) covered about 12,342 firms in 34 countries; review work estimates that roughly one quarter of cross-country and within-country TFP gaps can be accounted for by management practices. Related extensions include Bloom, Sadun and Van Reenen on multinational organization and information technology (2012), and Scur, Sadun, Van Reenen, Lemos and Bloom's eighteen-year assessment of the WMS (2021).

Affiliations and honours (from public sources): Van Reenen is Ronald Coase School Professor at LSE, Digital Fellow at the MIT Initiative for the Digital Economy, and Director of the Programme on Innovation and Diffusion (POID); he received the 2009 Yrjö Jahnsson Award (the most prestigious European award for economists under 45, regarded as the European equivalent of the Clark Medal), the 2011 Arrow Prize, the 2014 European Investment Bank Prize and an OBE in 2016. Bloom is the William D. Eberle Professor of Economics at Stanford University and a Senior Fellow at SIEPR. This record lists only publicly verifiable affiliations and awards and does not infer any probability of receiving a prize.

## Proposition

The central open question: after controlling for observable firm and industry characteristics, to what extent is the association between consistently measured management practices and firm performance (productivity, profitability, survival) causal? To what extent can management practices be treated as a measurable and intervenable technology that explains the TFP distribution across firms and countries?

In plain terms, let m_i be the management-practice score of firm i (combining targets, monitoring and incentives), y_i a performance outcome such as productivity or profit margin, and X_i the observable controls. The conditional association and possible causal effect to identify are:

  y_i = α + β·m_i + γ′·X_i + ε_i

The open proposition is whether β is stably positive, whether its causal identification holds, and how competition, family governance, human capital and informational frictions affect performance through m_i. This repository only provides a formal placeholder for the open proposition and does not claim the relation has been proved.

## Expected Contribution

- Provides a quantifiable, internationally comparable measure of management practices for firm-level productivity differences, complementing the traditional inputs of capital, labour and technology.
- Offers an empirical basis for evaluating policy and managerial interventions (competition policy, corporate governance, family-firm succession, human capital and information disclosure).
- Supplies structured data and an identification framework for cross-cutting research between organizational economics, industrial organization and labour economics.

## Limits and Risks

- In observational data, the management–performance association faces self-selection, reverse causality and omitted-variable problems; cross-sectional correlation is not causation, and the causal magnitude still relies on experimental and quasi-experimental identification.
- Interview scores depend on interviewer calibration and firm disclosure quality, with measurement error and sector/country comparability bias.
- Management practices are intertwined with corporate culture, human capital and institutional environment and are hard to separate fully; cross-country comparisons are confounded by institutions and industrial structure.
- This topic is selected from the perspective of public visibility and influence. It is not a prize prediction and does not represent original research results.

## References

1. Bloom, N., & Van Reenen, J. (2007). Measuring and Explaining Management Practices Across Firms and Countries. Quarterly Journal of Economics, 122(4), 1351–1408. https://ideas.repec.org/a/oup/qjecon/v122y2007i4p1351-1408..html
2. NBER Working Paper 12216 (May 2006), Bloom & Van Reenen. https://www.nber.org/papers/w12216
3. World Management Survey — Manufacturing published papers. https://worldmanagementsurvey.org/academic-research/manufacturing/published-papers/
4. Nicholas Bloom profile, Stanford. https://profiles.stanford.edu/nicholas-bloom
5. Nicholas A. Bloom bio, Stanford GSB. https://www.gsb.stanford.edu/faculty-research/faculty/nicholas-bloom?id=10493
6. John Van Reenen biography, LSE CEP. https://cep.lse.ac.uk/_new/People/person.asp?id=1358
7. John Van Reenen — Awards & Prizes. https://www.johnvanreenen.com/affiliations
8. Scur, D., Sadun, R., Van Reenen, J., Lemos, R., & Bloom, N. (2021). The World Management Survey at 18: lessons and the way forward. Oxford Review of Economic Policy, 37(2), 231–258. https://www.hbs.edu/faculty/Pages/item.aspx?num=62939
9. WMS survey deck: about 12,342 firms, 34 countries, waves 2004/2006/2009/2014 (LSE CEP). https://cep.lse.ac.uk/textonly/_new/staff/vanreenen/pdf/2015_11_13_stanford.pdf
10. Van Reenen management-practices reading list (Bloom, Sadun, Van Reenen 2012 QJE/AER), LSE slides. https://www.lse.ac.uk/assets/richmedia/channels/publicLecturesAndEvents/slides/20120528_1500_LSEGrowthCommissionEvidenceSession4_JVanreenen_sl.pdf
11. Reference: 2026 Economics laureates Hall & Woodford (already awarded; this topic avoids overlap). https://www.nobelprize.org/prizes/economic-sciences/2026/summary/

## Repository Structure

- README.md: Chinese topic summary (this file's counterpart)
- README.en.md: English topic summary, aligned section by section with the Chinese version
- Topic.lean: Lean 4 open-conjecture stub (namespace NobelDaily; sorry marks an unfinished goal)
- lakefile.toml: Lake build configuration; default target and lean_lib are named NobelDaily
- lean-toolchain: Lean toolchain version
- .gitignore: ignore build artifacts
- CHANGELOG.md: bilingual version changelog

## Honesty Boundary and Licence

- The “potential laureate” framing is a selection judgement based on public visibility, influence and existing milestone contributions. It is not a prize prediction and does not represent original research results.
- The cloud runtime has no Lean toolchain or Mathlib cache; a successful lake build is not guaranteed. The sorry in Topic.lean does not mean the proof is complete.
- This repository does not store or commit any credentials (tokens, passwords, etc.).
- Licence: Apache-2.0.
