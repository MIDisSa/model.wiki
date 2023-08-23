# Types of Interventions

![image](https://github.com/ABM-Tanzania/ABM-Tanzania/assets/91471725/c00f663e-df86-48af-8ac5-44973382745b)
![image](https://github.com/ABM-Tanzania/ABM-Tanzania/assets/91471725/b177207a-b71a-454d-9f66-7b60323f2525)

Currently there exist 5 different types of interventions: Direct Ad, Direct Ad + Discount, Direct Ad + Delayed Payment, Direct Ad + Delayed P. + Discount and Train Chiefs.

All those interventions can still be manually executed but we put a mechanism in place which allows for automated intervention plans throughout a longer period of time. It's possible to select one type of Direct Ad and configure separate intervals for the execution of the Direct Ad and the Training of Chiefs.
For example: direct_ad_frequency = 180 --> One intervention at day 1 and another at day 181. (Note: If a frequency is set to 0 no intervention or training will occur.)


## Direct Ad
This intervention was developed by Marc Zwimpfer in the original Netlogo model. It randomly selects a number of villages and a set amount of farmers from that village and lets the researchers interact with those farmers. In this interaction the mention of the topic of Hermetic Bags is forced and negative word of mouth is disabled. The influence of this interaction on the farmer is a fixed parameter in the model.

```
to contact_farmers [ nr_of_villages_selected percentage_of_farmers influence]
  let chosen_village_ids (at-most-n-of-list nr_of_villages_selected all_village_ids)
;  let chosen_village_ids [ 1 ]

  foreach chosen_village_ids [
    x ->
    let village_farmers  farmers with [ref_village_id = x]
    ;; get percentage of villagers and only reachable
    ;; todo maybe more randomness??
    set village_farmers (at-most-n-of (floor ((count village_farmers) *  percentage_of_farmers)) village_farmers )

    if any? village_farmers [
      ask village_farmers [
      interact research_team_agent influence false self 0 true true false
      ]
    ]
  ]
end
```

## Direct Ad + Discount
This intervention was newly added by us. It simulates the situation where farmers receive a training with the possibility to purchase the Hermetic Bags at a discounted price. It works just like the direct ad and uses the above shown function `contact_farmers` with a different influence value.

## Direct Ad + Delayed Payment
This intervention was also added by us. In this intervention, farmers receive training and are offered the possibility to purchase the Hermetic Bags with a delayed payment (usually after harvest). It works just like the direct ad and uses the above shown function `contact_farmers` with a different influence value.

## Direct Ad + Delayed P. + Discount
Added by us. Serves as a combination of the two perviously mentioned direct interventions. Farmers receive training, the opportunity to buy Hermetic Bags with a discount and the possibility of a deferred payment which allows them to pay after the harvest. The intervention works the same way as described before but with another different influence value.

## Chief Training
This intervention was developed by Marc Zwimpfer. It randomly selects a number of chiefs and lets the researchers interact with them. Again, the mention of the topic of Hermetic Bags is forced and negative word of mouth is disabled in the interaction.

# Likelihood of Adaption Depending on Intervention
![image](https://github.com/ABM-Tanzania/ABM-Tanzania/assets/91471725/43ea4c88-aa3c-4fbe-b5df-908182edf4f2)
The process of deciding for or against an adoption of Hermetic Bags was designed by Marc Zwimpfer. We expanded it by adding the influence of the 'intervention state' which takes a value from 0-5 and signals which intervention an agent was part of, if any. The impact on the final probability varies depending on the intervention state. Also, this effect only lasts for one adoption decision. If an agent was part of an intervention and still decides against the adoption of Hermetic Bags the effect wears off.
