# Train-chief-influence
The variable defines the influence of a ToT intervention on a schief’s attitude. Using the computation stated below, we changed the value of the parameter to 189 bzw. 1.89.
Nevertheless, we changed the adoption rate of the chiefs after they got trained. For this we used a logistic regression with the dependent variable 'PART 2: STORAGE AND POST-HARVEST/What kind of storage methods do you use?/Hermetic bag'. 
Treatment of NaN Values: 
* NaN in "Have you received training on hermetic bag?" --> everyone who typed in this, also did not provid answer "who did the training? --> imputed with "No"
* No NaN in Farmer Group type
* Nan in Role in the group/institution (100% of the people which also said "No" in: Have you and/or your spouse been member/s of formal and informal groups/institutions in the last 3 years?) --> imputed to "undefined"
* No Nan in methods do you use?/Hermetic bag

![grafik](https://github.com/ABM-Tanzania/ABM-Tanzania/assets/91547040/301045f1-b597-4324-8ba5-0aa7f0ef27e3)


# Percentage-negative-WoM
After feedback from our supervisor we decided to NOT differentiate the answeres given to this question: PART 2: STORAGE AND POST-HARVEST/Why you do not plan to purchase hermetic bag?
We identify all reasonable answers to this questions as valid negative WoM and used the given percentage over all respondents

# AVG-mention-percentage
Calculated for inter and intra mention percentages, we reported only the mean. 

# Avg_village_interaction_frequency
Also calculated for inter and intra frequencies, but this time defined as skewed gaussian distributions. 

# Base-adoption
Set to 5%.

# Avg-nr-inter-village-friends
Defined as random poisson distribution in NetLogo, therefore we report only the mean. 