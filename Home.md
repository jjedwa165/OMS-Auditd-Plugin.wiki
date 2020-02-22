Tested usiing auomsctl binary and gdb server runnig on Azure Ubuntu 18.04 VM (kernel 5.x) with gdbserver

```gdbserver localhost:1234 ./auomsctl tap```

Was able to see messages being collected from `auomscollect` at the same time as `auomsctl tap`

Example:

```
$ sudo ./auomsctl tap
Connecting to AUDIT NETLINK socket
Opening audit NETLINK socket
Checking for auditd multicast support
Netlink: starting
type=SYSCALL audit(1582391416.337:1582473): arch=c000003e syscall=59 success=yes exit=0 a0=7f8eefe29008 a1=7f8ee8bd1cb8 a2=7f8ef62a0f00 a3=8 items=2 ppid=52086 pid=100733 auid=4294967295 uid=998 gid=999 euid=998 suid=998 fsuid=998 egid=999 sgid=999 fsgid=999 tty=(none) ses=4294967295 comm="pgrep" exe="/usr/bin/pgrep" key="auoms"
type=EXECVE audit(1582391416.337:1582473): argc=4 a0="pgrep" a1="-U" a2="omsagent" a3="omiagent"
type=CWD audit(1582391416.337:1582473): cwd="/"
```

Concurrent with:

```
# pgrep auomscollect
90992
# strace -p 90992 -f -e trace=recvfrom
strace: Process 90992 attached with 8 threads
[pid 91000] recvfrom(6, [{{len=317, type=AUDIT_SYSCALL, flags=0, seq=0, pid=0}, "\x61\x75\x64\x69\x74\x28\x31\x35\x38\x32\x33\x39\x31\x34\x39\x36\x2e\x34\x38\x31\x3a\x31\x35\x38\x32\x36\x38\x35\x29\x3a\x20\x61"...}, "\x22\x20\x6b\x65\x79\x3d\x22\x61\x75\x6f\x6d\x73\x22"], 16384, 0, {sa_family=AF_NETLINK, nl_pid=0, nl_groups=00000000}, [12]) = 333
[pid 91000] recvfrom(6, [{{len=84, type=AUDIT_EXECVE, flags=0, seq=0, pid=0}, "\x61\x75\x64\x69\x74\x28\x31\x35\x38\x32\x33\x39\x31\x34\x39\x36\x2e\x34\x38\x31\x3a\x31\x35\x38\x32\x36\x38\x35\x29\x3a\x20\x61"...}, {len=1629495924, type=0x3d33 /* AUDIT_??? */, flags=NLM_F_MULTI|NLM_F_DUMP_FILTERED|0x6f00, seq=1734437229, pid=578055781}], 16384, 0, {sa_family=AF_NETLINK, nl_pid=0, nl_groups=00000000}, [12]) = 100
```

Under unicast auditd conditions you *shouldn't* be able to pull auditd NETLINK messages from kaudit at the same time. 

Comparing the strace outputs of both `auomsctl tap` and `auomscollect` show *similar* messages with the same size in the same order with the same returned length. This *implies* a positive result. Note the `nl_groups` from `auomscollect` is `0` vs `1` for `auomsctl` signaling unicast versus multicast. Also of note the arguments from the recvfrom systcalls are different, but since these syscalls are from different message handling routines this is expected.  

After dumping the ASCII content of the messages the logs appear to be replicated on the multicast socket (3) from the unicast (6) one

Also by accident I started two instances of the multicast receiver and they did starve each other. We should probably pick a higher multicast group identifier to ensure we don't clash with another tool (i.e auditbeats) 

### auomscollect ###

