# Comparsion #

## With rancher ##


|                       | haven |          rancher         |
|-----------------------|-------|--------------------------|
|swarm support          | standalone, docker in swarm mode | docker in swarm mode (experimantal) |
| applications          |   +   |  + names as 'stack' |
|update containers      |   +   |  only application  |
|view all nodes         |   +   |           -              |
|view all containers    |   +   |           -              |
|move node between clusters   |   +   |           -              |
|count of containers          |   2   |   1 + ~4 on each node    |
|use preexists swarm cluster  |   +   |   -  |
|find images from container create dialog  |   +   |   -  |
|prevent self container deletion           |   +   |   -  |
|leave undeleted infrastructure containers |   +   |   -  |



* rancher does not support existing swarm clusters https://github.com/rancher/rancher/issues/4680
* rancher drop support of standalone swarm
* rancher doesn't support external configuration
* support of swarm-mode is experimental
