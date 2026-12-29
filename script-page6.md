# Slide 6 Script — DWSIM Process Design

Based on slide 6 of deck v4. The numbers match section 6 of the [study notes](README.md).

## ① Product flow B₁ = 40 kmol/h

The fresh feed contains about 50.28 kmol/h of IPA. Ideally we would recover all of it, but the more product we draw, the more impurities come with it and the lower the purity can become. So we made a product purity of at least 99 wt% our first goal and set the reference production rate at 40 kmol/h, about 80% of the IPA in the feed. The purity calculated at this condition was 99.19 wt%.

> Give the exact recovery of 78.87% on slide 7. (Of the 40 in B₁, 39.66 kmol/h is IPA.)

## ② 40°C decanter and the organic phase at the top of T-101

We set the decanter operating temperature at 40°C so that the azeotropic vapor leaving the top at about 64°C is fully condensed without an excessive cooling load. When we calculated the NRTL-based liquid–liquid equilibrium at this temperature, the mixture split clearly into two liquid phases, and we confirmed that the cyclohexane-rich organic phase can be returned to the top of the azeotropic column. We did not specify a separate reflux ratio for the azeotropic column. The roughly 138 kmol/h of organic phase returning to the top is not a value we chose; it is determined by the 40°C liquid–liquid equilibrium calculation.

> The OR recycle flow and the internal reflux ratio are not the same measure. Do not say "OR is the reflux ratio".

## ③ 8 theoretical stages

Our system is a nonideal ternary mixture with both a heterogeneous azeotrope and liquid–liquid equilibrium, so the usual McCabe–Thiele construction for binary mixtures is hard to apply as it is. We therefore built a preliminary model by referring to existing literature and published process examples. We then ran NRTL-based stage-by-stage equilibrium calculations with 8 stages as the reference to check the separation performance, and the target purity was met with this number of stages.

> "Why 8 stages?" → We did not optimize. We checked whether the target is met at the reference number of stages adopted in the preliminary design.

## ④ Recovery-column reflux ratio of 2.0

A higher reflux ratio generally improves separation but also increases energy use. For the recovery column we considered both separation performance and energy load and set a reflux ratio of 2.0 as the reference operating condition. It is not an optimal value, but we confirmed that at this condition the IPA left in the aqueous phase can be concentrated and recycled.

> The references on slide 10 do not include a source paper for the reflux ratio of 2.0, so do not say it is "based on the literature". If a source paper is found, add it to the references and change the wording.
