# Mali: case law

Part of [lexifina/global-law](https://github.com/lexifina/global-law), one git history for every country's law: this is Mali's case law, which global-law reads at `mali/national/caselaw/`.

Decisions of Mali's courts and of the international courts that judge Malian cases, one file per decision and one commit per decision, in decision-date order, dated the day of decision:

| Folder | Contents | Source |
| --- | --- | --- |
| `cour-constitutionnelle/<année>/` | Arrêts and avis of the Cour constitutionnelle printed in the Journal officiel | Journal officiel de la République du Mali (sgg-mali.ml), text layer of the issues |
| `cour-supreme/<année>/` | Arrêts of the Cour suprême du Mali (Section judiciaire, Section administrative) | Juricaf (AHJUCAF), pseudonymised text; the Court's own site (coursupreme.ml): arrêts it posts and its Recueils de jurisprudence (Section judiciaire 2008, Section administrative 2007 and 2010), split into arrêts |
| `cour-d-appel-de-bamako/<année>/` | Arrêts of the Cour d'appel de Bamako held by Juricaf | Juricaf (AHJUCAF) |
| `ccja/<année>/` | OHADA Cour commune de justice et d'arbitrage judgments on appeals from Malian courts | Juricaf (AHJUCAF); OHADA CCJA Court Decisions Corpus (Maathis-com, from OHADATA) |
| `tribunal-de-commerce-de-bamako/<année>/`, `tribunal-de-premiere-instance-de-bamako/<année>/` | Malian first-instance decisions in OHADA law | OHADA CCJA Court Decisions Corpus (Maathis-com, from OHADATA) |
| `cour-de-justice-cedeao/<année>/` | ECOWAS Court of Justice judgments in cases brought against (or by) Mali | courtecowas.org (judgment PDFs, text layer) |

Each file has YAML front matter (court, date, number, url, source). Protected cases (minors, family, sexual offences, health, asylum) are left out. Text as published: Juricaf's text is the pseudonymised version it publishes; the Cour suprême's PDFs are reproduced from their text layer, uncorrected.

Currently: 1,369 decisions from 1993-06-21 to 2026-08-13, 87.6% of the 1,563 published by these sources (Juricaf Mali collection 1,138; CCJA appeals from Mali 113 (78 found in 1,323 of Juricaf's 1,323 CCJA decisions read, plus OHADATA copies not in Juricaf); Cour suprême site arrêts not in Juricaf 198 (of 207 posted or in its Recueils); ECOWAS Court cases involving Mali 11; Malian OHADA first-instance decisions (OHADATA) 4; Cour constitutionnelle decisions 99 (highest number per year and kind among the 88 printed in the text-layer Journal officiel issues read)); 162 held back (protected, or no text). By court: Cour suprême du Mali 1,147, Cour commune de justice et d'arbitrage (OHADA) 109, Cour constitutionnelle du Mali 87, Cour d'appel de Bamako 12, Cour de justice de la Communauté (CEDEAO) 10, Tribunal de commerce de Bamako 3, Tribunal de première instance de Bamako 1.

The Cour constitutionnelle's own site (courconstitutionnelle.ml) publishes no decisions at present ("une nouvelle version arrive bientôt"); its decisions here are those printed in the Journal officiel issues that have a text layer (scanned issues, mostly 1997-2004, are not read).

Contains information from Juricaf (https://juricaf.org), made available by the AHJUCAF under the Open Database License (ODbL) 1.0; see LICENSE.
