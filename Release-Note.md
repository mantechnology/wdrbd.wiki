# 1.1.2

## Bug
> [DW-885] - fix 1:2 resync problem(after network is disconnected on Sync/Replication, resync progress is not done in Ahead mode).
> [DW-886] - fix crash issue while disk is removing from disk manager.
> [DW-892] - fix outdated issue. (after 1:2 sync is done, one node's state is Outdated).
> [DW-897] - fix resync issue (while 1:2 invalidate-remote on primary, resync problem occurred on reconnect progress).
> [DW-900] - fix system hang after primary power reset
> [DW-903] - fix spinlock recurion in drbd_free_peer_reqs.
> [DW-907] - fix SyncTarget resync problem issue. 
> [DW-917] - fix oos value is negative.
> [DW-918] - fix "Failed to RegCreateKeyEx( ). Status(0x5)" error
> [DW-927] - fix crash on up-down-up
> [DW-934] - adjust drbd.conf's Environment variables.
> [DW-950] - fix timeout hang while down
## Task
> [DW-933] - LDRBD patch a49b0a7 to 14d2eea
