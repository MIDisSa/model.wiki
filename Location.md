# Neighborhoods
Most of the communication in rural Tanzania is face to face. Not everyone has a phone, access to internet, or even knows how to read and write. Therefore the assumption that people from adjacent villages are more likely to communicate is sound.
To map this, villages are divided up into neighborhoods by assigning them a `neighborhood_id`. When setting up the links between the agents, it is more likely to be linked to an agent from the same neighborhood than to an agent from a different neighborhood.

A slider is set up for the user to specify the number of neighborhoods they want in their simulation. If they choose 1, all villages are in the same neighborhood, making the model behave as if there are none.

![grafik](https://github.com/ABM-Tanzania/ABM-Tanzania/assets/34133192/6789b62c-0f6c-4878-811c-d6179424aff3)

## Create Neighborhoods
The `grow-neighborhods` function is executed after growing the villages and before linking the agents. It splits the list of all village ids into `nr_of_neighborhoods` many sublists. All patches within one sublist get assigned the same `neighborhood_id`.

```netlogo
to grow-neighborhoods
   ask patches [
    set neighborhood_id -1 ;; set all neighborhood ids to -1 to keep track of mistakes
  ]
  
  if nr_of_neighborhoods != 0 [ ;; only do this if there are more than 0 neighborhoods
    
    set villages_per_neighborhood (nr_of_villages / nr_of_neighborhoods)
    set start_counter 0
    set end_counter (round villages_per_neighborhood)
    set counter 0
    
    loop [ ;; loop for every neighborhood
      if counter = nr_of_neighborhoods [ stop ] ;; stop if we have set number of neighborhoods
      if start_counter > nr_of_villages [ stop ] ;; stop if we reach end of list
      set counter (counter + 1)
      if end_counter >= (length all_village_ids) [ set end_counter (length all_village_ids) ] ;; reset end counter if it is larger than length of list
      set neighborhood_list sublist all_village_ids start_counter end_counter ;; define sublist of villages belonging to new neighborhood ;; end counter is not included
      ask patches with [ member? village_id neighborhood_list ] [ ;; all patches of villages which are in the sublist
        set neighborhood_id counter + 1 ;; set neighborhood id
      ]
      
      ;; update start and end counter
      set start_counter (start_counter + round villages_per_neighborhood)
      set end_counter (end_counter + round villages_per_neighborhood)
    ]
  ]
end
```
The `grow-neighborhoods` function only sets the `neighborhood_id` for the patches, but we also need to set a reference value `ref_neighborhood_id` for the agents to make it easier using the `neighborhood_id` down the line. This is done in the `create_villages` function. The function iterates over all the `village_id`s and creates a chief agent for each village. Now we just choose one patch with the same `village_id` as in the current iteration, select the `neighborhood_id` of that patch and set the newly created chief's `ref_neighborhood_id`.

```netlogo
;; adds all villagers and chiefs to the villages
to create_villages
  foreach all_village_ids [
    x -> let coord (find_middle_of_village x)
    
    let cur_patch one-of patches with [village_id = x ] ;; get one of the patches in the village in order to set the neighborhood_id of the chief correctly
    
    create-chiefs 1 [
      setxy (item 0 coord) (item 1 coord)
      set ref_village_id x
      set ref_neighborhood_id ([neighborhood_id] of cur_patch) ;; set neighborhood_id by taking it from one of the patches from the village
    ]

    let cur_chief chiefs with [xcor = (item 0 coord) and ycor = (item 1 coord)]
    let nr_of_villagers (determine-nr-of-village-inhabitants x)
    repeat nr_of_villagers [
      add_farmer_to_village x cur_chief ]
  ]
end
```

The function calls another function called `add_farmer_to_village` which creates a single farmer and adds it to an empty patch of a village. During creation of the farmer, its `neighborhood_id` is set to be the same as the one of the chief of its village.

```netlogo
;; adds a single farmer to a village
to add_farmer_to_village [vill_id this_chief]

  let selected_empty_patch one-of patches with [
    village_id = vill_id and
    not any? turtles-here and
    pcolor != black ;; no farmers on border (UI)
  ]

  if selected_empty_patch != nobody [
    create-farmers 1 [
      create-members-with this_chief
      set ref_village_id ([ref_village_id] of one-of this_chief)
      set ref_neighborhood_id ([ref_neighborhood_id] of one-of this_chief)
      move-to selected_empty_patch
    ]
  ]
end
```

## More Friends from same Neighborhood
Farmers communicate mostly with other farmers who are close to them. To map this reality in the model, we decided to create more links between agents within the neighborhood than outside of it. This mimics, farmers having more friends within their own neighborhood. Another possibility would have been to set links between farmers randomly and when choosing the communication partner at runtime, make it more likely to choose one from the same neighborhood.
The chosen implementation is easier and also mimics friendships more realistically.

The links between agents are created in the function `link_farmers_inter_village`. It iterates over all agents who are not researchers and for each agent sets an agentset of friends, with which then links are created. This `friends` agentset is created using the function `at-most-n-of-more-from-same-neighborhood` taking the number of links the agent shall have at most, an agentset of agents who are not researchers, not from the same village, and have capacity for at least one more link, as well as the `neighborhood_id` of that agent as parameters.

In `at-most-n-of-more-from-same-neighborhood` the input agentset is split into two: one agentset with all agents from the same neighborhood and one agentset with all agents from a different neighborhood. From each agentset a number of agents is chosen and combined in another agentset which is then returned. This number is set so that around 80% of the returned agentset is comprised of agents from the same neighborhood and the rest is from different neighborhoods. This number can be easily modified. Another option would be to introduce another slider to set this number.

```netlogo
;; returns agentset containing n agents of given agentset
;; returned agentset contains more agents from given neighborhood_id than not
to-report at-most-n-of-more-from-same-neighborhood [ n agentset id ]
  
  ;; create two agentsets from input agentset: one containing all agents from same neighborhood and one with all other agents
  let same_neighborhood_friends agentset with [ ref_neighborhood_id = [ref_neighborhood_id] of myself ]
  let different_neighborhood_friends agentset with [ ref_neighborhood_id != [ref_neighborhood_id] of myself ]

  ;; 80% of friends are from same neighborhood
  let num_friends_same_neighborhood ceiling n * 0.8
  let num_friends_different_neighborhood n - num_friends_same_neighborhood
  
  ;; take number of friends from corresponding agentsets ;; if agentset is smaller than n, take whole agentset
  if count same_neighborhood_friends > num_friends_same_neighborhood [
    set same_neighborhood_friends n-of num_friends_same_neighborhood same_neighborhood_friends
  ]
  
  if count different_neighborhood_friends > num_friends_different_neighborhood [
    set different_neighborhood_friends n-of num_friends_different_neighborhood different_neighborhood_friends
  ]
  
  ;; return combined agentset of friends
  let combined_friends (turtle-set same_neighborhood_friends different_neighborhood_friends)
  report combined_friends
end
```

# Average Region
We had the idea to define the current model as "average region" and to add a parameter `Verkehrswiderstand` where users could make communication between agents harder or easier depending on the geography/other factors in comparison to the "average region". As we already have parameters to set the inter and intra village communciation frequency as well as the inter and intra village mention percentage, we decided that an additional `Vekerhswiderstand` parameter would not add any value to the model. Therefore we decided against implementing an "average region"