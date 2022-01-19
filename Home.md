# Evolution Simulator

The general idea is to create a program which can simulate evolution (heavily inspired by [Primer](https://www.youtube.com/primerlearning)).

## Basic Setup

The program will have two parts. One part which runs the simulation and records everything to a file. The other part will read such a recording and replay it in a visually appealing way.

## The Simulation

In the simulation, creatures move around through a field. Creatures have stats, have energy, consume energy when moving around, have encounters with each other when they meet, and reproduce. When reproducing, the offspring will have slightly different stats.