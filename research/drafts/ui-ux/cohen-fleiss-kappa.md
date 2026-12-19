---
title: 판정자 간 일치도(Cohen·Fleiss kappa)
aka:
  - cohen-fleiss-kappa
category: ui-ux
level: intermediate
summary: 두 명 이상의 판정자가 범주형 라벨을 부여할 때, 우연히 일치할 확률을 제외한 실제 일치도와 신뢰도를 측정하는 지표입니다.
tags:
  - inter-rater-reliability
  - cohen's-kappa
  - fleiss'-kappa
related: []
sources:
  - https://en.wikipedia.org/wiki/Cohen's_kappa
  - https://expertdatareview.com/guides/cohens-kappa
  - https://en.wikipedia.org/wiki/Fleiss's_kappa
  - https://researchcrave.com/blog/inter-rater-reliability
  - https://en.wikipedia.org/wiki/Inter-rater_reliability
updatedAt: 2026-12-20
---

> ⚠ 로컬 모델(gemma4:26b-a4b-64k) 자동 초안 — 2026-12-20 주간 조사. 사이트에 공개되지 않았다. 공개 전 Claude Code `review-drafts` 로 원문 대조·보강이 필요하다.
> 주제(backlog): 판정자 간 일치도(Cohen·Fleiss kappa) (Inter-rater Reliability (Cohen's Kappa and Fleiss' Kappa))

## Cohen's kappa

Cohen's kappa는 두 명의 판정자가 N개의 항목을 C개의 상호 배타적인 범주(mutually exclusive categories)로 분류할 때의 일치도를 측정한다. 이 지표는 두 판정자가 우연히 일치할 확률을 제외하고 얼마나 일치하는지를 측정한다. 정확히 두 명의 판정자가 모든 항목에 대해 범주형 라벨을 부여하는 상황을 위해 만들어졌다. (근거 1, 3, 4)

Kappa는 각 판정자의 고유한 라벨 빈도를 사용하기 때문에, 두 판정자를 각자의 습관을 가진 별개의 인물로 취급한다. 또한 카파 값은 라벨의 분포(prevalence)나 판정자들이 범주를 사용하는 비율의 편향(bias)에 영향을 받는다. 카테고리의 수가 적을수록 카파 값은 더 높게 나타난다. (근거 6, 8, 17, 27)

## Fleiss' kappa

Fleiss' kappa는 Scott's pi 통계량의 일반화된 형태이며, Cohen's kappa 및 Youden's J 통계량과 관련이 있다. Cohen's kappa가 두 명의 판정자만을 대상으로 하는 것과 달리, Fleiss' kappa는 판정자의 수에 상관없이 사용할 수 있는 변형된 방식이다. (근거 11, 12, 19)

Fleiss' kappa는 고정된 수의 항목에 대해 임의로 샘플링된 판정자들이 범주형 판정을 내리는 경우에 사용한다. 또한 각 항목에 대해 서로 다른 판정자들이 판정하는 것을 허용한다. (근거 13, 14)

Fleiss' kappa는 Cohen's kappa보다 더 거친(coarser) 버전을 제공한다. (근거 7)

## 기타 고려 사항

Kappa는 신뢰도(reliability)를 측정하며, 전문가가 검토한 골드 세트(gold set)는 정확도(correctness)를 측정한다. 데이터에 순위가 있는 경우(ordinal level of measurement), 원래의 카파 버전은 그 정보를 완전히 고려하지 못한다. 이 경우 근접한 오차에 대해 부분 점수를 부여하는 가중치 카파(weighted kappa)를 사용할 수 있다. (근거 9, 10, 24, 28)

일치도 수준을 해석하기 위해 여러 권위자들이 제시한 '경험칙(rules of thumb)'이 존재하지만, 단일한 합의된 기준점은 없으며 연구 분야에 따라 가이드라인이 다르다. 통계적 유의성(P-value)이 임계값보다 낮더라도, 그것이 판정자 간의 일치가 높은 예측 가치를 가질 만큼 충분히 좋은지를 직접적으로 알려주는 것은 아니다. (근거 18, 25, 29)

Kappa는 상관계수와 유사하게 +1.0보다 높거나 -1.0보다 낮아질 수 없다. (근거 21)

## 검토용 근거 (공개 전 삭제)

