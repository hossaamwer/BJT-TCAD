# BJT TCAD

[Team report](./BJT_Report.docx) · [Silvaco Victory Device decks](./decks)

Run DeckBuild from the decks folder so that each run can find the structures saved by earlier simulations.

| Part | Deck | Result |
| --- | --- | --- |
| A | partA_npn_structure.in | npn_eq.str with a 0.40 µm base depth |
| A4 | partA_no_buried.in | Separate structure without the buried layer |
| B | partB_gummel.in | Gummel plot, beta and fine sweep around 0.65 V |
| B | partC_output_characteristics.in | Four output curves and out1 current extraction at 2 and 3 V |
| C | partC_basewidth.in | Compare vertical cuts at x = 0.50 µm for 1 V and 5 V |
| D | partD_ce_amplifier.in | DC sweep in ce_dc.log |
| D | partD_ce_2mV.in | Small signal at 10 MHz in ce_2mV.log |
| D | partD_ce_50mV.in | Clipping at 10 MHz in ce_50mV.log |
| E | bonus_nmos_structure.in | nmos_eq.str and threshold sweep |
| E | bonus_cs_amplifier.in | Common-source DC sweep in cs_dc.log |

Run A before B, C and D. For E, run the NMOS structure first. Section C4 uses approximate readings from the out4 curve in Figure 8 at 400 nA/µm.
