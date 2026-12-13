# The RIG-I/MDA5-MAVS Cytosolic RNA-Virus Sensing Axis: DExD/H-box Helicase Pattern Recognition, the 5'-Triphosphate RNA Ligand, and Mitochondrial Antiviral Signaling

- **Date:** 2026-12-14 07:10 (Asia/Shanghai)
- **Field:** Physiology or Medicine (innate immunity / viral nucleic-acid sensing)
- **Status:** Open — formal statement, NOT proved (open proposition, formal placeholder only, proof not completed)
- **Topic (CN recorded in README.md):** RIG-I/MDA5-MAVS cytosolic RNA-virus sensing axis

> Honesty boundary (required): this repository records a publicly listed "Nobel-worthy" candidate topic. "Nobel-worthy" is a topic-selection judgment based on public visibility and influence; it is **not a prize prediction and reports no original research**. The cloud runtime has no Lean toolchain or Mathlib cache, so `lake build` is not guaranteed, and `sorry` does not mean a proof has been completed.

## 1. Background

Mammalian innate immunity must, within hours and independently of adaptive immunity, detect conserved microbial features (PAMPs) of invading pathogens and mount the antiviral interferon response. Viral RNA produces during replication structural features absent from normal host mRNA: a 5'-triphosphate end (5'-ppp, left by direct initiation of viral polymerases), uncapped and unmodified double-stranded RNA (dsRNA), and long double-stranded replication intermediates. Membrane Toll-like receptors (TLR3/7/8) were already known to sense some viral nucleic acids in the endosomal compartment, but whether a separate cytosolic RNA sensor exists and how the host distinguishes processed self-RNA from unprocessed viral RNA remained unclear.

In 2004 Takashi Fujita's group at the Institute for Virus Research, Kyoto University, used cDNA expression cloning to identify **RIG-I (retinoic acid-inducible gene I, Ddx58)** as the key DExD/H-box RNA helicase sensor for cytosolic dsRNA-induced interferon-beta. Together with Shizuo Akira's group at Osaka University, the work established the RIG-I-like receptor (RLR) family — RIG-I, MDA5, LGP2 — that divides recognition of RNA viruses, and the mitochondrial adaptor **MAVS (also named IPS-1/VISA/Cardif)**, identified independently by four laboratories in 2005, relays the signal to TBK1-IRF3/IRF7 and NF-kappaB to induce type-I interferons and antiviral ISGs. In 2006 two independent groups showed that the true RIG-I ligand is the viral RNA 5'-triphosphate end rather than generic dsRNA, explaining the molecular basis of self/non-self discrimination.

## 2. Key Researchers and Institutions

- **Takashi Fujita**, Graduate School of Biostudies / Institute for Virus Research, Kyoto University, corresponding author of the RIG-I discovery; first author Mitsutoshi Yoneyama.
- **Shizuo Akira**, Laboratory of Host Defense, Research Institute for Microbial Diseases, Osaka University, co-author of IPS-1 and corresponding author of the RIG-I/MDA5 knockout division-of-labor study; core team Hiroki Kato, Osamu Takeuchi, Taro Kawai.
- **MAVS adaptor, identified independently by four groups in 2005 (parallel, single inventor not applicable):**
  - Rashu B. Seth, Lijun Sun, Chin-Kai Ea, Zhijian J. Chen, UT Southwestern, *Cell* (only group to localize it to the outer mitochondrial membrane);
  - Taro Kawai, K. Takahashi, S. Sato, ..., Shizuo Akira, *Nature Immunology* (IPS-1);
  - L. G. Xu, Y. Y. Wang, K. J. Han, L. Y. Li, Z. Zhai, Hong-Bing Shu, Wuhan University, *Molecular Cell* (VISA);
  - Etienne Meylan, J. Tschopp et al., University of Lausanne, *Nature* (CARDIF, shown to be cleaved by the HCV NS3/4A protease).
- Ligand recognition: Veit Hornung & Gunther Hartmann (University of Bonn); Andreas Pichlmair & Caetano Reis e Sousa (Oxford / London Crick).

## 3. Milestone Papers and Evidence

