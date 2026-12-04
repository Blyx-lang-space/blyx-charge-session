# Charge Session

![Royal flycatcher](vendor/charge_session/assets/logo.png)

Schedule a battery charging session to a target percentage with pause, resume and completion.

Logistics, utilities and production · framework · 0.1.3

Framework bird: Royal flycatcher.

<!-- blyx-repository-traffic -->
[![GitHub views, clones, stars and forks for blyx-charge-session](https://raw.githubusercontent.com/Rahulchaube1/blyxxxx/refs/heads/codex/github-traffic/cards/blyx-charge-session.svg)](https://github.com/Rahulchaube1/blyxxxx/blob/codex/github-traffic/README.md#blyx-charge-session)

## Drive the workflow

Start with `charge_session_start()`. For each event call `charge_session_step(snapshot, event, value)`, persist the returned snapshot, and dispatch `charge_session_command(snapshot)` to your application’s adapter. The host owns I/O, event ordering, duplicate detection and durable command delivery. A matching event produces one command. Rejected events retain the phase and saved quantity. An invalid snapshot yields an empty vector.

The snapshot contains phase ID, saved quantity and last command ID. Event values are whole numbers from zero through one billion. In the table, **x** is the event value and **r** is the saved quantity. Rules match in listed order. To validate a whole history without running effects use `charge_session_replay(events, values)`. It returns the final snapshot or an empty vector on rejection.

| Current phase | Event | Guard | Next phase | Command | New quantity |
|---|---|---|---|---|---|
| idle | target | x>0 and x<=100 | charging | enable_charger | x |
| charging | level | x<r | charging | continue_charge | r |
| charging | level | x>=r and x<=100 | done | disable_charger | r |
| charging | pause | always | paused | disable_charger | r |
| paused | resume | always | charging | enable_charger | r |

Phase IDs in order from zero: idle, charging, done, paused.

## Replay your own events

After installing the demo, run the following from its directory. Supply alternating event names and integer values. The command prints each requested action and exits with status 1 at the first rejected transition, or 2 for malformed arguments.

```sh
blyxc native-run main.blyx -- target 80 level 70 pause 0 resume 0 level 80
```

## Run this checkout

Run `blyxc native-run main.blyx` to reproduce `expected.txt`. Run `blyxc native-run checks.blyx` and compare the complete output with `checks-expected.txt`.

## Try the published project

```sh
nest demo charge_session@0.1.2
blyxc native-run charge_session-demo/main.blyx
```

Install with `nest add charge_session@0.1.2` and import `vendor::charge_session::charge_session`.

Maintained by Rahul Chaube. [Blyx](https://www.blyx-lang.space) · [GitHub](https://github.com/Rahulchaube1) · [LinkedIn](https://www.linkedin.com/in/rahulchaube1) · [Sponsor](https://github.com/sponsors/Rahulchaube1)

<!-- blyx-installation-check -->
## Check the installation

After extracting the Nest archive, run this command from the directory containing `vendor/`. The check uses the Blyx 0.2.3 general native toolchain.

```sh
blyxc native-run vendor/charge_session/verify_install.blyx
```

On success it prints `charge_session: installation checks passed` and exits with status 0. A failure prints its check number and description on standard error and exits with status 1. The cases exercise the package's state transitions, rejected inputs and replay.

To call the 14 checks from your own Blyx test program, import `vendor::charge_session::verification` and call `charge_session_verify_install()`. The function returns zero on success or the first failed check number. Pass the number to `charge_session_check_name(code)` to retrieve the description.

The [Blyx framework editor source](https://github.com/Rahulchaube1/blyxxxx/tree/framework-editors-2026.12/editors/frameworks) also documents the editor editions.

<!-- /blyx-installation-check -->

<!-- blyx-batch-api -->
## Resume a partially accepted event batch

Import `vendor::charge_session::batch`. Pass the current state, an event list and a parallel numeric vector to `charge_session_replay_chunk(state, events, values)`. The receipt is `[status, accepted, phase, saved, prior_action]`. Status 0 means every event was accepted. Status 1 identifies the first rejected event at the zero-based index `accepted`. Call `charge_session_resume(receipt)` to recover the last accepted checkpoint, correct the failed event and submit the remaining input. Unequal input lengths return `[2, 0]`. Invalid starting states return `[3, 0]`.

Run `blyxc native-run vendor/charge_session/batch_example.blyx` from an extracted Nest package. It accepts the `target` event, stops at an unknown event and resumes from the checkpoint through `level`. The final command is `disable_charger`.

<!-- blyx-window-api -->
## Retry an overlapping event window

Import `vendor::charge_session::window`. Start with `charge_session_cursor()`, then pass the cursor, the first zero-based offset, the events and their values to `charge_session_replay_window`. Store the returned cursor with your application checkpoint. Resending all or part of the same immutable stream skips every already accepted offset. Give each independent stream its own cursor.

The result contains status, the next absolute offset and the three fields of the framework's state. Status 0 accepts the window, 1 points to the first rejected event, 2 reports a gap and 3 reports an invalid range or unequal input lengths. Offsets fit exactly through 9,007,199,254,740,991. An invalid checkpoint yields an empty vector. The example replays 5 events twice and ends at offset 5 both times.
