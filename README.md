# World Cup Management System

C++ console application for managing a World Cup tournament, built on hand-written linked lists. The interface is in Spanish.

## Features

- Create, search, update, and delete groups, venues, teams, players, referees, matches, and statistics
- Query top scorers, cards, and the busiest venues and referees
- Generate match, team, and player reports
- Start with preloaded sample data

Data is kept in memory and resets when the program closes.

## Data structures

| Structure | Used for |
|---|---|
| Singly linked list | Groups, venues, teams |
| Doubly linked list | Players, referees, matches, statistics |
| Circular linked list | Match history |

## Tech stack

C++11 · Standard library

## Getting started

Requires a C++11 compiler such as `g++`.

```bash
git clone https://github.com/jimena-perez/world-cup-manager.git
cd world-cup-manager

g++ -std=c++11 proyecto_campeonato_mundial.cpp -o worldcup
./worldcup
```
