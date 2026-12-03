(explanation_overview)=

# Server and client charms

We provide two Chrony charms to implement the NTP protocol in your
infrastructure: one charm covers the server side, the other the client
side. Deployed together, they let you run your own NTP infrastructure,
with your own servers feeding time to your machines.

## Chrony server charm

This is a machine charm hosting the server side. Chrony is the workload
and implements the NTP server side of the protocol.

You can add multiple units if you would like multiple NTP servers for
high availability (HA). Keep in mind that each unit is an independent
server. The charm sets up no clustering or load balancing, so clients
should use several of the units as time sources to get the benefit.

The charm also supports Network Time Security (NTS) on top of plain
NTP. Integrate it to a `tls-certificates` provider and set the
`server-name` option, and the charm will request a wildcard certificate
so that every unit can announce itself individually. See
[How to enable NTS](../how-to/enable-nts.md).

For the technical details, see
[Chrony charm architecture](../reference/operator-charm-architecture.md).

## Chrony client charm

This is a machine subordinate charm implementing the client side of the
NTP protocol. You can deploy this and integrate with another machine
charm to automatically set up the time according to your NTP server.
The relation goes over the `juju-info` interface, so any principal
machine charm will do.

The chrony-client supports adding multiple NTP sources via the
`sources` configuration option if HA support is desired (see
[Config time sources](../how-to/setup-time-sources.md)). Note that
only one chrony-client charm may manage a machine. If you integrate a
second chrony-client application to the same machine (this needs a
separate application name, for example `juju deploy chrony-client
chrony-client-two`), the unit goes into a blocked state with a conflict
message.

For the technical details, see
[Chrony client charm architecture](../reference/client-operator-charm-architecture.md).

## Shared characteristics

Both charms bundle the `chrony_exporter` Prometheus exporter, so both
give you relevant metrics (such as most recent measured offset, clock
frequency drift estimates in PPM and so on). The exporter listens on
localhost and the Grafana Agent scrapes it through the `cos_agent`
relation. Both charms also ship matching Grafana dashboards and alert
rules. See [How to integrate with COS](../how-to/integrate-with-cos.md)
for the setup.
