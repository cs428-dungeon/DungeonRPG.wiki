# Architecture Design Document

## Purpose of this Document

This document provides an overview of the systems we have designed to implement the [system requirements](https://github.com/cs428-dungeon/DungeonRPG/wiki/SystemRequirements) outlined for the project

## Overall Project Architecture

We are using the open source game development platform [LibGDX](https://libgdx.badlogicgames.com). The diagram below provides an overview of the subsystems we will build on top of the base that LibGDX provides. 

![Architecture UML](https://www.lucidchart.com/publicSegments/view/d00df6e3-66ea-41aa-9295-e97513d465b6/image.jpeg)

This document will provide a short overview of how these systems work, as well as which elements of the LibGDX system we are using. 

## Entity Component System

![ECS UML](https://www.lucidchart.com/publicSegments/view/5cf7e91f-6329-4a0b-a9aa-5de9ccaa18a9/image.jpeg)

The most important part of LibGDX that has driven our design decisions is the Entity Component System (ECS). LibGDX provides an engine that uses this system to provide a dynamic game loop that executes once per frame and allows Systems to apply logic to Entities based on their Components.

An Entity is simply an object that exists in the game engine. It holds Components.

A Component is an object that acts as an indicator of what actions should be performed on the Entity holding that component, as well as storing relevant information about the property of the Entity it represents.

A System is an object that defines logic related to a certain component or group of components. Any actions that the engine needs to perform within the game loop on an entity or group of entities should be defined within a System.

Components are placed into Entities, and Entities and Systems are registered with the engine. The functionality defined by the Systems is executed on the appropriate registered Entities based on their contained Components repeatedly during the game loop.

For more information on how the LibGDX ECS "Ashley" works, click [here](https://github.com/libgdx/ashley/wiki/How-to-use-Ashley).

We are using ECS to update, draw, and destroy our game entities. For organizational reasons, we have decided not to use a pure ECS style, and instead use a more traditional class hierarchy approach for other Entity properties.

### Actors and Solids

Actors are Entities that can be updated and drawn. Game entities such as the Player and Enemies will implement the Actor class, which in turn extends an Entity that has both an update and a draw component. The Actor subclasses need only to override the update() and draw() functions and these will be called in the game loop.

Solids are world elements that need not update or be redrawn in the game loop. Actors can still interact with them, for example in collisions; Actors cannot overlap Solids.

These two basic entity types will be the base for all other Entities implemented.

### Physics World

Because several objects can be interacting with each other at any point in the game loop, we need an efficient way to manage these interactions. This is the Physics World. The World stores Entities based on type, and allows an Entity to check if it has interacted with another Entity and gain access to that entity so that logic associated with that interaction can be performed in the respective interacting Entities.

### GameFlowManager

Everything that has been described so far is in relation to a single Room. The GameFlowManager stores a map of several rooms, and handles transitions between rooms (deactivating the Physics World in the room that was just left and activating it in the room just entered). I will reference the above diagram for further information.

### Randomization

Because several elements of the game require randomization, we will implement a static randomization subsystem which can be accessed wherever it is needed. There are two types of randomization needed: choosing probabilistically when certain rooms/enemies/items will be generated, and choosing which room/enemy/item to generate. The randomization system will use a predefined set of elements and choose from them based on a probability table and game metadata. I will reference the above diagram for further information.

### Additional Information

Example PlayScreen:

[![PlayScreen.png](https://s26.postimg.org/u6l5vznxl/Play_Screen.png)](https://postimg.org/image/h2fljavvp/)