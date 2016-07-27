go to [WDRBD Releases](https://github.com/mantechnology/wdrbd/releases)







# 1.1.8 

## Bug
[DW-1063] - DV violation wait at dispatch level in drbd_send_sizes


# 1.1.7 
## Bug
[DW-1046] - fix hang while drbdsetup down

[DW-1049] - fix crash while drbd_adm_attach

[DW-1051] - fix crash . loglink memory overflow

[DW-1061] - DV Violation wait at dispatch level

## Improvement
[DW-996] - Improve connection fail in case of Disk size's differency 



# 1.1.6
## Bug
[DW-926] - fix call SB Handler

[DW-956] - after intial config, leave outdated

[DW-979] - fix sync freeze while secondary node's up/down repeatedly

[DW-980] - fix sync freeze after secondary reconnect

[DW-1010] - fix install fail issue on unicode user account name

[DW-1011] - fix OOS remaining after Secondary power reset in 1:1 Async 

[DW-1012] - fix primary OOS remaining after io stress on AHEAD mode

[DW-1015] - fix crash(WskSend NULL dereference) while reboot

[DW-1017] - fix switch-over fail on Mirror Disk resource 

[DW-1024] - fix replication problem on Shared volume config 

[DW-1029] - fix loglink crash

[DW-1030] - fix resync problem in case of 1:1 Outdated node

[DW-1036] - fix Loglink wait at completion routine

[DW-1039] - adjust c-plan-ahead default value

## Task
[DW-1016] - LDRBD patch 2de4880 to 605195a


# 1.1.2

## Bug
[DW-885] - fix 1:2 resync problem(after network is disconnected on Sync/Replication, resync progress is not done in Ahead mode).

[DW-886] - fix crash issue while disk is removing from disk manager.

[DW-892] - fix outdated issue. (after 1:2 sync is done, one node's state is Outdated).

[DW-897] - fix resync issue (while 1:2 invalidate-remote on primary, resync problem occurred on reconnect progress).

[DW-900] - fix system hang after primary power reset

[DW-903] - fix spinlock recurion in drbd_free_peer_reqs.

[DW-907] - fix SyncTarget resync problem issue. 

[DW-917] - fix oos issue(negative value).

[DW-918] - fix "Failed to RegCreateKeyEx( ). Status(0x5)" error

[DW-927] - fix crash on up-down-up

[DW-934] - adjust drbd.conf's Environment variables.

[DW-950] - fix timeout hang while down

## Task
[DW-933] - LDRBD patch a49b0a7 to 14d2eea