1. **Yoneyama, Kikuchi, Natsukawa, Shinobu, Imaizumi, Miyagishi, Taira, Akira & Fujita (2004)**, *Nature Immunology* 5(7):730-737, DOI 10.1038/ni1087: functional cDNA-library screen for IRF reporters induced by poly(I:C) identified RIG-I as a DExD/H-box RNA helicase with tandem CARDs; intact helicase ATPase activity mediates dsRNA signaling, the CARD transduces downstream signals, activating NF-kappaB and IRF-3 and inducing type-I interferon.
2. **Yoneyama, Kikuchi, Matsumoto, Imaizumi, Miyagishi, Taira, Foy, Loo, Gale, Akira & Fujita (2005)**, *Journal of Immunology* 175(5):2851-2858, DOI 10.4049/jimmunol.175.5.2851: systematic comparison of shared and unique functions of RIG-I, MDA5 and LGP2, establishing the RLR family.
3. **Kato, Takeuchi, Sato, Yoneyama, Yamamoto, Matsui, Uematsu, Jung, Kawai, Ishii, Yamaguchi, Otsu, Tsujimura, Koh, Reis e Sousa, Matsuura, Fujita & Akira (2006)**, *Nature* 441:101-105: RIG-I and MDA5 knockout mice show differential recognition — RIG-I senses paramyxoviruses, vesicular stomatitis virus (VSV), Japanese encephalitis virus and influenza, whereas MDA5 specifically senses picornaviruses such as encephalomyocarditis virus (EMCV).
4. **MAVS/IPS-1/VISA/Cardif (2005, four concurrent independent groups):**
   - Seth, Sun, Ea & Chen (2005), *Cell* 122(5):669-682, DOI 10.1016/j.cell.2005.08.012: MAVS (mitochondrial antiviral signaling), N-terminal CARD and C-terminal transmembrane domain anchored to the outer mitochondrial membrane, downstream of RIG-I and upstream of IRF3/NF-kappaB phosphorylation; RNAi silencing allows uncontrolled viral replication;
   - Kawai et al. (2005), *Nature Immunology* 6(10):981-988 (IPS-1);
   - Xu, Wang, Han, Li, Zhai & Shu (2005), *Molecular Cell* 19:727-740 (VISA);
   - Meylan et al. (2005), *Nature* 437:1167-1172 (CARDIF), showing cleavage by the hepatitis C virus (HCV) NS3/4A serine protease to escape immunity.
5. **Hornung, Ellegast, Kim, Brzozka, Jung, Kato, Poeck, Akira, Conzelmann, Schlee, Endres & Hartmann (2006)**, *Science* 314:994-997, DOI 10.1126/science.1132505: uncapped 5'-triphosphate RNA (3pRNA) is the RIG-I ligand; 5' capping or nucleoside modification (eukaryotic post-transcriptional processing) abolishes detection, phosphatase treatment abolishes the response, and 5'-ppp RNA binds RIG-I directly.
6. **Pichlmair, Schulz, Tan, Naslund, Liljestrom, Weber & Reis e Sousa (2006)**, *Science* 314:997-1001, DOI 10.1126/science.1132998: influenza A infection does not generate abundant dsRNA; RIG-I is activated by viral genomic single-stranded RNA bearing 5'-phosphates, and influenza NS1 binds RIG-I to antagonize this response.

**Precursors (honest note):** the interferon concept was introduced by Isaacs & Lindenmann (1957), and the membrane TLR sensing axis was established by Akira and others in the 1990s-2000s; both are separate prior work. This topic focuses on the cytosolic RLR-MAVS axis and does not repeat TLR or cGAS-STING (cytosolic DNA sensing, recorded separately).

## 4. Applications and Production Methodology

- **Applications:** broad-spectrum antivirals and vaccine adjuvants. 5'-ppp short double-stranded RNA as a RIG-I agonist can serve as a broad innate-immune adjuvant/antiviral lead for influenza, SARS-CoV-2, RSV and other RNA-virus vaccines and for tumor immune activation; dysregulation of RIG-I signaling also relates to autoinflammation, autoimmunity (e.g. gain-of-function RIG-I mutations) and chronic infection, making it an immunomodulatory target.
- **Methodology (research and reagent level):**
  1. Ligand preparation: in-vitro transcription (IVT) of short blunt 5'-triphosphate dsRNA (3pRNA), with phosphatase dephosphorylation, 5' capping or nucleoside modification as negative controls;
  2. Reporter and readout: transfect HEK293-type cells with RIG-I expression plasmid plus IFN-beta promoter luciferase reporter, measuring IRF3/NF-kappaB activation and IFN-beta secretion;
  3. Genetic validation: RIG-I/MDA5/MAVS knockout or knockdown cells and mice comparing IFN induction across viruses (VSV, SeV, EMCV, influenza);
  4. Structural and biochemical: purify RIG-I helicase/CTD with 5'-ppp dsRNA complexes and measure ATPase, binding affinity and conformational change;
  5. Clinical translation: RIG-I agonists are mostly synthetic RNA ligands or liposomal delivery entering early adjuvant/anti-tumor trials, with control of systemic IFN-overrelease cytokine risk.

## 5. Open Problem (qualitative record, not a single provable theorem)

Given a viral RNA sample, can a quantitative self/non-self criterion be built: systematically mapping 5'-phosphorylation state, blunt/overhang ends, duplex length, nucleoside modification and secondary structure onto the differential activation thresholds of RIG-I and MDA5, and characterizing how MAVS aggregation (prion-like polymerization) on the mitochondrial/peroxisomal/MAM membrane quantitatively amplifies output to the TBK1-IRF3 and NF-kappaB branches, explaining how viruses (NS1, NS3/4A, V protein) interrupt this axis at the molecular level.

