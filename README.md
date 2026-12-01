# XBot experimental datasets

Raw logs of the experiments reported in *"Distributed Control for a Hybrid Leg-Wheel Quadruped Robot: A micro-ROS Based Approach"* (IEEE Access). The files are the outputs of the logger and of the test scripts, as recorded. Related repositories: firmware ([xbot-microros](https://github.com/Diogo1221/xbot-microros)) and CAD models ([xbot-cad](https://github.com/Diogo1221/xbot-cad)).

## Layout

| Folder | Experiment |
|---|---|
| `Tau_mech_step_responses/` | Joint step responses used to estimate the mechanical time constant (`M1`, `M2_current`, `M2_previous`) |
| `Test_A_last_mile_latency/` | A1 per-board latency, A2 GPIO clock-synchronization check, A3 eight boards walking, A4 loopback mode |
| `Test_B_long_duration/` | 30 min walking runs (`B1_30min`, `B2_30min`) |
| `Test_C_fault_tolerance/` | C-a supervisor restart, C-b Agent and leg_coordinator restarts, C-c board disconnect, C-d/C-e switch congestion (flood) |
| `Test_D_simulation_fidelity/` | Hardware (`real`) and independent-simulation (`sim`) joint trajectories |
| `Test_E_rolling_suspended/` | E-a ROLL_READY transition, E-b steering mode and wheel speed |
| `Test_F_floor_rolling/` | Floor rolling: M3 alignment and straight runs |
| `Test_G_suspended_walking/` | G-a forward/backward walking (joint-space planner and sine baseline), G-b task-space planner |
| `Test_H_load_bearing/` | H-a stand-up, H-b floor walking attempt |

## File types

* `events.csv` (`t_wall,t_mono,event,detail`): event log of the test script (start, walk_on, agent_kill, agent_up, tcpdump_loss, end, ...).
* `cpu_*.csv` (`t_ns,name,pid,cpu_pct`): CPU use per process on the Raspberry Pi 5; `pid` is the Linux process id.
* `timings_*.json`: start and end times of the walking window of a run.
* Joint logs: `t_elapsed_s` plus the feedback of each motor (`Lx_My` or `Lx_TOP/BOT_jy`) and the commanded values (`_cmd`); rolling logs also carry the wheel commands and feedback (`wcmd`, `wfb`), `roll_ready` and `steer_mode`.
* Latency logs (Test A, Test C flood): `transport_us`, `sched_us` and `return_path_us` per received frame; `A2_gpio_clock_sync` has `t_gpio_us`, `t_fw_us` and `sync_error_us`.
* `*.pcap.gz`: packet captures on the Pi 5 (`eth0` is the wired port, `tap_w5500` the tap of the direct-attached board). `t2_eth0` is split into four consecutive parts (`_part1` to `_part4`, packets in order, no overlap); each part is a valid capture once decompressed.
* `bag_*`: ROS 2 bag (SQLite3) of the leg_coordinator restart run.
* `# ...` header lines in some CSV files hold the test metadata written by the logger.

Timestamps in `_ns` columns are nanoseconds since the Unix epoch on the Pi 5 clock.

## Licence

CC-BY-4.0. See `LICENSE`.
