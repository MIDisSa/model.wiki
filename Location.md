# Neighborhoods
Most of the communication in rural Tanzania is face to face. Not everyone has a phone, access to internet, or even knows how to read and write. Therefore the assumption that people from adjacent villages are more likely to communicate is sound.
To map this, villages are divided up into neighborhoods by assigning them a `neighborhood_id`. When setting up the links between the agents, it is more likely to be linked to an agent from the same neighborhood than to an agent from a different neighborhood.

A slider is set up for the user to specify the number of neighborhoods they want in their simulation. If they choose 1, all villages are in the same neighborhood, making the model behave as if there are none.

![grafik](https://github.com/ABM-Tanzania/ABM-Tanzania/assets/34133192/6789b62c-0f6c-4878-811c-d6179424aff3)

The `grow-neighborhods` function is executed after growing the villages and before linking the agents. It splits the list of all village ids into `nr_of_neighborhoods` many sublists. All patches within one sublist get assigned the same `neighborhood_id`.

```netlogo
to grow-neighborhoods
   ask patches [
    set neighborhood_id -1 ;; set all neighborhood ids to -1 to keep track of mistakes
  ]

  set villages_per_neighborhood (nr_of_villages / nr_of_neighborhoods)
  set start_counter 0
  set end_counter (ceiling villages_per_neighborhood)
  set counter 0

  loop [ ;; loop for every neighborhood
    if counter = nr_of_neighborhoods [ stop ]
    set counter (counter + 1)
    if end_counter >= (length all_village_ids) [ set end_counter (length all_village_ids) ] ;; reset end counter if it is larger than length of list
    set neighborhood_list sublist all_village_ids start_counter end_counter ;; define sublist of villages belonging to new neighborhood ;; end counter is not included
    ask patches with [ member? village_id neighborhood_list ] [ ;; all patches of villages which are in the sublist
      set neighborhood_id counter + 1 ;; set neighborhood id
    ]

    ;; update start and end counter
    set start_counter (start_counter + ceiling villages_per_neighborhood)
    set end_counter (end_counter + ceiling villages_per_neighborhood)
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

not yet implemented: make it more likely to have a link to an agent with same neighborhood id

# Average Region