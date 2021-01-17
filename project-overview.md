# The effect of GDP, social support, life expectancy, freedom to make choice, generosity, and perception of corruption on people’s life happiness score.
## First function: Import and clean the dataset
<img width="445" alt="image" src="https://user-images.githubusercontent.com/37916353/104837997-23737b00-58f3-11eb-8a77-8948e950b70f.png">

The first function will import the dataset downloaded from Kaggle. I cleaned it by dropping NA values, then I selected the variables that I need and make them into a new dataset. The figure above shows the first five rows of the new dataset that I’m using for this project, but the new dataset contains a total of 156 rows and 7 columns. 
## Second function: data visualizations
### •	Scatter plots:
<img width="386" alt="image" src="https://user-images.githubusercontent.com/37916353/104838039-60d80880-58f3-11eb-8a70-971406c66bab.png">

Observation: The first scatter plot shows the relationship between GDP and the life happiness score. We can see a strong positive correlation between GDP and the life happiness score from the graph, which means that as GDP increases, life happiness score also increases.

<img width="366" alt="image" src="https://user-images.githubusercontent.com/37916353/104838052-751c0580-58f3-11eb-9664-280762efd568.png">

Observation: The second scatter plot shows a correlation between life expectancy and life happiness score. From the scatter plot, we can see a clear upward trend in happiness score as life expectancy increases. Which shows that people will tend to have higher life happiness score if they expect themselves to live longer. 
<img width="390" alt="image" src="https://user-images.githubusercontent.com/37916353/104838065-8b29c600-58f3-11eb-9f00-e385e524d4cd.png">

Observation: The third scatter plot shows a correlation between social support and life happiness score. From the graph, we can see a positive correlation between the social support and happiness score, which means that life happiness score increases when social support increases. Moreover, we can see most points clustered at the upper right corner, which shows that a high life happiness score is likely to be reported in people who receive high social support. 

### •	Pair plot:

<img width="448" alt="image" src="https://user-images.githubusercontent.com/37916353/104838087-a98fc180-58f3-11eb-86de-3a45712d6832.png">

Observation: From the pair plot, the pair plot shows more information besides the relationship between life happiness core and GDP, life expectancy, and social support that I have talked about in the above graphs. For example, one interesting thing that worth our attention is the world’s most corruption occurred when the perception of corruption equals 0 since the lowest score represents Dystopia, where are an imaginative country and the most undesirable place to live.  From the pair plot, we don’t see a clear correlation between the happiness score and perception of corruption, but we do notice that extremely high happiness scores tend to occur when the perception of corruption is high (where to have less corruption). However, it’s interesting that most people reported living in a corrupt country since the data clustered around zero, so I think the perception of corruption might not be one of the determinants of life happiness score. Moreover, we can see a positive correlation between freedom to make choices and life happiness score, but the standard error tends to be higher since the points are more spread out in this graph. 
### •	Heat map:

<img width="448" alt="image" src="https://user-images.githubusercontent.com/37916353/104838133-e65bb880-58f3-11eb-8056-def04361726c.png">

Observation: From the heat map, we can see that GDP, life expectancy, and social support all have a positive correlation with life happiness score, but the colors on the graph are hard to distinguish and determine which correlation is the greatest. However, function 4 will show the specific number by running the OLS regression. One more interesting finding from this heat map is that the correlation between GDP and life expectancy is really high, which is true since the country with higher GDP is also advanced in the ## medical system so that its citizens are likely to expect to live longer. 
## Third function: generate descriptive statistics
<img width="452" alt="image" src="https://user-images.githubusercontent.com/37916353/104838152-0be8c200-58f4-11eb-86fd-2d9d3b102355.png">

Observation: This function generates the summary information for the new dataset. Each variable contains 156 counts. The variable “score” is based on respondents’ answers to thinking of a ladder with the best possible life for them being a 10 and the worst possible life being a 0 and to rate their own current lives on that scale. Other six variables contribute to making life evaluations higher in each country than they are in Dystopia, a hypothetical country that has values equal to the world’s lowest national averages for each of the six factors. It explained why we see 0 in the other six variables because it refers to Dystopia, where has the world’s lowest-income, lowest life expectancy, lowest generosity, most corruption, least freedom, and least social support. 

## Fourth function: run the model
### Model: score=β_0+β_1*GDP+ β_2*  social_support+ β_3*life_expectancy + β_4*freefom_to_make_choice+ β_5*generosity+ β_6*perception_of_corruption + ε
### Original: 

<img width="468" alt="image" src="https://user-images.githubusercontent.com/37916353/104838207-5a965c00-58f4-11eb-98cd-66287ffb8add.png">

### Modified into data frame:
<img width="444" alt="image" src="https://user-images.githubusercontent.com/37916353/104838215-6b46d200-58f4-11eb-8159-73670e16bdb8.png">

Observation: In order to answer my research question, I run the model to see the effect of GDP, social support, life expectancy, freedom to make choice, generosity, and perception of corruption on people’s life happiness score. First, the r-squared shows that 77.9% of life happiness score can be explained by the six factors that I have selected, which shows the model fits into the data pretty well. Then we can look at the coefficients. The coefficient for GDP is 0.7754, which means an increase of GDP per capita by 1 will increase the life happiness score by 0.7754, and we can reject the null hypothesis that GDP has no effect on happiness score since the p-value is less than 0.05 and both the upper and lower confidence interval are positive. The coefficient for social support suggests an increase of social support by 1 will increase the happiness score by 1.1242, and this number is scientifically significant since the p-value is less than 0.05. the coefficient for life expectancy suggests an increase of life expectancy by1 will increase the happiness score by 1.0781 and we can also reject the null hypothesis since the p-value is less than 0.05. For freedom to make choice’s coefficient, it suggests an increase of freedom to make life choice by 1 will increase the life happiness score by 1.4548 and we can reject the null hypothesis that freedom to make choice has no effect on happiness score. However, I can’t say generosity and perception of corruption have a positive impact on the life happiness score because their p-value is greater than 0.05 and their confidence intervals contain both positive and negative numbers. 

## Conclusion:
In sum, I can say that GDP, social support, health life expectancy, and the freedom to make life choices all affect the life happiness score positively.  However, for the other two factors, generosity and perception of corruption.  I cannot say that they indeed affect the happiness score although the OLS result showed both of them impacted the happiness score positively. Since their p-values are greater than 0.05, it would be very likely that I would be wrong if I said the coefficient is not 0. 

## Sources:
### https://www.kaggle.com/unsdsn/world-happiness



