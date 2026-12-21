# BJT TCAD

[Download the team report](./BJT_Report.docx) for the NPN structure, transistor characteristics, Early effect, common-emitter amplifier and MOSFET comparison. Section C4 uses approximate readings from Figure 8.

## Simulation order

Run DeckBuild from the decks folder. Start with partA_npn_structure.in to generate npn_eq.str. The team base depth is 0.40 µm. Use partA_no_buried.in for the separate A4 comparison.

For Part B use partB_gummel.in and partC_output_characteristics.in. Part C uses partC_basewidth.in with a vertical cut at x = 0.50 µm and a fixed base current of 400 nA/µm.

The amplifier and bonus files in this snapshot are course templates. Use the report for the team's circuit values and simulation results.
