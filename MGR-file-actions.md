## ACTIONS available to use in MGR files:
------------------------------------------------------------------------------------------------------------------------------
| ACTION            | DESCRIPTION                                                                                            |
|-------------------|--------------------------------------------------------------------------------------------------------|
| aggregation       | Traditional MongoDB Pipeline procedure (export format of MongoDB Compass)                              |
| update            | Traditional MongoDB procedure to update some data (using update_many)                                  |
| command           | Traditional MongoDB command (refer to this list) https://www.mongodb.com/docs/manual/reference/command |
| rename_collection | Rename collection                                                                                      |
| drop_collection   | Drop collection and all indexes                                                                        |
| py_code           | Custom short Python code to run in some step                                                           |
| py_file           | Custom Python file code to run a couple of lines                                                       |
| run_bash          | Run bash command                                                                                       |
------------------------------------------------------------------------------------------------------------------------------

###  All steps in MGR file can be fully customized and mixed with all of actions.