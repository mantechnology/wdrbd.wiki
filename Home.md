### Plan
The latest version released to date is WDRBD 1.5.2 (2018.3.27)

In the future, WDRBD will be improved and provided with many features such as growing online volume, performance improvement for massive I/O, replication performance monitoring, and OS volume replication, etc. (sooner or later)

However, the most important consideration for us is the stability and replication integrity of WDRBD. These features will not be delivered with reduced reliability. Based on our policy, WDRBD has already proven its stability by acquiring many installations and applications for large enterprise infrastructures.

Our team was going to continue to apply the original DRBD9 patches, but, From now on we will plan to apply the drbd9's patches as conservatively because Some of the patches in drbd9 are causing a lot of side effects and some of them do not fit into the porting environment to Windows. We suffered a lot of damage by applying drbd9 patch indiscriminately, and in return we had to take a rollback of the patch. We do not want to repeat that mistake again.

WDRBD is a lot stabilized, but our team is still fighting many hidden bugs in original DRBD9, and we spend a lot of time trying to get rid of them. Eventually, we will get peace of mind.

I expect to see the arrival of WDRBD armed with better features soon.


### QnA
You can ask a question about WDRBD's all issues .(https://github.com/mantechnology/wdrbd/issues)

In your Question, **WDRBD version (drbdcon /s), WDRBD configuration file**, **drbdlog (just 'drbdlog' in command line) is required**.

Thank you.


### [Quick Start](https://github.com/mantechnology/wdrbd/wiki/Quick-Start)

### [WDRBD Porting Report](https://github.com/mantechnology/wdrbd/wiki/WDRBD-Porting-Report)

### [WDRBD User's Guide](https://github.com/mantechnology/wdrbd/wiki/WDRBD-User's-Guide)

### [Downloads & Release Note](https://github.com/mantechnology/wdrbd/releases)