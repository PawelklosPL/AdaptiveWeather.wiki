# Architecture type
__Context:__ Before starting work, we need to choose how the architecture should look. 

__Decision:__ Modular Monolithic.

__Consequences:__ Thanks to modularity, we can replace the database or AI module. Cons - we have to put a lot of work into creating a modular design.

__Other possible solutions:__ Monolit - Easy to create but difficult to maintain. Microservices - We don't have enough people/skills.