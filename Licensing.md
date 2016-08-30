# Pathfinder licensing model

Pathfinder has a mixed licensing model due to the third party libraries it uses and the purpose of each component.

## Pathfinder web
Pathfinder web submodule is released under [GPL v3 license](https://www.gnu.org/licenses/gpl-3.0.html).

This means you can freely use, extend and redistribute the code but you have always to include source code.

## Pathfinder server and client 
Pathfinder server and client (and all its derivations like pathfinder-maven-plugin) are released under [Apache v2 license](http://www.apache.org/licenses/LICENSE-2.0).

This means you can freely use, extend and redistribute the code and you can even decide not to include the source code if you are not willing so.

## Why the mixed license model
The Apache choice for backend code is done not to prevent people or companies to adopt Pathfinder in their Continuous Integration Chain.

Server/client code contains the data domain model of the code you are going to analize.

At the moment Pathfinder works only on *Maven* domain model so its code is freely available.
A company willing to extend Pathfinder to its custom data model is allowed to do so, with no constraint to publish it as source code as well.

Since Web UI, Client and Server can be installed separately, the mixed license model grants original code access to all developers as well as data model protection over user data to all stakeholders.