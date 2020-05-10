## A note on which file types work:

The system was made for and works on most files in common/equip/ & common/item/.
A lot of the newer file types, such as .col, .shlp, .dtt_XXX, .mbd, .aeq, etc. Have a completely separate save/local system that doesn't track changes in any way, and do not work with json in any way.

I'll try to do something for this eventually, so bear in mind you will want to track the changed you make to files like these on your own.

If the file opens as one single large grid: json works.<br>
If the file opens as a series of grids, or there's text/labels in there, json won't work.

## Saving & Loading as Json

Whenever you make any changes, these changes are tracked till you save the file.
Saving the file clears the tracked changes.

You can use the `Save Changes (Since Last Save) as JSON` button to save the changes you made to a json file instead.
**THIS DOES NOT CLEAR THE TRACKED CHANGES**.

Loading a json files loads the changes as **UNSAVED**, tracked changes. Press the normal save button to save them.

This system is designed to be safe to use between game update versions. The goal is you can quickly re-extract the newer files from a newer chunk and reapply the same changes to the same rows.  
This still hasn't been completely tested across game updates since we haven't had one since it's release, it may have a few hiccups in it.

A json file looks like this:
```json
{
  "targetFile": "armor.am_dat",
  "changes": {
    "9|Low_Rank|Regular|Head": {
      "Fire_Res": 10
    },
    "4|Low_Rank|Regular|Head": {
      "Water_Res": 10,
      "Is_Permanent_Raw": 1
    },
    "10|Low_Rank|Regular|Head": {
      "Set_Skill_1": 4,
      "Ice_Res": 10,
      "Gender": 1,
      "Is_Permanent_Raw": 1
    },
    "11|Low_Rank|Regular|Head": {
      "Thunder_Res": 10
    },
    "13|Low_Rank|Regular|Head": {
      "Dragon_Res": 10
    },
    "12|Low_Rank|Regular|Head": {
      "Fire_Res": 5,
      "Water_Res": 5,
      "Ice_Res": 5,
      "Thunder_Res": 5,
      "Dragon_Res": 5
    }
  }
}
```

This, when loaded, makes a few simple changes to some specific armors. There are a few fields used as the ID for armor since it has no distinct unchanging ID.  
If you wish to manually alter the file you can find [struct/column definitions here](../tree/master/Structs/MHW_Editor).  
Each struct also has a comment indicating which fields are used for the ID.

`4|Low_Rank|Regular|Head` is an example of ID for armor.  
If a target ID (row) isn't found, it'll simply be ignored on load.  
Inside the ID entry, it's just a list of "column ID" : "value".

You can set '*' as any row ID and it will apply to all rows.

Wildcard example:
```json
{
  "targetFile": "weapon.eq_cus",
  "changes": {
    "*": {
      "Mat_1_Count": 1
    }
  }
}
```

Wildcard matches will be used as a fallback if no direct matches are found.  
This mean you can mix targeted IDs for specific rows, and a wildcard for any unmatched row.

If multiple matches are found for a single row (including wildcards) only one is used, order not guaranteed.