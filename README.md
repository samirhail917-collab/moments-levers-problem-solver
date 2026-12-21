# Moments and Levers Problem Solver

A free study tool for moments, levers and balancing problems, with worked steps rather than just an answer.

**Live page:** https://samirhail917-collab.github.io/moments-levers-problem-solver/

## What it solves

- Moment: `moment = force × perpendicular distance`
- Force or distance by rearranging
- Balancing force on a lever, using clockwise moments = anticlockwise moments

## How to use

1. Choose what you want to find.
2. Enter forces in newtons and distances in metres from the pivot.
3. Read the formula, substitution, answer and check. Zero-distance division gets a plain-English explanation instead of `NaN`.

## Example

A 30 N force 0.4 m from a pivot gives `30 × 0.4 = 12 N m`. A balancing force 0.6 m away must be `12 ÷ 0.6 = 20 N`.

## Why it is built this way

Public GitHub issue feedback on calculator tools asks for visible worked steps (for example [@doctor-dom's request](https://github.com/doctor-dom/physis-calcs/issues/57)) and clear errors instead of `NaN` (for example [@Priyajaiswall09's report](https://github.com/Priyajaiswall09/Javascript-practice/issues/1)). Thanks to those reporters for the ideas; no code was copied.

## Creator and licence

Created by **Samir Hail** ([@samirhail917-collab](https://github.com/samirhail917-collab)). Original code in a single `index.html` file, released under the [MIT Licence](LICENSE). It runs entirely in your browser and collects no data.
