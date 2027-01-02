# WeirdGunGameCalc
> A tool to bruteforce all combinations of guns in the roblox game "Weird Gun Game"

## About

`Data last updated on 28 Dec 2026`<br/>

This c++ tool reads data from `Data/FullData.json` and calculates all possible combinations of guns in [Weird Gun Game](https://www.roblox.com/games/94590879393563/). 
Please note that I am not affiliated with the [Redscape Interactive Projects](https://www.roblox.com/communities/35232296/Redscape-Interactive-Projects#!/about)
group and don't have *direct* access to the source code of the game. This is
purely a personal project in my attempt to learn c++. Any interesting builds
will be updated in the `InterestingBuilds` folder. If you find any guns that
have stats that are different from the game please notify me (@theme222) or
opacef (@idontreallycare) on discord or open an issue here on github.

## Dataset

Previously data was read from a list of .txt files that contained the partlist
originally provided by @zyadak. This was then verified later by reading roblox
memory using @emma.5829's script. The data was merged with @spiderkitty410's
google sheet which you can find
[here](https://docs.google.com/spreadsheets/d/1Kc9aME3xlUC_vV5dFRe457OchqUOrwuiX_pQykjCF68/edit?gid=911413911#gid=911413911)
This sheet that was previously maintained by @mncastorm has unfortunately gone inactive.
A new independent maintainer for a separate (private) sheet is opacef (@idontreallycare).

## Usage

**WeirdGunGameCalc has been adapted to run on the web! Try it out [here](https://wggcalc.tongsima.com)!**

*Following line this will be information on the installation of the CLI version of wggcalc.*

If you are unfamilliar with programmer *slang* and want the easy step by step guide go [here](https://scribehow.com/shared/How_to_Download_and_Run_Weird_Gun_Game_Calculator__5Ys-2XhCR5-tHUvSz9-y_g)

Download (or clone) this repository and get the [latest
release](https://github.com/theme222/WeirdGunGameCalc/releases) that corresponds
to your operating system (Currently only supported on Linux and Windows) and
place it in the directory of the repository. Run the binary / executable on
the command line by running `./wggcalc` or `wggcalc.exe` depending on your
operating system. Provide filters as flags by adding `--<filter_name> <value>`
to the command. To test if you installed it correctly, run it with `--testInstall`.

Filters can contain both a minimum amount and a maximum amount. They can be added in 2 ways:
1. Using the `--<filter_name> <min value> <max value>` flag.
2. Using the `--<filter_name><min or max> <value>` flag.

*The qoutes are required for parts that contain spaces or special characters.*
You may also force a specific part type using this syntax `--force<part type> "<part name (CASE SENSITIVE)>"`
You may ban parts by using this syntax `--ban<part type> "<partname (CASE SENSITIVE)>" "<part2>" "<part3>" ...`

You can also look for some example commands that I use to fill the
`InterestingBuilds` directory in the `Commands.sh` file.

This is the full list of flags supported:
```sh
# Result of Calculator --help 
OPTIONS:
  -h, --help                            Print this help message and exit 
  -v, --version                         Display the current version and exit. 

INPUT / OUTPUT:
  -d, --dir TEXT:DIR                    Path to the directory containing the json file (Default: Data) 
  -o, --output TEXT                     Path to the output file (Default: Results.txt) 

GENERAL:
  -t, --threads UINT:UINT in [1 - 64]   Number of threads to use (Default: AUTODETECT) 
  -s, --sort TEXT                       Sorting type (TTK DAMAGE DAMAGEEND FIRERATE PELLETS SPREADAIM 
                                        SPREADHIP RECOILAIM RECOILHIP HEALTH RANGE RANGEEND 
                                        DETECTIONRADIUS TIMETOAIM BURST SPEED MAGAZINE RELOAD DPS) 
                                        (Default: TTK) 
  -n, --number UINT                     Number of top guns to display (Default: 10) 
  -m, --method TEXT                     Method to use for calculation (BRUTEFORCE, PRUNE, DYNAMICPRUNE) 
                                        (Default: DYNAMICPRUNE) 
  -i, --include TEXT ...                Categories to include in the calculation (AR, Sniper, LMG, SMG, 
                                        Shotgun, Weird) 
  -p, --priority TEXT                   Sort direction priority (HIGHEST, LOWEST) (Default: AUTO) 
  --mh, --defaultMaxHealth INT          Set the player max health for TTK calculation (Default: 100) 

TESTING:
    --detailed                          Display all stats of the gun including irrelevant ones 
    --debug                             Enter debug mode (also does --detailed) 
    --testInstall                       Test the current installation and attempt to read from data 
                                        files. 

FORCE / BAN PARTS:
    --fb, --forceBarrel TEXT ...        Force the calculator to use a list of barrels 
    --fm, --forceMagazine TEXT ...      Force the calculator to use a list of magazines 
    --fg, --forceGrip TEXT ...          Force the calculator to use a list of grips 
    --fs, --forceStock TEXT ...         Force the calculator to use a list of stocks 
    --fc, --forceCore TEXT ...          Force the calculator to use a list of cores 
    --bb, --banBarrel TEXT ...          Ban the calculator from using a list of barrels 
    --bm, --banMagazine TEXT ...        Ban the calculator from using a list of magazines 
    --bg, --banGrip TEXT ...            Ban the calculator from using a list of grips 
    --bs, --banStock TEXT ...           Ban the calculator from using a list of stocks 
    --bc, --banCore TEXT ...            Ban the calculator from using a list of cores 
    --banPriceType TEXT ...             Ban the calculator from using a part / core with a
                                        cost type (COIN, WC, ROBUX, LIMITED, SPECIAL)
    --ffm --forceFiringMode             Force the calculator to use a list of firing modes
    --bfm --banFiringMode               Ban the calculator from using a list of firing modes
    
# Filters here also contain a min and max version (removed for brevity). 
# For example --speed -> --speedMin --speedMax
--damage, --damageStart [FLOAT,FLOAT] Damage range to filter (START)
--damageEnd             [FLOAT,FLOAT] Damage range to filter (END)
--magazine              [FLOAT,FLOAT] Size of magazine to filter
--spreadHip             [FLOAT,FLOAT] Spread range to filter (HIP)
--spreadAim             [FLOAT,FLOAT] Spread range to filter (AIM)
--recoilHip             [FLOAT,FLOAT] Recoil range to filter (HIP)
--recoilAim             [FLOAT,FLOAT] Recoil range to filter (AIM)
--speed                 [FLOAT,FLOAT] Movement speed range to filter
--fireRate              [FLOAT,FLOAT] Fire rate range to filter
--health                [FLOAT,FLOAT] Health range to filter
--pellet                [FLOAT,FLOAT] Pellet range to filter
--timeToAim             [FLOAT,FLOAT] Time to aim range to filter
--reload                [FLOAT,FLOAT] Reload time to filter
--detectionRadius       [FLOAT,FLOAT] Detection radius range to filter
--range, --rangeStart   [FLOAT,FLOAT] Dropoff studs range to filter (START)
--rangeEnd              [FLOAT,FLOAT] Dropoff studs range to filter (END)
--burst                 [FLOAT,FLOAT] Burst range to filter
--TTK                   [FLOAT,FLOAT] TTK range to filter
--TTKEnd                [FLOAT,FLOAT] TTK end range to filter
--DPS                   [FLOAT,FLOAT] DPS range to filter
--DPSEnd                [FLOAT,FLOAT] DPS end range to filter
```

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

Historically there have been a total of **3 methods** inside of the calculator: **DynamicPrune**, **Prune**, and **Bruteforce**. Currently, only **DynamicPrune** is actively supported — the other two are legacy methods kept below for context.

**TL;DR**

* **DynamicPrune (Current / Default)** is fast when there is a small subset of guns that are much better than the rest (and also works well with good filters), while keeping memory usage low.
* **Prune (Legacy)** was extremely fast when filters were restrictive, but could eat up a huge amount of memory.
* **Bruteforce (Legacy)** was the simplest and sadly the *slowest*.

The core difficulty of this problem is that a gun is built from **5 independent parts**
(barrel, magazine, grip, stock, core). If there are $n$ total parts, then each group
contains roughly $n/5$ parts and the total search space is:

$$
\left(\frac{n}{5}\right)^5 \approx O(n^5)
$$

All three methods ultimately must respect this — the trick is **how much work they skip**
and **how much memory they use to do it.**

---

### DynamicPrune

$O(n^5)$ Time Complexity | $O(n \cdot t)$ Memory Complexity *(where $t$ is the number of threads)*

DynamicPrune is based on two observations: **most possible gun combinations are
obviously bad or invalid**, and **the number of top results we want is tiny compared
to all the guns that fit our filters.**

Instead of building full guns immediately, it builds them **incrementally** across
5 “levels” in the same order the game computes stats:

1. Core
2. Core + Magazine
3. Core + Magazine + Barrel
4. Core + Magazine + Barrel + Stock
5. Core + Magazine + Barrel + Stock + Grip

At each level, it asks:

> “Is there *any* way for this partial gun to still pass the filters—and beat the
best guns we've already found—after adding the remaining parts?”

To answer that, it precomputes **best/worst-case stat bounds** from the
remaining parts using a "HighLow" data structure. Example: if the best possible
grip can only increase firerate by $\times 1.07$, and your current build would still
fail the filter (or fail to beat your current top guns) even after that boost… then
the branch is discarded immediately.

To handle this dynamic threshold across multiple threads, DynamicPrune uses an
atomic variable `currentBestThreshold_a`. Each thread maintains its own priority
queue holding its top guns, where the top of the queue is the **worst** gun in that
thread's top list (ready to be popped when a better one is found). Whenever a
thread's queue is full, it tries to tighten `currentBestThreshold_a` with its queue's
worst gun — updating it only if that value is **better** than the current threshold.
In other words, `currentBestThreshold_a` tracks the **best (strictest)** cutoff
across all threads' queues: once any single thread already has enough valid guns at
least that good, no branch that can't beat this threshold can ever make the final top
list, so it gets pruned immediately.

DynamicPrune traverses these 5 levels using a **DFS-style** approach (nested loops)
to conserve memory, since the search tree is incredibly wide but only 5 layers deep.
It also precomputes the core penalty onto copies of the part lists at the start of
each core iteration, giving a significant speedup while keeping memory at
$O(n \cdot t)$ (where $t$ is the number of threads), since each thread only holds one
penalized copy of the parts at a time.

---

### Prune (Legacy)

$O(n^5)$ Time Complexity | $O(n^4)$ Memory Complexity

Prune was the predecessor to DynamicPrune. It used the same HighLow bounding and
5-level incremental filtering idea, but **without** the dynamic threshold and using a
**BFS-style** traversal instead of DFS:

1. Core
2. Core + Magazine
3. Core + Magazine + Barrel
4. Core + Magazine + Barrel + Grip
5. Core + Magazine + Barrel + Grip + Stock

Because it ran breadth-first, once it finished a level it saved every surviving
partially completed gun to be evaluated by the next level. The space requirement was
roughly $O(n^4 \cdot \text{sizeof}(\text{Gun}))$ because at the deepest
“almost-complete” level, there could still be many valid candidates outstanding.

Also, Prune assumed that **stats are independent from each other** and evaluated Grip
before Stock, which complicated pellet modifiers and damage falloff. To handle this:

* pellet effects were bounded by adjusting damage, spread, and pellet ranges during initialization
* falloff was modeled using a derived `falloffFactor`
* during the last layer these values were recalculated to accurately apply pellet effects

*(DynamicPrune later switched the Stock and Grip order to match the in-game
calculation order, allowing stats to be computed incrementally through each level
with greater accuracy instead of recalculating at the end.)*

---

### Bruteforce (Legacy)

$O(n^5)$ Time Complexity | $O(1)$ Memory Complexity

The way this method worked was by iterating through all possible combinations of
creating a gun. Each gun can have a unique barrel, magazine, grip, stock, and
core. This was the simplest and first method I derived for solving this. It ran a
total of $(n/5)^5$ times, causing this method to have an $O(n^5)$ time complexity,
although it didn't save any extra data thus having a memory complexity of only
$O(1)$.
