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