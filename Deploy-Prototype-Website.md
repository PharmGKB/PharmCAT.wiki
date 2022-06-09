This will deploy a prototype of the PharmCAT website using the [surge](https://surge.sh/) service. This prototype will be published to public a URL so they can be shared with anybody.

## Prerequisites

First, checkout the PharmCAT repo.

If you plan on running things directly: 

- Install Ruby runtime
- Install [surge CLI](https://surge.sh/help/getting-started-with-surge)

If you plan on running with Docker:

- create Jekyll Docker
```console
# make jekyllDocker
```
- run Jekyll Docker (runs Docker in interactive mode and allow you to run the commands below.  To exit interactive mode, just type `exit`)
```console
# make jekyll
```


## Directions

1. Starting from the PharmCAT directory
2. `cd docs`
3. `make setup` (only needs to be run once)
4. `make prototype`
5. Surge will prompt you with a proposed URL, hit enter to accept or modify it and hit enter
6. Prototype published, go to the URL from the previous step to view it
