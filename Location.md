# Neighborhoods
Most of the communication in rural Tanzania is face to face. Not everyone has a phone, access to internet, or even knows how to read and write. Therefore the assumption that people from adjacent villages are more likely to communicate is sound.
To map this, villages are divided up into neighborhoods by assigning them a `neighborhood_id`. When setting up the links between the agents, it is more likely to be linked to an agent from the same neighborhood than to an agent from a different neighborhood.

A slider is set up for the user to specify the number of neighborhoods they want in their simulation. If they choose 1, all villages are in the same neighborhood, making the model behave as if there are none.

![grafik](https://github.com/ABM-Tanzania/ABM-Tanzania/assets/34133192/6789b62c-0f6c-4878-811c-d6179424aff3)

The `grow-neighborhods` function is executed after growing the villages and before linking the agents. It splits the list of all village ids into `nr_of_neighborhoods` many sublists. All patches within one sublist get assigned the same `neighborhood_id`.

```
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

not yet implemented: make it more likely to have a link to an agent with same neighborhood id

# Average Region