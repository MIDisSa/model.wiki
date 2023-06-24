## Farmgroups
In the model, farmgroups are mapped using the link `members`. It links each chief to all farmers in their respective village. Farmgroup meetings are then interactions using those links.

### Independent Farmers
We want to add the possibility to have farmers who are not part of a farmgroup. They are still connected to all other farmers in their village but they won't ever take part in farmgroup meetings.

To play around with this variable we added a slider where the percentage of farmers who are part of a farmgroup can be set. The default is 85%. Setting the slider to 100% will put all farmers in farmgroups. Setting the slider to 0% will create farmgroups where only the chiefs are members, making the farmgroup meetings factually useless. \
![grafik](https://github.com/ABM-Tanzania/ABM-Tanzania/assets/34133192/1329e9d5-9d0d-4be1-9b6c-4520bc2744e0) \
TODO: discuss this with team\


To keep track of the farmgroup membership of farmers, we added the variable `ref_farmgroup_id` to each agent. \
Because every chief is part of a farmgroup, their `ref_farmgroup_id` is set in the function `create_villages`. \
We added a new `create_farmgroups` function to the setup where farmers are randomly selected to be part of a farmgroup and their `ref_farmgroup_id` is set. \
The `ref_farmgroup_id` is always identical to the `ref_village_id` of the farmer.

To only create `member` links between chiefs and farmers who are actually part of a farmgroup the ```create-members-with chief``` is moved into the `create_farmgroups` function. \
This way, the `chief-farmer-meeting-interaction` function will only consider farmers who are actually in the farmgroup.

```
to create_farmgroups
  ;; first, set farmgroup id of all farmers to -1
  ask turtles with [ ;; only consider farmers
    breed != researchers and 
    breed != chiefs
  ]
  [
    set ref_farmgroup_id -1
  ]
  ;; calculate number of farmers who are part of a farmgroup 
  let num_farmers_in_groups ((count turtles with [breed != researchers and breed != chiefs] / 100) * percentage_of_farmers_in_farmgroup )
  
  ;; randomly select turtles who will be in a farmgroup and set their farmgroup_id
  ask n-of num_farmers_in_groups turtles with [breed != researchers and breed != chiefs] [
    create-members-with (turtles with [breed = chiefs and ref_village_id = [ref_village_id] of myself])
    set ref_farmgroup_id ref_village_id
  ]
end
```

Farmgroups are only created intra village. There might be farmers in a village who are not part of the farmgroup but there won't be any member of the farmgroup who does not live in the same village as the others. \

This functionality was tested manually. Links can easily be tested by removing `hide-link`.