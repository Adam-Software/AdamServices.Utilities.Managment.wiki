## Naming rules for projects and their repositories

**Services.*** - projects that contain a running service that is part of a system of services

**Services.ServiceProjects.*** - projects that do not contain services, but are part of a system of services. Such projects are designed to manage or automate template actions, such as creating service files, etc. Such projects may also contain data types that are universal for all service projects. Distribution model - nugget packages

### Services projects naming and solution structure

```
RepositoryName == Services.SolutionName
  |
  | -- src
  |     |
  |     |-- SolutionName
  |           |
  |           | --  SolutionName.csproj
  |
  | -- Services.SolutionName
  | -- service_info.json
  | -- other files (README, LICENSE, git files, etc)
```

### Services.ServiceProjects projects naming and solution structure

```
RepositoryName == Services.ServiceProjects.SolutionName
  |
  | -- src
  |     |
  |     |-- SolutionName
  |           |
  |           | --  SolutionName.csproj
  |
  | -- Services.ServiceProjects.SolutionName
  | -- service_info.json (optional)
  | -- other files (README, LICENSE, git files, etc)
```
