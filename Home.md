# Notes

This is where I keep some notes about this project

I have another page that keeps track of [[preliminary experiments]]

## General

* I tried using 2 ways searches instead of 3-way searches, they were much slower

## VEB Layouts

* I tried using bit tricks instead of array lookup for the VEB layouts, they were much slower
* Even reading m0 = (2 << h0)-1 is faster than computing it.


## To Do

* Implement tests with sqrt(n) arrays of size sqrt(n)
* Implement implicit b-tree with b=64/sizeof(T)


## To Explore

* Are there in-place algorithms for transforming sorted arrays to VEB layouts of Eytzinger layouts?
* Get the implementation from Arge, Fagerberg, and Jakob