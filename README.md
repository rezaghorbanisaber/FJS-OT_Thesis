# FJS-OT: benchmark instances, detailed results and analyses

This repository contains the benchmark instances, the output files of all runs, and the detailed results workbook of the computational experiments of

> R. Ghorbani Saber. PhD thesis, Ghent University, Chapter 4: *Integrated Flexible Job Shop Scheduling and Operator Timetabling Problem* (Section 4.4).

The chapter is based on

> R. Ghorbani Saber, P. Leyman, E.-H. Aghezzaf (2026). Decision support for the integrated flexible job shop scheduling and operator timetabling problem. *International Journal of Production Research*, 1–28. https://doi.org/10.1080/00207543.2026.2642881

The results in this repository come from a complete rerun of all methods for the thesis, extended with the constraint programming (CP) models, so they differ from the tables of the published paper.

In the integrated flexible job shop scheduling and operator timetabling problem (FJS-OT), every operation is assigned to an eligible machine and sequenced, and operators are assigned to machines and shifts. Every machine–shift pair in which an operation is processed needs one qualified operator, and an operator who works a shift may not work in the next two shifts. The objective is to minimize the makespan.

The source code is not included in this repository.

## Contents

| Path | Content |
|---|---|
| `Inputs/instances/` | the 96 benchmark instances of the experiments |
| `Inputs/instances.csv` | for every instance: set, number in the thesis tables, jobs, operations, machines, shifts, operators, shift length, mean number of eligible machines per operation and of eligible operators per machine |
| `Outputs/runs.csv` | one row per run (652 runs, see below) |
| `Outputs/history.csv` | every improvement of the makespan (`UB`) and of the lower bound (`LB`) of every run, with its time |
| `Outputs/anytime.csv` | best makespan and lower bound of every run at 10, 30, 60, 120, ..., 3600 s |
| `Outputs/lp_relaxations.csv` | LP relaxation bounds of MIP_Literature and MIP_New on the 50 self-generated instances |
| `Outputs/run_outputs/<method>/<instance>` | the output file of every run: schedule, operator timetable, solution and bound history |
| `results/FJS-OT_Chapter4_results.xlsx` | the detailed results workbook: every table, figure and number of Section 4.4 as worksheet formulas on the runs |
| `results/figures/` | the figures of Section 4.4 (PDF) |

## Instances

| Set | Instances | Thesis table | Source |
|---|---|---|---|
| `T` | `Test_Instance1`–`50` | Table results1 | self-generated; 5 scale categories of 10 instances; shift length 8 |
| `S` | `sample1`–`8` | Table L2 | Ghorbani Saber et al. (2023); shift length 8 |
| `DP` | `DPpaulli_Schedule4FMS1`–`18` | Table L3 | FJSP instances 01a–18a of Dauzère-Pérès and Paulli (1997), extended with shifts and operators; shift length 56 (55 for instances 13–18) |
| `FC` | `Test_Instance<k>-FullCompetencies`, k = 1–10, 31–40 | Table FC (k = 1–10) | instances k of set T in which every operator is qualified for every machine; instances 31–40 are additional instances that are not reported in the thesis |

The scale of an instance is written as operations × machines × shifts × operators.

### Instance format

Instances are text files with literal section headers, each followed by its data (all IDs are 0-based):
- `Shifts:` the shifts of the horizon (one line);
- `Duration of shifts:` the length of every shift (one line);
- `Jobs:`, `Due Dates:`, `Weights:` one line each (due dates and weights are not used);
- `List of machines:` one line;
- `Operations Per job:` one line of operations per job;
- `Predecessors:` one line per operation with its job predecessors (empty line: no predecessor; the `S` instances have assembly operations with several predecessors);
- `Machines per operations:` one line per operation with its eligible machines;
- `Processing Times:` one line per operation with its processing time on every machine (0: not eligible);
- `workers:` the operators (one line);
- `workers-Machines:` one line per operator with the machines the operator is qualified for.

## Methods

| Name in the files | Name in the thesis | Method |
|---|---|---|
| `MIP` | MIP | P_FJS-OT with the lower-bound inequalities, solved by Gurobi |
| `LBBD` | LBBD | logic-based Benders decomposition as branch-and-check, cuts on minimal infeasible sets (deletion filter) |
| `LBBD_NG` | LBBD with no-good cuts | LBBD without cut strengthening (Section 4.4.3) |
| `CP_U` | CP | the CP model of Section 4.2.3 (machine–shift pairs without an operator as unavailability intervals, with the lower-bound inequalities), solved by CP Optimizer |
| `CP` | CP model of Ghorbani Saber et al. (2024) | the earlier CP model, extended by the horizon constraints and at most one operator per machine and shift (Section 4.4.3) |
| `MH` | Matheuristic | LNS, local branching and fix-and-optimize on P_FJS-OTExtended |
| `TSBJ_10000_60_5` | TS | extended tabu search with back jumps (10 000 iterations without improvement per trajectory, at most 5 stored solutions) |
| `FJSPEXT` | LBBD (P_FJSPExtended) | P_FJSPExtended solved by Gurobi, for full competencies (Table FC) |
| `MH_FC` | Matheuristic (P_FJSPExtended) | the matheuristic on P_FJSPExtended, for full competencies (Table FC) |
| `LPR` | MIP_Literature, MIP_New | LP relaxations of the formulation of the literature and of the strengthened formulation (Figure LPR) |

