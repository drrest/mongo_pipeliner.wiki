MGR file is a flexible confugurable file to define steps for processing selected database

```json
[{
   "step_id": "<step ID1>",
   "step_description": "<step description1>",
   "action": "<some action name1>" 
   <additional fields depends on action type>
  },{
   "step_id": "<step ID2>",
   "step_description": "<step description2>",
   "action": "<some action name2>" 
   <additional fields depends on action type>
  }]
```

By the main idea - **MGR files** will be located in folder migrations/mongo_versions(or you can define folder in **settings/globals.py** or by env. variable **MONGO_MIGRATION_FOLDER**) and can be commited into repo.