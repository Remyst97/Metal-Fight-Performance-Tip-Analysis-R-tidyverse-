# Metal-Fight-Performance-Tip-Analysis-R-tidyverse-

This project investigates how the height, brand, and condition of Beyblade Metal Fight performance tips affect their weight.

Dataset

The dataset used is:
```
MA222/metal_fight_performance_tip_height.csv
```
Research Questions

1. Does the height of the performance tip affect the weight?

  Also: does the effect of height vary by brand? (Multiple regression)

  H0: No interaction between height and brand

  H1: There is an interaction

2. Does the performance tip condition affect its weight?

  Tested via one-way ANOVA

  H0: All group means are equal

  H1: At least one group mean differs

Visualizations & Analysis

1. Height & Brand Effect on Weight
```
library(tidyverse)
df0 = read_csv("MA222/metal_fight_performance_tip_height.csv")

attach(df0)

ggplot(data= df0, aes(x= height, y= weight, color = brand))+
  geom_point()+
  geom_smooth(method= "lm", se=FALSE)+
  ggtitle("Height and Brand Effect on Weight")+
  xlab("Height")+
  ylab("Weight")+
  labs(color= "Brand")

brand = as.factor(brand)
fit = lm(weight ~ height * brand)
summary(fit)
```
Findings:

Height is a statistically significant predictor of weight.

Brand and the interaction (height × brand) were not significant.

R² ≈ 0.08 → height explains only ~8% of the variance, so other factors must contribute.

2. Condition Effect on Weight (One-Way ANOVA)
```
ggplot(data = df0, aes(x= condition, y= weight))+
  geom_boxplot()+
  xlab("Condition")+
  ylab("Weight")+
  ggtitle("Bit Condition Effect on the Weight")

result = aov(data=df0, weight ~ condition)
summary(result)
```
Findings:

  p-value = 0.464 → fail to reject the null hypothesis.

  No significant difference in mean weight across conditions.

  Visualization shows used tips with more outliers, but overall means remain stable.

  Suggests tip quality is consistent enough that wear does not strongly reduce weight.

Tools & Libraries

  R

  tidyverse (dplyr, ggplot2)

Conclusions

Height has a measurable but weak influence on weight.

Brand does not significantly impact the height-weight relationship.

The condition does not significantly affect the mean weight, although variability is higher for used tips.

🚀 Next Steps

Increase sample size to confirm results.

Add measurements on material composition and design type to improve model fit.

Consider nonlinear modeling if relationships are not strictly linear.
