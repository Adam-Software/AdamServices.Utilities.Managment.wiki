The `service_repositories_list.json`file contains all the repositories that will be used by the Management utility to check and download updates.

File format
```json
[
  {
    /* User or organization */
    "repositoriesOwner": "Adam-Software",

    /* Repository name */
    "repositoriesName": "AdamServices.FindRobot",

    /* Service info file path.
     * Optional. Default path /service_info.json */
    "serviceFilePath": ""
  },
  { /* other repository*/ },
  { /* other repository*/ }
]
```
The link to this file is specified in the Managment [appsettings.json](https://github.com/Adam-Software/AdamServices.Utilities.Managment/blob/master/src/Managment/appsettings.json) file. 

```json

...

"UpdateServiceSettings": {
      "ServicesRepositories": [
        {
          "repositoriesOwner": "Adam-Software",
          "repositoriesName": "AdamServices.Utilities.Managment",
          /* path to the list of service repositories */
          "serviceFilePath": "service_repositories_list.json"
        },
        /* other repositories with repositories list file */
      ]
    }

...

```


