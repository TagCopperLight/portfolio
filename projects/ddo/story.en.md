This project reproduces, at a smaller scale, the method of a paper by Y. Du et al.[1] on scheduling the photos that six observation satellites take of points on the Earth. It was a project for the Data-driven optimization course, which I took during my semester at Xidian University. The [report](/projects/ddo/rapport.pdf) has all the details.

![The orbits of the six satellites around the Earth and the 1,000 points of one scenario, rendered with Aurora](/projects/ddo/couverture.webp)

### Where it started

The course asked for a report on a paper. I picked this one because it's about satellites, like [OrbitML](/projects/orbitml/), and I hoped to connect the two projects. The subject also lends itself well to visualizations with [Aurora](/projects/aurora/).

### The problem

A satellite can turn its camera forward, backward or to the side. But it only sees each point for a few minutes on each pass.

![One pass of a satellite over a point, with its line of sight at the start, middle and end](/projects/ddo/visee.en.webp "During a pass, the satellite sees the point ahead of it, beside it, then behind it.")

Each requested photo, called a task, has a priority, and the goal is to take the photos worth the most. A satellite takes one photo at a time, and needs time to turn its camera between two photos. When requests pile up, it has to leave many of them out.

![The 217 points satellite 1 can see during its 3 busiest minutes, grouped by who photographs them](/projects/ddo/chronologie.en.webp "During its 3 busiest minutes, this satellite sees 217 points, but only photographs 4.")

### The paper's method

With several satellites, the choices depend on each other: a photo one satellite drops can be taken by another. So Du et al. split the problem in two.

First, a neural network picks which satellite takes each task. It learns from schedules computed beforehand, and is built with C-NEAT, an algorithm that evolves a population of networks[2]. Then each satellite is scheduled on its own, and the six computations run at the same time.

They compare this approach with a single search that schedules all six satellites together, the global search. On their largest scenario, splitting does 55% better.

### Missing parameters

The paper doesn't give its points, nor some of its parameters, such as how long a photo takes. So I drew the points at random over the same region, around China, and picked the rest myself.

To check these scenarios, I counted how many times a point is visible during the day: 14.2 times on average in mine, 13.9 in the paper. This count also suggests that the paper's satellites take photos at night, which it doesn't say: with daytime photos only, it would drop to 7.9.

### Results

With 1,000 tasks and the same computing time as the paper, splitting does about 5% better than the global search. Up to 600 tasks, the global search already takes every photo, so nothing can beat it. Assigning tasks at random, on the other hand, loses about 5%.

![Each method as a percentage of the global search, from 200 to 1,000 tasks](/projects/ddo/resultats.en.webp "Splitting with C-NEAT only pulls clearly ahead at 1,000 tasks.")

Given more time, the global search ends up pulling ahead, after about an hour. The paper sees the same thing, after 84 minutes. So the gain depends mostly on when you compare.

![The curves of both studies on the same scale, from 100 s to 4 h](/projects/ddo/etudes.en.webp "Both studies have the same shape, but at 517 s, the paper's global search is still far from its final value.")

### Choosing the model

A logistic regression, a far simpler model, assigns tasks as well as C-NEAT, and trains in a second.

I also tried a rule with no learning at all, the greedy assignment: make a quick schedule of all six satellites, and give each task to the satellite that takes it in that schedule. This rule already closes two thirds of the gap between a random assignment and C-NEAT.

### OrbitML

I hoped that orbits better predicted by OrbitML would lead to better schedules. But a schedule is prepared about a day ahead, and one day out, the orbit error only shifts the passes by a few hundredths of a second. OrbitML mostly pays off for predictions two weeks out.

The two projects are still alike: both keep a classical method and only learn part of the problem. OrbitML corrects SGP4's error, and Du et al. only choose which satellite takes each photo.

### Limits

These results have their limits: five scenarios per size, mostly a single run per method, and 30 minutes of training instead of 24 hours. Some parameters, such as how long a photo takes, are my own choices, and other values could change the gaps.

### References

[1] Y. Du, T. Wang, B. Xin, L. Wang, Y. Chen and L. Xing, *A Data-Driven Parallel Scheduling Approach for Multiple Agile Earth Observation Satellites*, IEEE Transactions on Evolutionary Computation, 24(4), 2020.

[2] K. O. Stanley and R. Miikkulainen, *Evolving Neural Networks through Augmenting Topologies*, Evolutionary Computation, 10(2), 2002.
