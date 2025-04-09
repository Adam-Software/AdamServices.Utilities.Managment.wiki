### Projects objectives depending on the naming space

**AdamServices.*** - projects that contain a running service that is part of a system of services

**AdamServices.Utilities.*** - Projects for automating the maintenance of a service system

**Services.Extensions.*** - projects that do not contain services, but are part of a system of services. Such projects are designed to manage or automate template actions, such as creating service files, etc. Such projects may also contain data types that are universal for all service projects. Distribution model - nugget packages

### AdamServices projects naming and solution structure

```
RepositoryName == AdamServices.SolutionName (e.g. AdamServices.FindRobot)
  |
  | -- src
  |     |
  |     |-- SolutionName
  |           |
  |           | --  SolutionName.csproj
  |
  | -- AdamServices.SolutionName
  | -- service_info.json
  | -- other files (README, LICENSE, git files, etc)
```

### AdamServices.Utilities projects naming and solution structure

```
RepositoryName == AdamServices.Utilities.SolutionName (e.g. AdamServices.Utilities.Managment)
  |
  | -- src
  |     |
  |     |-- SolutionName
  |           |
  |           | --  SolutionName.csproj
  |
  | -- AdamServices.Utilities.SolutionName
  | -- service_info.json (optional)
  | -- other files (README, LICENSE, git files, etc)
```

### AdamServices.Extensions projects naming and solution structure

```
RepositoryName == AdamServices.Extensions.SolutionName (e.g. AdamServices.Extensions.ServiceFileCreator)
  |
  | -- src
  |     |
  |     |-- SolutionName
  |           |
  |           | --  SolutionName.csproj
  |
  | -- AdamServices.Extensions.SolutionName
  | -- other files (README, LICENSE, git files, etc)
```
