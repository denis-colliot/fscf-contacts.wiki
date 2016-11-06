# Util SQL queries

## Contacts access with appropriate restrictions from habilitations
```
WITH RECURSIVE structures_tree AS (
  SELECT
    root_structure.*
  FROM
    t_structure_st AS root_structure
    join t_habilitation_ha as ha on ha.st_id = root_structure.st_id
    join t_fonctionnalite_fe as fe on fe.fe_id = ha.fe_id
  WHERE
    ha.ut_id = 1 and fe.fe_token = 'contacts'
UNION ALL
  SELECT
    child_structure.*
  FROM
    structures_tree AS parent_structure,
    t_structure_st AS child_structure
  WHERE
    child_structure.parent_id = parent_structure.st_id
)
SELECT
  co.*
FROM
  t_contact_co as co
  join t_affectation_af as af on af.co_id = co.co_id
  join structures_tree as st on af.st_id = st.st_id;
```