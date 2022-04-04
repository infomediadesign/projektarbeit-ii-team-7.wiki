# Miniflow design document

(wip)

## Overview

Miniflow is a minimal 2D game engine written in C to power a university project or something. In this document we'll go over the general architecture of the engine, the logical pipeline and basic concepts of the engine.

## Goals

Miniflow is meant to be a very simple game engine. Hence the goals are as following:

* Simplicity (no over-engineering)
* Non-blocking behavior
   * Separate input, logic and render handlers
* Data-oriented design
* Exclusively 2D

## Non-Goals

While the goals of the project are important, it's also important to understand what Miniflow *is not*.

**Miniflow is not...**
* ...designed for programmer comfort
* ...designed to power any game other than the RPG project
* ...designed to have any kind of level editor
