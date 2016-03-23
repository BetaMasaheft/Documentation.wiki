# Collections Architecture

## Description
![architecture](http://www1.uni-hamburg.de/ethiostudies/data.jpg)
## Notes

## Implementation
There need to be several distinct entities
* Corpus/Institution 
   * manuscript
* Place
* Person
* Image

Each of this will have a [model](ARC3) and a view for a single record which includes data from other entities. Each dataset will be univocally identified.

The Collections in the eXist db shall have a similar structure, whereas each collection also has a driver which facilitates dat access for visualization.

## Prerequisites

## Progress
Manuscript data, Places data, people data and other authority lists have been transformed.

[back to list](spec)