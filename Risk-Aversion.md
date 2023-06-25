In agreement with Matthias we decided to remove the *adopter type* from the model and replace it, where reasonable, with a new *risk aversion* parameter. There is no data right now to base the *risk aversion* on but a corresponding study is in the planning. Until the data is available to us, we will add a placeholder to the model.\
TODO: add some reasons why we dont like the adopter type\
According to Matthias, the data will either be a risk aversion coefficient (i.e. a float between 0 and 50) or an ordinally scaled value (i.e. integer between 0 and 5). We decided to add a placeholder for an ordinal value. The data can then later be transformed to fit.


The *adopter type* is used to determine mention probability, attitude change, and adoption decision. For the attitude change and adoption decision it makes sense to use *risk aversion* to replace the *adopter type*. The mention probability is probably not so much determined by the risk aversion of the farmer, therefore we decided to just remove the influence of the *adopter type* and not replace it with anything. We will check what the effect of that is and might tweak some of the other influencing parameters.


The distribution of risk aversion among farmers is still based on Roger's probabilities of adopter types:
- risk aversion 1 (risk seeking): 2.5%
- risk aversion 2: 13.5%
- risk aversion 3 (neutral): 34%
- risk aversion 4: 34%
- risk aversion 5 (risk averse): 16%

This distribution should be adapted as soon as the data is available, as the current distribution is based on nothing.

The values used to calculate the influence of risk aversion on attitude and adaption in the functions `calc_risk_aversion_influence_on_attitude` and `calc_risk_aversion_influence_on_decision` were not changed. They are still arbitrary values based on the adopter type curve. It might be worthwhile to discuss whether they are still meaningful.

Except for variable and function naming there was nothing changed in the logic.