## 6. Expected Contribution

- Clarifies the molecular signature of cytosolic RNA-virus recognition (5'-ppp, blunt short dsRNA, long-dsRNA division), completing the third nucleic-acid sensing axis alongside TLR (endosomal) and cGAS-STING (cytosolic DNA);
- Provides a targetable receptor-adaptor framework for broad-spectrum antiviral adjuvants, vaccines and autoinflammatory disease;
- Reveals the mitochondrion as an antiviral signaling platform beyond its metabolic role.

## 7. Limitations and Risks

- "Nobel-worthy" is a topic-selection judgment based on public heat and influence, **not a prize prediction and not original research**; this direction carries no separate Clarivate Citation Laureate endorsement (the 2025 cGAS-STING citation laureate belongs to the cytosolic DNA axis, recorded separately, and the citation text does not cover the RLR axis). Fujita, Akira, Chen, Shu and Tschopp have not received the Nobel Prize in Physiology or Medicine for this axis to date.
- The MAVS adaptor was named independently by four laboratories in 2005 (MAVS/IPS-1/VISA/Cardif); contributions are dispersed and a single laureate assignment would be misleading. Chen ZJ is better known for cGAS-STING; here he is listed only as one MAVS co-discoverer and is not merged into the DNA-axis narrative.
- The RIG-I ligand was revised from generic "dsRNA" to "5'-ppp blunt short dsRNA", with MDA5 sensing long dsRNA and nucleoside-modification evasion; details remain debated structurally and across species, and viral antagonism is diverse.
- Systemic RIG-I agonist induction of IFN carries cytokine-storm and autoinflammation risk; clinical dosing and delivery are immature.
- `candidateStatement` is a placeholder True, `sorry` is unproved, the cloud has no Lean/Mathlib, and lake build is not guaranteed.

## 8. References

- Yoneyama, Kikuchi, Natsukawa, Shinobu, Imaizumi, Miyagishi, Taira, Akira & Fujita 2004, *Nature Immunology* 5:730-737, DOI 10.1038/ni1087 (RIG-I discovery) — https://www.nature.com/articles/ni1087
- Yoneyama et al. 2005, *Journal of Immunology* 175:2851-2858, DOI 10.4049/jimmunol.175.5.2851 (RIG-I/MDA5/LGP2 family)
- Kato et al. 2006, *Nature* 441:101-105 (RIG-I vs MDA5 knockout division)
- Seth, Sun, Ea & Chen 2005, *Cell* 122:669-682, DOI 10.1016/j.cell.2005.08.012 (MAVS, mitochondrial localization) — https://www.cell.com/fulltext/S0092-8674(05)00816-0
- Kawai et al. 2005, *Nature Immunology* 6:981-988 (IPS-1); Xu et al. 2005, *Molecular Cell* 19:727-740 (VISA); Meylan et al. 2005, *Nature* 437:1167-1172 (CARDIF / HCV NS3/4A cleavage)
- Hornung et al. 2006, *Science* 314:994-997, DOI 10.1126/science.1132505 (5'-ppp RNA as RIG-I ligand) — https://www.science.org/doi/10.1126/science.1132505
- Pichlmair et al. 2006, *Science* 314:997-1001, DOI 10.1126/science.1132998 (influenza ssRNA 5'-phosphate activates RIG-I, NS1 antagonism) — https://www.science.org/doi/10.1126/science.1132998
- Clarivate Citation Laureates 2025 official press release (cGAS-STING group, DNA axis, boundary reference) — https://ir.clarivate.com/news-events/press-releases/news-details/2025/Clarivate-Unveils-Citation-Laureates-2025---Highlighting-Nobel-Class-Research-with-Global-Impact/default.aspx
- Kato & Fujita, "Cytoplasmic Viral RNA Sensors: RIG-I-Like Receptors" review (PMC7151769) — https://pmc.ncbi.nlm.nih.gov/articles/PMC7151769/

## 9. Repository Structure

```
doubao-nobel-rig-i-mavs-rna-viral-sensing-skill/
├── README.md          # Chinese abstract (this project's Chinese file)
├── README.en.md       # English version aligned section by section
├── Topic.lean        # Lean 4 open-problem stub (namespace NobelDaily, sorry unproved)
├── lakefile.toml     # lake config, lean_lib NobelDaily
├── lean-toolchain    # leanprover/lean4:v4.37.0-rc1
├── .gitignore        # ignores /.lake, *.olean, *.ilean, lake-manifest.json
└── CHANGELOG.md      # 0.1.0 initial entry (bilingual)
```

## 10. License

This repository is licensed under the **Apache License 2.0**. It is for public topic recording and research tracking only and constitutes no medical or investment advice.
