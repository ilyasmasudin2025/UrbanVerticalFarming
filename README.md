# UrbanVerticalFarming
The materials permit independent verification of the DEMATEL causal structure
(Table 5; Figure 3) and reproduction of the influence network reported in the
manuscript.

## Contents

| File | Description | Manuscript reference |
|---|---|---|
| `dematel_aggregated_Z.csv` | Aggregated direct-relation matrix Z (15 × 15), arithmetic mean of the ten expert matrices | Equation (1); Table S1.1 |
| `dematel_normalised_X.csv` | Normalised direct-relation matrix X (15 × 15), scaling factor u = 24.3 | Equations (2)–(3); Table S1.2 |
| `dematel_total_T.csv` | Total-relation matrix T (15 × 15) = X(I − X)⁻¹ | Equation (4); Table S1.3 |
| `dematel_prominence_relation.csv` | Row sums rᵢ, column sums cᵢ, prominence (rᵢ + cᵢ), relation (rᵢ − cᵢ), and cause–effect classification for all 15 factors | Equations (5)–(8); Table 5; Table S1.4 |
| `dematel_threshold.txt` | Scaling factor u = 24.3; threshold α = 0.1388 (mean of all elements of T); 92 of 210 relationships retained | Equation (9); Table S1.5 |

## Factor order

All matrices use the following row/column order (15 factors):

`EN1, EN2, EN3, EN4, EN5, EN6, EC1, EC2, EC3, SO1, SO2, CI1, CI2, IN1, IN2`

Factor codes correspond to Table 2 and Table 5 of the manuscript:

- **EN** — environmental factors: EN1 renewable energy adoption; EN2 water-use
  efficiency and recirculation; EN3 nutrient management and recovery; EN4
  substrate selection and management; EN5 organic residue valorisation; EN6
  packaging material sustainability
- **EC** — economic factors: EC1 investment and operating cost viability;
  EC2 market access and product competitiveness; EC3 supply chain reliability
  and coordination
- **SO** — social factors: SO1 employment quality and skill development;
  SO2 food accessibility and affordability
- **CI** — circularity factors: CI1 reverse logistics infrastructure;
  CI2 inter-organisational resource exchange
- **IN** — institutional factors: IN1 regulatory and policy support;
  IN2 technological readiness and knowledge

## Reproducing the reported results

The matrices reproduce Table 5 of the manuscript:

1. `dematel_prominence_relation.csv` gives rᵢ, cᵢ, prominence (rᵢ + cᵢ) and
   relation (rᵢ − cᵢ) for all 15 factors, with classification
   (relation > 0 = net cause; relation < 0 = net effect).
2. `dematel_threshold.txt` gives the scaling factor u = 24.3, the threshold
   α = 0.1388, and the 92 of 210 directed relationships retained
   (tᵢⱼ ≥ α) in the influence network.
3. The causal diagram (Figure 3) plots prominence on the horizontal axis and
   relation on the vertical axis.

## Notes

- All values are reported to four decimal places, consistent with Table 5.
- The DEMATEL matrices are derived from the ten-member expert panel described
  in Section 3.2 and Table 3 of the manuscript.
- The agent-based model (Python/Mesa) and its parameterisation are described
  in Appendix A (ODD protocol) of the manuscript.
