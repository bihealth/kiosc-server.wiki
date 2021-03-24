## Purpose

Kiosc is a web-based platform to run Docker containers that expose graphical web user interfaces.

## Features

Kiosc allows to:

1. run Docker containers from given (a) image names, (b) environment variables, (c) commands/scripts in the container
    a. in isolated network environments
    b. applying restrictions on memory, CPU usage etc. using Docker features
2. offer project-based access to containers by being SODAR-core based
    - work as a SODAR target site
    - limit access to containers to authenticated users by providing a reverse proxy that checks permissions
    - use of web sockets at predefined URLs, e.g., `./websocket`
3. investigate Docker log output in the web interface
4. manage Docker container state using an easy-to-use user web interface
    - state is updated between user-defined "should" and Docker "is" state, e.g., start and stop containers on user interaction
    - state is also updated between Docker "is" state and user-defined "current" state, e.g., reflect a crashed container in the user UI
5. expose the management functionality also via a REST API
    - a command line program `kiosc-cli` is provided similar to `varfish-cli` that can be integrated into `cubi-tk`, e.g., for creating appropriate containers for a new single-cell data set (`cubi-tk` brings the knowledge about the Bioinformatics application)
6. manage container "templates" at different stages:
    - site-wide definition of templates
    - project-wide definition of templates that are optionally linked to a site-wide template
    - containers can be created from either
7. provide a site-wide view for admins
    - of all containers defined in Kiosc with their state in Docker (can be "not found/deleted")
    - of all containers running in Docker that are not represented in Kiosc
    - of all other Docker entities and their links to containers in Kiosc (e.g., networks and volumes)
8. provide site-wide admin commands to
    - cleanup unused entities in Docker
    - remove containers residing as "stopped" in Kiosc for time span X
    - stop and clean everything in Docker known to Kiosc and reflect that status in Kiosc as well
    - regular maintenance tasks to perform cleanup and stopping as described in the first two points

## Models

- `ContainerSiteTemplate`
    - allows to define templates for containers and also project-wide container templates (see below)
    - could also have same definition of container project template with project `== None`
- `ContainerProjectTemplate`
    - allows to define a template for a container (e.g., with preset for maximal memory usage or shell and environment variables)
    - an optional link/foreign key to a site template exists when created from a site template
    - default values from container site templates are copied but a user interface is provided to compare site and project template, show differences and select values to copy over from site to project template
    - environment variables must be markable as "secret" and can only be set but not read (e.g., for 
- `Container`
    - a container in stopped, running, etc. state; needs to be able to reflect a container deleted in Docker
    - log information stored related to the container
    - environment variables must be markable as "secret" and can only be set but not read (e.g., for tokens/keys)

## User Stories

### Superuser installs site-wide template

- superusers can create site-wide container templates
- site-wide templates can be copied to others but this loses the link

### Project contributor (or above) copies site-wide template to project

- project contributors and above can "copy" site-wide templates to project
- this links them to the project with all values but setting a foreign key to the site-wide template
- project-wide templates can also be copied to other project-wide ones, optional foreign key to side-wide template remains at side-wide template

### Project contributor (or above) applies changes from template to template or container

- configuration can be copied from site-wide template to project-wide template or template to container by project contributor (or above) of the receiving entity
- UI works as follows
- display "there are changes between this and upstream"
- display button "compare & apply"
- button brings user to a view that displays the changed values side-by-side
- checkboxes allow selecting which to copy
- apply button changes the receiving entity
- if containers are involved then they are restarted if necessary

### Project contributor (or above) creates project-wide template

### Project contributor (or above) creates container in project based on template

### Project contributor (or above) manages container state and parameters

### Project contributor (or above) inspects container state and logs

### Project guest (or above) "opens" container

### Containers are shutdown automatically after time span X

### Containers are deleted automatically if currently shutdown after time span X