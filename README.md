# WeirdGunGameCalc
> A tool to bruteforce all combinations of guns in the roblox game "Weird Gun Game"

## About

`Data last updated on 28 Dec 2026`<br/>
`The original README can be found at the original github repo, and in this repo's files`

This c++ tool made by theme222 reads data from `Data/FullData.json` and calculates all possible combinations of guns in [Weird Gun Game](https://www.roblox.com/games/94590879393563/). 
Please note that he and I am not affiliated with the [Redscape Interactive Projects](https://www.roblox.com/communities/35232296/Redscape-Interactive-Projects#!/about)
group and don't have *direct* access to the source code of the game. If you find any guns that
have stats that are different from the game please notify me (opacef / @idontreallycare) on discord or open an issue here on github.

This fork exists as a hub for me (opacef / @idontreallycare) to document my personal additions.

## Dataset

Currently data is maintained through direct additions and changes to the fulldata.json file, an update to the spreadsheet is in the works

Previously data was read from a list of .txt files that contained the partlist
originally provided by @zyadak. This was then verified later by reading roblox
memory using @emma.5829's script. The data was merged with @spiderkitty410's
google sheet which you can find
[here](https://docs.google.com/spreadsheets/d/1Kc9aME3xlUC_vV5dFRe457OchqUOrwuiX_pQykjCF68/edit?gid=911413911#gid=911413911).
This sheet that was previously maintained by @mncastorm has unfortunately gone inactive.

## Usage

**WeirdGunGameCalc has been adapted to run on the web! Try it out [here](https://wggcalc.tongsima.com)!**
Personal documentation on using and installing the website version https://docs.google.com/document/d/1Y8lnxPUA-4WuLCav6WL2sPEz-sDkEDgjZRrirjJdwn0/edit?usp=sharing

## Compile from source
### Prerequisites
g++ that supports c++20 onwards. (Or really any c++ compiler)

### Libraries
You will have to download 2 dependencies:

1. [json.hpp](https://github.com/nlohmann/json/releases)
2. [CLI11.hpp](https://www.github.com/CLIUtils/CLI11/releases)

And add it to a new directory called `include` in the same directory as `wggcalc-cli.cpp`.

The directory structure should look like this:
```
├── wggcalc-cli.cpp
├── wggcalc.hpp
├── include
│   ├── CLI11.hpp
│   └── json.hpp
├── ...
```

### Run
Replace wggcalc with wggcalc.exe if on Windows
```sh
g++ -Iinclude -std=c++20 wggcalc-cli.cpp -o wggcalc -O3 -flto -Werror -march=native -pthread
```
No idea how to use cmake lol

## Algorithm Analysis

Historically there have been a total of **3 methods** inside of the calculator: **Bruteforce**, **Prune**, and **DynamicPrune**.

**TL;DR**

* **DynamicPrune is the recommended default.** it is fast if there are a small subset of guns that are much better than the rest. (Also works well with good filters) 
* **Prune** is extremely fast when your filters are restrictive but has shown to eat up a huge amount of memory. 
* **Bruteforce** is the simplest and sadly the *slowest*

The core difficulty of this problem is that a gun is built from **5 independent parts**
(barrel, magazine, grip, stock, core). If there are `n` total parts, then each group
contains roughly `n/5` parts and the total search space is:

```
(n/5)^5   ≈   O(n^5)
```

All three methods ultimately must respect this — the trick is **how much work they skip**
and **how much memory they use to do it.**

---

### Bruteforce

`O(n^5) Time Complexity` `O(1) Memory Complexity`

The way this method works is by iterating through all possible combinations of
creating a gun. Each gun can have a unique barrel, magazine, grip, stock, and
core. This is the simplest and first method I derived on solving this. It runs a
total of (n/5)^5 times causing this method to have an O(n^5) time complexity
although it doesn't save any extra data thus having a memory complexity of only
O(1).

### Prune

`O(n^5) Time Complexity` `O(n^4) Memory Complexity`

Prune is based on the observation that **most possible gun combinations are
obviously bad or invalid.** So instead of building full guns immediately, it
builds them **incrementally** across 5 “levels”:

1. Core
2. Core + Magazine
3. Core + Magazine + Barrel
4. Core + Magazine + Barrel + Grip
5. Core + Magazine + Barrel + Grip + Stock

At each level, it asks:

> “Is there *any* way for this partial gun to still become valid after adding
the remaining parts?”

To answer that, it precomputes **best/worst-case stat bounds** from the
remaining parts with a "HighLow" datastructure. Example: if the best possible
stock can only increase firerate by ×1.07, and your current build would still
fail the filter even after that boost… then the branch is discarded immediately.

Once it finishes a level it saves the partially completed gun to then be
evaluated by the next level. The space requirement is roughly: `O(n^4 *
sizeof(Gun))` because at the deepest “almost-complete” level, there can still be
many valid candidates outstanding.

Also, Prune assumes that **stats are independent from eachother**, which complicates pellet modifiers and damage falloff. To handle this:

* pellet effects are bounded by adjusting damage, spread and pellet ranges during initialization
* falloff is modeled using a derived `falloffFactor`
* during the last layer these values gets recalculated to accurately apply pellet effects

---

### DynamicPrune  

`O(n^5) Time Complexity` `O(n^2) Memory Complexity`

DynamicPrune is derived from Prune with the same logic: Highlow and level
filtering, but adds a dynamically changing threshold that adapts to the search
space. By taking advantage of the fact that the amount of results we want
is infinitely smaller than the total guns that fit our filters. We can only
continue to compute values that are better than the ones we have already found

DynamicPrune also computes guns on 5 different levels. 

1. Core
2. Core + Magazine
3. Core + Magazine + Barrel
4. Core + Magazine + Barrel + Stock
5. Core + Magazine + Barrel + Stock + Grip 

*You might notice that I switched up the Stock and the Grip order. This is so I
can compute the gun calculation in the same method as ingame allowing me to not
require the use of adjusting damage spread and pellet range. And instead compute
the stats incrementally through each level with greater accuracy*

DynamicPrune uses a DFS style approach instead of Prune's BFS to conserve memory
since the graph is incredibly wide but only 5 layers deep. Thus reducing the
memory requirement from `O(n^4 * sizeof(Gun))`.

It also precomputes core penalty onto the part itself during each core iteration
thus giving us a significant speedup while increasing memory to `O(n^2)`
(technically O(n * t) where t is the number of threads).

DynamicPrune uses an atomic variable `currentBestThreshold_a` to keep track of "The worst
stat across all our priority queues." Since all the guns must be stored in
a priority queue and these are seperate across multiple threads, we need to keep
track of the stat of the gun ready to be popped from the queue (when the top of
the queue contains the worst gun). Using this we can simply check if the guns
that are waiting to be computed could beat this threshold. If not, they are
pruned immediately.
