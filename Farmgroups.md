## TODO: make pretty

slider to percentage of farmers who are part of a farmgroup (TODO: discuss this with team! other solutions possible but this is easiest?)\
new field `ref_farmgroup_id` which is equal to `ref_village_id`\
every chief is part of a farmgroup. ref_farmgroup_id for chief is set in function `create_villages`\
function `create_farmgroups` randomly selects farmers who will be part of a farmgroup (using given amount from slider) and sets ref_farmgroup_id for these farmers\
farmgroup meeting uses ref_farmgroup_id to determine who participates\