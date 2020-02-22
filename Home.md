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

Comparing the strace outputs of both `auomsctl tap` and `auomscollect` show the same messages in the same order, which rules out starving...

```
# strace -p 90992 -f -e trace=recvfrom
[pid 91000] recvfrom(6, [{{len=321, type=AUDIT_SYSCALL, flags=0, seq=0, pid=0}, "\x61\x75\x64\x69\x74\x28\x31\x35\x38\x32\x33\x39\x35\x33\x39\x33\x2e\x33\x32\x37\x3a\x31\x35\x39\x34\x33\x31\x37\x29\x3a\x20\x61"...}, "\x22\x20\x6b\x65\x79\x3d\x22\x61\x75\x6f\x6d\x73\x22"], 16384, 0, {sa_family=AF_NETLINK, nl_pid=0, nl_groups=00000000}, [12]) = 337
[pid 91000] recvfrom(6, [{{len=225, type=AUDIT_EXECVE, flags=0, seq=0, pid=0}, "\x61\x75\x64\x69\x74\x28\x31\x35\x38\x32\x33\x39\x35\x33\x39\x33\x2e\x33\x32\x37\x3a\x31\x35\x39\x34\x33\x31\x37\x29\x3a\x20\x61"...}, "\x6a\x22\x20\x61\x31\x35\x3d\x22\x44\x52\x4f\x50\x22"], 16384, 0, {sa_family=AF_NETLINK, nl_pid=0, nl_groups=00000000}, [12]) = 241
[pid 91000] recvfrom(6, [{{len=73, type=AUDIT_CWD, flags=0, seq=0, pid=0}, "\x61\x75\x64\x69\x74\x28\x31\x35\x38\x32\x33\x39\x35\x33\x39\x33\x2e\x33\x32\x37\x3a\x31\x35\x39\x34\x33\x31\x37\x29\x3a\x20\x63"...}, "\x41\x67\x65\x6e\x74\x2d\x32\x2e\x32\x2e\x34\x36\x22"], 16384, 0, {sa_family=AF_NETLINK, nl_pid=0, nl_groups=00000000}, [12]) = 89
```

```
1# strace -p 111368 -f -e trace=recvfrom
[pid 111370] recvfrom(3, {{len=337, type=AUDIT_SYSCALL, flags=0, seq=0, pid=0}, "\x61\x75\x64\x69\x74\x28\x31\x35\x38\x32\x33\x39\x35\x33\x39\x33\x2e\x33\x32\x37\x3a\x31\x35\x39\x34\x33\x31\x37\x29\x3a\x20\x61"...}, 16384, 0, {sa_family=AF_NETLINK, nl_pid=0, nl_groups=0x000001}, [12]) = 337
[pid 111370] recvfrom(3, {{len=241, type=AUDIT_EXECVE, flags=0, seq=0, pid=0}, "\x61\x75\x64\x69\x74\x28\x31\x35\x38\x32\x33\x39\x35\x33\x39\x33\x2e\x33\x32\x37\x3a\x31\x35\x39\x34\x33\x31\x37\x29\x3a\x20\x61"...}, 16384, 0, {sa_family=AF_NETLINK, nl_pid=0, nl_groups=0x000001}, [12]) = 241
[pid 111370] recvfrom(3, {{len=89, type=AUDIT_CWD, flags=0, seq=0, pid=0}, "\x61\x75\x64\x69\x74\x28\x31\x35\x38\x32\x33\x39\x35\x33\x39\x33\x2e\x33\x32\x37\x3a\x31\x35\x39\x34\x33\x31\x37\x29\x3a\x20\x63"...}, 16384, 0, {sa_family=AF_NETLINK, nl_pid=0, nl_groups=0x000001}, [12]) = 89

```
