# Zabbix Agent

Download latest version from Releases:       
https://github.com/zabfix/Zabbix-agent/releases/tag/v7.4.9

## Introduction

Zabbix Agent is a host-side monitoring component that collects operating system and application metrics and exchanges them with a Zabbix server or proxy. It is designed to run directly on the monitored system, where it can use native operating system interfaces to obtain CPU, memory, filesystem, process, network, and service information with low collection overhead. The agent can perform passive and active checks at the same time, allowing administrators to choose the communication model separately for different items.

With passive checks, the server or proxy connects to the agent and requests a specific item key. The agent evaluates the key and returns the resulting value. With active checks, the agent connects outward, retrieves its assigned item configuration, collects values according to the configured intervals, and sends batches of data back. Active mode is useful for hosts behind NAT or restrictive firewalls because no inbound monitoring connection is required.

Common built-in keys include `system.cpu.util`, `vm.memory.size`, `vfs.fs.size`, `net.if.in`, `net.if.out`, `proc.num`, `system.uptime`, `agent.ping`, and `agent.version`. Log-oriented active items can also monitor ordinary or rotated files and extract selected values with regular expressions.

This makes it suitable for both infrastructure monitoring and application-level operational diagnostics.

The agent is extensible through aliases, loadable modules, and user parameters. A user parameter maps a custom item key to a local command, making it possible to expose application-specific state while retaining Zabbix scheduling, preprocessing, history, triggering, and alerting around the returned value.

## Configuration and Data Collection

The primary configuration file is `zabbix_agentd.conf`. Package installations on Unix-like systems normally place it under `/etc/zabbix`, while Windows installations commonly keep it with the agent service files. Configuration files use UTF-8 without a byte-order mark, and parameter values may use environment variables. Configuration can be split with `Include` directives. Included files must be readable and syntactically valid; inclusion order for files matched by a directory or wildcard should not be relied on, so the same setting should not be duplicated across fragments.

For passive checks, `Server` defines the IP addresses, CIDR networks, or DNS names from which incoming requests are accepted. `ListenPort` defaults to `10050`, and `StartAgents` controls the number of passive-check worker processes. Setting `StartAgents=0` disables passive checks and prevents the agent from listening on a TCP port.

For active checks, `ServerActive` specifies the server, proxy, or cluster endpoints from which configuration is obtained. If no port is given, the normal trapper port is used. `Hostname` is case-sensitive and must match the host configured on the monitoring side. When `Hostname` is omitted, `HostnameItem` supplies it, with `system.hostname` as the default item.

A minimal mixed-mode configuration may look like:

```text
Server=192.0.2.10
ServerActive=192.0.2.10:10051
Hostname=appnode01
```

Useful collection keys include `vfs.fs.size[/,pused]` for filesystem utilization, `proc.num[nginx]` for process count, and `net.if.in[eth0]` for received traffic. Network counters are commonly combined with change-per-second preprocessing to obtain throughput rates.

## Active Checks and Buffering

Active checks use an agent-initiated workflow. At startup the agent contacts an endpoint from `ServerActive`, identifies itself with its configured hostname, and requests the items it should execute. Configuration synchronization is incremental, so unchanged configurations are not transferred in full on every refresh. `RefreshActiveChecks` controls how often the agent requests updates and defaults to five seconds; after a refresh failure, another attempt is made after sixty seconds.

Collected active values are buffered before transmission. `BufferSend` controls the regular flush interval and defaults to five seconds, while `BufferSize` limits the in-memory value count for the classic agent. A full buffer is sent without waiting for the normal flush interval. Each active-agent session uses identifiers for submitted values, allowing duplicate values caused by connectivity problems to be recognized during processing.

`HeartbeatFrequency` controls active-check heartbeat messages and defaults to sixty seconds. These heartbeats provide a separate signal for determining whether an active agent is still communicating even when individual monitored items update less frequently.

Log monitoring is an important active-check use case. `log[]` follows a single file, while `logrt[]` handles rotated files selected by a filename pattern. Both can filter lines with regular expressions. For example, a capture group can extract a numeric counter from an application log so that the resulting item can be stored as a numeric value rather than as the complete log line. `MaxLinesPerSecond` limits the sending rate for log-oriented checks and can be overridden by parameters in the item key.

## Security and Custom Checks

Agent access should be restricted at both the transport and item-key levels. For passive checks, `Server` should contain only trusted server or proxy addresses rather than broad networks. Check execution can be controlled with `AllowKey`, `DenyKey`, `AllowKeyRegexp`, and `DenyKeyRegexp`. Rules are evaluated from top to bottom, and processing stops at the first match. Exact keys or narrowly scoped patterns are safer than broad wildcards.

Remote execution through `system.run[]` is denied by default. If a command is genuinely required, allow only the exact command form needed instead of enabling unrestricted shell execution. For example:

```text
AllowKey=system.run[/usr/bin/uptime]
DenyKey=system.run[*]
```

`UnsafeUserParameters` is disabled by default and should remain disabled unless flexible arguments genuinely require broader character handling. Custom metrics use `UserParameter=<key>,<command>`. Flexible parameters use `key[*]` and may reference item arguments as `$1` through `$9`. On Unix-like systems the command is interpreted through `/bin/sh`, and the command is terminated if the agent check timeout is exceeded. A user parameter can return up to 16 MB before preprocessing. New user parameters can be loaded without a full restart by running `zabbix_agentd -R userparameter_reload`.

Encrypted communication is controlled separately by direction. `TLSConnect` defines how active outgoing connections are made, while `TLSAccept` defines which encryption types passive incoming connections may use. Supported modes include unencrypted communication, pre-shared keys, and certificates. During migration, `TLSAccept` can temporarily permit more than one incoming mode, allowing encrypted connectivity to be tested before unencrypted access is removed. PSK and private-key files should be readable only by the account running the agent.

## Deployment and Troubleshooting

On Unix-like systems, Zabbix Agent normally runs as a daemon under a dedicated `zabbix` account; package-based systemd units explicitly define the service user. Avoid running the agent as root unless a monitored operation has a documented privilege requirement that cannot be satisfied more narrowly. On Windows, the agent runs as a service, and multiple instances are possible when each instance uses its own configuration.

Validate configuration before restarting a production agent:

```text
zabbix_agentd -T -c /etc/zabbix/zabbix_agentd.conf
```

Test an individual item locally with `-t`. This is especially useful for confirming item syntax, user parameters, filesystem permissions, and command output:

```text
zabbix_agentd -t "vfs.fs.size[/,pused]"
zabbix_agentd -t "app.health" -c /etc/zabbix/zabbix_agentd.conf
```

The `-p` option prints known items, while runtime control can temporarily increase or decrease logging without changing the configuration. For command auditing, `LogRemoteCommands=1` records remotely executed shell commands as warnings. `DebugLevel` ranges from basic operational messages to extended debugging; higher levels should be used selectively because they produce substantial output.

When passive checks fail, verify the service state, `ListenIP`, `ListenPort`, firewall path, `Server` allowlist, and TLS settings. When active checks fail, verify DNS and routing to `ServerActive`, the exact `Hostname` value, and encryption parameters. An “Unsupported item key” result can indicate an invalid key, a platform limitation, or an explicit allow/deny rule. For user parameters, execute the underlying command as the agent account, not as an administrator, because environment variables, working directories, executable paths, and file permissions can differ.
