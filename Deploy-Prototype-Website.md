This will deploy a prototype of the PharmCAT website using the "surge" service. These prototypes will be published to public URLs so they can be shared with anybody.

## Prerequisites

### Locally

- PharmCAT repo checkout
- Ruby runtime
- [surge CLI](https://surge.sh/help/getting-started-with-surge)


### With Docker

- create Jekyll Docker
```commandline
# make jekyllDocker
```
- run Jekyll Docker
```commandline
# make jekyll
```


## Directions

1. Starting from the PharmCAT directory
2. `cd docs`
3. `make setup` (only needs to be run once)
4. `make prototype`
5. Surge will prompt you with a proposed URL, hit enter to accept or modify it and hit enter
6. Prototype published, go to the URL from the previous step to view it