All runs have a time limit of 3600 s and seed 1, on an AMD EPYC 7552 processor (2.2 GHz). The MIP-based methods use Gurobi 11.0.0 with 8 threads, 16 GB of memory and a soft memory limit of 14 GB; the CP models use IBM ILOG CP Optimizer 22.1.2 with 8 workers and 16 GB; the TS runs sequentially on one core with 4 GB. In the matheuristic, K = 32 in local branching and K = 3 in fix-and-optimize, and every MIP has a time limit of 36 s and a relative gap of 5%.

## Output files

`Outputs/runs.csv` has one row per run:

| Column | Content |
|---|---|
| `method`, `thesis_method` | the method (see above) |
| `set`, `instance`, `number` | the instance and its number in the thesis tables |
| `obj` | makespan of the best solution (0: no solution) |
| `lb` | lower bound of an exact method (not rounded; all data are integral, so the bound used in the thesis is rounded up) |
| `time_s` | wall-clock time of the run (s) |
| `stop` | `optimal`, `time limit` or `memory limit` |
| `check` | result of an independent check of the schedule and the operator timetable: `feasible`, `no solution` or `infeasible` |
| `time_first_solution_s`, `time_best_solution_s` | time of the first solution and time at which the final makespan was reached (from the solution history) |
| `cuts` | number of feasibility cuts of LBBD |
| `info` | solver statistics of the run |

Every solution passed the check except LBBD on `Test_Instance20`, whose check fails only because a start time is reported as 58.9999 instead of 59 (solver tolerance); its makespan 67 is valid and is used in the thesis.

The output files in `Outputs/run_outputs/` contain the instance size, the makespan (`obj`, 0 without a solution), the best lower bound, the schedule (job, machine, operation, start and finish time, shifts), the operator timetable (operator, machine, shift), and the solution and bound histories (value and time in seconds).

## Workbook

`results/FJS-OT_Chapter4_results.xlsx` contains a `README` sheet that describes every sheet. The sheet `Runs` holds `Outputs/runs.csv`, and all other values are worksheet formulas on it (Excel computes them when the file is opened):

| Sheet | Content |
|---|---|
| `Instances` | `Inputs/instances.csv` |
| `Runs` | the runs, with the derived makespan (UB), rounded lower bound (LB), time to the best solution, time of the optimality proof and gap (UB − LB)/UB |
| `Results` | one row per instance with all methods side by side, the best found makespan, the RPD = (UB − best)/best of every method and the comparisons of the text |
| `Tab_results1`, `Tab_L2`, `Tab_L3`, `Tab_FC` | Tables results1, L2, L3 and FC |
| `Fig_OptimalityGaps`, `Fig_BestFound`, `Fig_RPD` | Figures OptimalityGap, BestFoundSolutions and RPD (`results/figures/OptimalityGaps.pdf`, `NumberOfBestSols.pdf`, `RPDs.pdf`) |
| `Fig_Convergence` | Figure TS (`results/figures/Convergence.pdf`), from `Outputs/history.csv` |
| `Fig_LPRelaxations` | Figure LPR, from `Outputs/lp_relaxations.csv` |
| `Text_numbers` | every number quoted in the text of Section 4.4, with its formula |

The best found makespan of an instance is the best of the MIP, LBBD, CP, the matheuristic and the TS, and the RPD of a method is averaged over the instances where it finds a solution. The optimality gap of an exact method is 100% when it finds no solution. Column FJSP of Table FC (standard FJSP model without operators, solved to optimality) comes from the experiments of the published paper and is not part of the rerun.

## References

- Dauzère-Pérès, S., Paulli, J. (1997). An integrated approach for modeling and solving the general multiprocessor job-shop scheduling problem using tabu search. *Annals of Operations Research*, 70, 281–306.
- Ghorbani Saber, R., Leyman, P., Aghezzaf, E.-H. (2023). Mixed integer programming for integrated flexible job-shop and operator scheduling in flexible manufacturing systems. *IFIP International Conference on Advances in Production Management Systems (APMS)*, 460–470.
- Ghorbani Saber, R., Leyman, P., Aghezzaf, E.-H. (2024). Modeling the integrated flexible job-shop and operator scheduling in flexible manufacturing systems. *IFAC-PapersOnLine*, 58(19), 343–348.
- Ghorbani Saber, R., Leyman, P., Aghezzaf, E.-H. (2026). Decision support for the integrated flexible job shop scheduling and operator timetabling problem. *International Journal of Production Research*, 1–28.