```
# strace -p 90992 -f -e trace=recvfrom -e read=all
[pid 91000] recvfrom(6, [{{len=161, type=0x450 /* AUDIT_??? */, flags=0, seq=0, pid=0}, "\x61\x75\x64\x69\x74\x28\x31\x35\x38\x32\x33\x39\x38\x31\x32\x31\x2e\x30\x36\x37\x3a\x31\x36\x30\x32\x37\x33\x39\x29\x3a\x20\x70"...}, "\x20\x72\x65\x73\x3d\x73\x75\x63\x63\x65\x73\x73\x27"], 16384, 0, {sa_family=AF_NETLINK, nl_pid=0, nl_groups=00000000}, [12]) = 177
 | 00000  a1 00 00 00 50 04 00 00  00 00 00 00 00 00 00 00  ....P........... |
 | 00010  61 75 64 69 74 28 31 35  38 32 33 39 38 31 32 31  audit(1582398121 |
 | 00020  2e 30 36 37 3a 31 36 30  32 37 33 39 29 3a 20 70  .067:1602739): p |
 | 00030  69 64 3d 31 31 39 36 32  36 20 75 69 64 3d 30 20  id=119626 uid=0  |
 | 00040  61 75 69 64 3d 30 20 73  65 73 3d 35 33 32 35 20  auid=0 ses=5325  |
 | 00050  6d 73 67 3d 27 6f 70 3d  50 41 4d 3a 73 65 74 63  msg='op=PAM:setc |
 | 00060  72 65 64 20 61 63 63 74  3d 22 72 6f 6f 74 22 20  red acct="root"  |
 | 00070  65 78 65 3d 22 2f 75 73  72 2f 73 62 69 6e 2f 63  exe="/usr/sbin/c |
 | 00080  72 6f 6e 22 20 68 6f 73  74 6e 61 6d 65 3d 3f 20  ron" hostname=?  |
 | 00090  61 64 64 72 3d 3f 20 74  65 72 6d 69 6e 61 6c 3d  addr=? terminal= |
 | 000a0  63 72 6f 6e 20 72 65 73  3d 73 75 63 63 65 73 73  cron res=success |
 | 000b0  27                                                '                |
[pid 91000] recvfrom(6, [{{len=167, type=0x452 /* AUDIT_??? */, flags=0, seq=0, pid=0}, "\x61\x75\x64\x69\x74\x28\x31\x35\x38\x32\x33\x39\x38\x31\x32\x31\x2e\x30\x37\x31\x3a\x31\x36\x30\x32\x37\x34\x30\x29\x3a\x20\x70"...}, "\x6f\x6e\x20\x72\x65\x73\x3d\x73\x75\x63\x63\x65\x73\x73\x27"], 16384, 0, {sa_family=AF_NETLINK, nl_pid=0, nl_groups=00000000}, [12]) = 183
 | 00000  a7 00 00 00 52 04 00 00  00 00 00 00 00 00 00 00  ....R........... |
 | 00010  61 75 64 69 74 28 31 35  38 32 33 39 38 31 32 31  audit(1582398121 |
 | 00020  2e 30 37 31 3a 31 36 30  32 37 34 30 29 3a 20 70  .071:1602740): p |
 | 00030  69 64 3d 31 31 39 36 32  36 20 75 69 64 3d 30 20  id=119626 uid=0  |
 | 00040  61 75 69 64 3d 30 20 73  65 73 3d 35 33 32 35 20  auid=0 ses=5325  |
 | 00050  6d 73 67 3d 27 6f 70 3d  50 41 4d 3a 73 65 73 73  msg='op=PAM:sess |
 | 00060  69 6f 6e 5f 63 6c 6f 73  65 20 61 63 63 74 3d 22  ion_close acct=" |
 | 00070  72 6f 6f 74 22 20 65 78  65 3d 22 2f 75 73 72 2f  root" exe="/usr/ |
 | 00080  73 62 69 6e 2f 63 72 6f  6e 22 20 68 6f 73 74 6e  sbin/cron" hostn |
 | 00090  61 6d 65 3d 3f 20 61 64  64 72 3d 3f 20 74 65 72  ame=? addr=? ter |
 | 000a0  6d 69 6e 61 6c 3d 63 72  6f 6e 20 72 65 73 3d 73  minal=cron res=s |
 | 000b0  75 63 63 65 73 73 27                              uccess'          |

```

### auomsctl tap ###

