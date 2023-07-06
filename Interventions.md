# Types of Interventions

![grafik](https://github.com/ABM-Tanzania/ABM-Tanzania/assets/34133192/de9798e5-2ee1-402c-85cd-8b79ac87ce4d)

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

## Chief Training
This intervention was developed by Marc Zwimpfer. It randomly selects a number of chiefs and lets the researchers interact with them. Again, the mention of the topic of Hermetic Bags is forced and negative word of mouth is disabled in the interaction.

# Increased Mention Percentage and Likelihood of Adaption Depending on Intervention