1. 코헨의 카파(Cohen's kappa)는 두 명의 판정자가 N개의 항목을 C개의 상호 배타적인 범주로 분류할 때의 일치도를 측정한다.
   - "Cohen's kappa measures the agreement between two raters who each classify N items into C mutually exclusive categories." — https://en.wikipedia.org/wiki/Cohen's_kappa
2. 판정자들이 완전히 일치할 경우 카파 값은 1이 된다.
   - "If the raters are in complete agreement then κ = 1 ." — https://en.wikipedia.org/wiki/Cohen's_kappa
3. 코헨의 카파(Cohen’s kappa)는 두 판정자가 우연히 일치할 확률을 제외하고 얼마나 일치하는지를 측정하는 지표이다.
   - "Cohen’s kappa (κ) measures how much two annotators agree beyond what chance alone would produce." — https://expertdatareview.com/guides/cohens-kappa
4. 이 지표는 정확히 두 명의 판정자가 모든 항목에 대해 범주형 라벨을 부여하는 상황을 위해 만들어졌다.
   - "It is built for one situation: exactly two annotators, each labeling every item, with categorical labels." — https://expertdatareview.com/guides/cohens-kappa
5. 카파 값은 1일 때 완벽한 일치를, 0일 때 우연과 다를 바 없는 일치를 의미하며, 음수는 우연보다 더 자주 불일치함을 나타낸다.
   - "scales the result so that 1 is perfect agreement and 0 is agreement no better than chance. Negative values mean the two disagree more often than chance would predict." — https://expertdatareview.com/guides/cohens-kappa
6. 카파는 각 판정자의 고유한 라벨 빈도를 사용하기 때문에, 두 판정자를 각자의 습관을 가진 별개의 인물로 취급한다.
   - "Because p e uses each annotator’s own label frequencies, kappa treats the two annotators as distinct people with their own habits." — https://expertdatareview.com/guides/cohens-kappa
7. 플라이스 카파(Fleiss' kappa)는 코헨의 카파보다 더 거친(coarser) 버전을 제공한다.
   - "Fleiss offered a coarser version: above 0.75 excellent, 0.40 to 0.75 fair to good, below 0.40 poor." — https://expertdatareview.com/guides/cohens-kappa
8. 카파는 라벨의 분포(유병률)에 따라 값이 달라질 수 있다.
   - "Kappa depends on how the labels are distributed, not only on how often annotators match." — https://expertdatareview.com/guides/cohens-kappa
9. 순서가 있는 척도(rating scales)에 대해 가중치 카파(weighted kappa)를 사용하면 근접한 오차에 대해 부분 점수를 부여할 수 있다.
   - "Cohen’s weighted kappa (1968) gives partial credit by distance." — https://expertdatareview.com/guides/cohens-kappa
10. 카파는 신뢰도(reliability)를 측정하는 것이며, 전문가가 검토한 골드 세트(gold set)는 정확도(correctness)를 측정한다.
   - "Kappa measures reliability; a gold set reviewed by experts measures correctness." — https://expertdatareview.com/guides/cohens-kappa
11. Fleiss's kappa는 Scott's pi 통계량의 일반화된 형태이다.
   - "Fleiss's kappa is a generalisation of Scott's pi statistic, a statistical measure of inter-rater reliability ." — https://en.wikipedia.org/wiki/Fleiss's_kappa
12. Fleiss's kappa는 Cohen's kappa와 Youden's J 통계량과 관련이 있다.
   - "It is also related to Cohen's kappa statistic and Youden's J statistic , which may be more appropriate in certain instances." — https://en.wikipedia.org/wiki/Fleiss's_kappa
13. Fleiss's kappa는 고정된 수의 항목에 대해 임의로 샘플링된 판정자들이 범주형 판정을 내리는 경우, 판정자의 수에 상관없이 사용할 수 있다.
   - "Whereas Scott's pi and Cohen's kappa work for only two raters, Fleiss's kappa works for any number of raters, giving categorical ratings, to a fixed number of items, under the condition that for each item, raters are randomly sampled." — https://en.wikipedia.org/wiki/Fleiss's_kappa
14. Fleiss's kappa는 각 항목에 대해 서로 다른 판정자들이 판정할 수 있도록 허용한다.
   - "Whereas Cohen's kappa assumes the same two raters have rated a set of items, Fleiss's kappa specifically allows that although there are a fixed number of raters (e.g., three), different items may be rated by different individuals." — https://en.wikipedia.org/wiki/Fleiss's_kappa
15. 판정자들이 완전히 일치하면 kappa 값은 1이 된다.
   - "If the raters are in complete agreement, then κ = 1  ." — https://en.wikipedia.org/wiki/Fleiss's_kappa
16. 판정자들이 우연에 의한 일치 외에 아무런 일치도 보이지 않으면 kappa 값은 0 이하가 된다.
   - "If there is no agreement among the raters (other than what would be expected by chance), then κ ≤ 0 ." — https://en.wikipedia.org/wiki/Fleiss's_kappa
17. kappa 값은 카테고리의 수가 적을수록 더 높게 나타난다.
   - "For example, the kappa is higher when there are fewer categories." — https://en.wikipedia.org/wiki/Fleiss's_kappa
18. 통계적 유의성(P-value)이 임계값보다 낮더라도, 그것이 판정자 간의 일치가 높은 예측 가치를 가질 만큼 충분히 좋은지를 직접적으로 알려주는 것은 아니다.
   - "The p-value does not tell, by itself, whether the agreement is good enough to have high predictive value." — https://en.wikipedia.org/wiki/Fleiss's_kappa
19. 코헨의 카파(Cohen's kappa)는 두 명의 판정자를 대상으로 하며, 플라이스의 카파(Fleiss' kappa)는 임의의 고정된 수의 판정자에게 적용할 수 있도록 변형된 방식이다.
   - "Cohen's kappa, [ 5 ] which works for two raters, and Fleiss' kappa, [ 6 ] an adaptation that works for any fixed number of raters, improve upon the joint probability in that they take into account the amount of agreement that could be expected to occur through chance." — https://en.wikipedia.org/wiki/Inter-rater_reliability
20. 카파 통계량은 우연히 발생할 수 있는 일치 정도를 보정하여 일치도나 신뢰도를 측정하는 방법이다.
   - "Kappa is a way of measuring agreement or reliability, correcting for how often ratings might agree by chance." — https://en.wikipedia.org/wiki/Inter-rater_reliability
21. 카파 통계량은 상관계수와 유사하게 +1.0보다 높거나 -1.0보다 낮아질 수 없다.
   - "Kappa is similar to a correlation coefficient in that it cannot go above +1.0 or below -1.0." — https://en.wikipedia.org/wiki/Inter-rater_reliability
22. 대부분의 상황에서 카파 값은 양수로 나타나며, 음수 값은 체계적인 불일치를 의미한다.
   - "Because it is used as a measure of agreement, only positive values would be expected in most situations; negative values would indicate systematic disagreement." — https://en.wikipedia.org/wiki/Inter-rater_reliability
23. 카파 값은 일치도가 높고 대상 조건의 발생률이 50%에 가까울 때 매우 높은 수치를 달성할 수 있다.
   - "Kappa can only achieve very high values when both agreement is good and the rate of the target condition is near 50% (because it includes the base rate in the calculation of joint probabilities)." — https://en.wikipedia.org/wiki/Inter-rater_reliability
24. 원래의 카파 버전은 데이터를 명목 척도로 취급하며 등급이 없다고 가정하기 때문에, 데이터에 순위가 있는 경우 그 정보를 완전히 고려하지 못한다.
   - "The original versions had the same problem as the joint-probability in that they treat the data as nominal and assume the ratings have no natural ordering; if the data actually have a rank (ordinal level of measurement), then that information is not fully considered in the measurements." — https://en.wikipedia.org/wiki/Inter-rater_reliability
25. 일치도 수준을 해석하기 위해 여러 권위자들이 제시한 '경험칙(rules of thumb)'이 존재한다.
   - "Several authorities have offered "rules of thumb" for interpreting the level of agreement, many of which agree in the gist even though the words are not identical." — https://en.wikipedia.org/wiki/Inter-rater_reliability
26. Kappa 수치는 -1에서 +1 사이의 범위를 가지며, 1은 완벽한 일치, 0은 우연에 의한 일치, 음수는 우연보다 적게 일치함을 의미합니다.
   - "Kappa runs from -1 to +1. A value of 1 is perfect agreement, 0 is the agreement expected by chance alone, and a negative value means the raters agree less often than chance would produce." — https://researchcrave.com/blog/inter-rater-reliability
27. Kappa 값은 범주의 유병률(prevalence)이나 판정자들이 범주를 사용하는 비율의 편향(bias)에 영향을 받습니다.
   - "Wikipedia notes that kappas are affected by prevalence (whether the codes are equally common) and by bias (whether the two raters use the categories at different rates)." — https://researchcrave.com/blog/inter-rater-reliability
28. 순서 척도(ordinal scales)의 경우, 근접한 오차에 부분 점수를 부여하는 가중 kappa(Weighted kappa)를 사용할 수 있습니다.
   - "Weighted kappa gives partial credit for near misses, which suits ordered scales." — https://researchcrave.com/blog/inter-rater-reliability
29. Kappa의 해석에 있어 단일한 합의된 기준점은 없으며, 연구 분야에 따라 가이드라인이 다릅니다.
   - "There is no single agreed cut-off, and the published guidelines differ." — https://researchcrave.com/blog/inter-rater-reliability

## 근거 검증에서 뺀 문장 (공개 전 삭제)

- (최상급·홍보 표현) Kappa 수치는 -1에서 +1 사이의 범위를 가지며, 1은 완벽한 일치, 0은 우연에 의한 일치, 음수는 우연보다 적게 일치함을 의미한다. 판정자들이 완전히 일치할 경우 카파 값은 1이 된다. 음수 값은 우연보다 더 자주 불일치하거나 체계적인 불일치(systematic disagreement)를 나타낸다.