```
# strace -p 119110 -f -e trace=recvfrom -e read=all
[pid 119110] recvfrom(3, {{len=177, type=0x450 /* AUDIT_??? */, flags=0, seq=0, pid=0}, "\x61\x75\x64\x69\x74\x28\x31\x35\x38\x32\x33\x39\x38\x31\x32\x31\x2e\x30\x36\x37\x3a\x31\x36\x30\x32\x37\x33\x39\x29\x3a\x20\x70"...}, 16384, 0, {sa_family=AF_NETLINK, nl_pid=0, nl_groups=0x000001}, [12]) = 177
 | 00000  b1 00 00 00 50 04 00 00  00 00 00 00 00 00 00 00  ....P........... |
 | 00010  61 75 64 69 74 28 31 35  38 32 33 39 38 31 32 31  audit(1582398121 |
 | 00020  2e 30 36 37 3a 31 36 30  32 37 33 39 29 3a 20 70  .067:1602739): p |
 | 00030  69 64 3d 31 31 39 36 32  36 20 75 69 64 3d 30 20  id=119626 uid=0  |
 | 00040  61 75 69 64 3d 30 20 73  65 73 3d 35 33 32 35 20  auid=0 ses=5325  |
 | 00050  6d 73 67 3d 27 6f 70 3d  50 41 4d 3a 73 65 74 63  msg='op=PAM:setc |
 | 00060  72 65 64 20 61 63 63 74  3d 22 72 6f 6f 74 22 20  red acct="root"  |
 | 00070  65 78 65 3d 22 2f 75 73  72 2f 73 62 69 6e 2f 63  exe="/usr/sbin/c |
 | 00080  72 6f 6e 22 20 68 6f 73  74 6e 61 6d 65 3d 3f 20  ron" hostname=?  |
 | 00090  61 64 64 72 3d 3f 20 74  65 72 6d 69 6e 61 6c 3d  addr=? terminal= |
 | 000a0  63 72 6f 6e 20 72 65 73  3d 73 75 63 63 65 73 73  cron res=success |
 | 000b0  27                                                '                |
[pid 119110] recvfrom(3, {{len=183, type=0x452 /* AUDIT_??? */, flags=0, seq=0, pid=0}, "\x61\x75\x64\x69\x74\x28\x31\x35\x38\x32\x33\x39\x38\x31\x32\x31\x2e\x30\x37\x31\x3a\x31\x36\x30\x32\x37\x34\x30\x29\x3a\x20\x70"...}, 16384, 0, {sa_family=AF_NETLINK, nl_pid=0, nl_groups=0x000001}, [12]) = 183
 | 00000  b7 00 00 00 52 04 00 00  00 00 00 00 00 00 00 00  ....R........... |
 | 00010  61 75 64 69 74 28 31 35  38 32 33 39 38 31 32 31  audit(1582398121 |
 | 00020  2e 30 37 31 3a 31 36 30  32 37 34 30 29 3a 20 70  .071:1602740): p |
 | 00030  69 64 3d 31 31 39 36 32  36 20 75 69 64 3d 30 20  id=119626 uid=0  |
 | 00040  61 75 69 64 3d 30 20 73  65 73 3d 35 33 32 35 20  auid=0 ses=5325  |
 | 00050  6d 73 67 3d 27 6f 70 3d  50 41 4d 3a 73 65 73 73  msg='op=PAM:sess |
 | 00060  69 6f 6e 5f 63 6c 6f 73  65 20 61 63 63 74 3d 22  ion_close acct=" |
 | 00070  72 6f 6f 74 22 20 65 78  65 3d 22 2f 75 73 72 2f  root" exe="/usr/ |
 | 00080  73 62 69 6e 2f 63 72 6f  6e 22 20 68 6f 73 74 6e  sbin/cron" hostn |
 | 00090  61 6d 65 3d 3f 20 61 64  64 72 3d 3f 20 74 65 72  ame=? addr=? ter |
 | 000a0  6d 69 6e 61 6c 3d 63 72  6f 6e 20 72 65 73 3d 73  minal=cron res=s |
 | 000b0  75 63 63 65 73 73 27                              uccess'          |


```
