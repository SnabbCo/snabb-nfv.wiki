# Zones

Snabb NFV introduces a new Neutron network type: `zone`.

Zones are like VLANs but more abstract. Whereas a `type:vlan` network corresponds directly with a Layer-2 network segment, a `type:zone` network can be realized in an operator-specific way. Zones thus provide a framework for operators to connect virtual machines to networks that are not traditionally supported by Neutron.

Zone networks are defined using the familiar Neutron API:

```
neutron net-create --provider:network_type=zone \
                   --provider:segmentation-id=<zone-number>
```

The actual implementation of Zones for a specific operator's network is determined by an ML2 mechanism driver. Snabb NFV includes one such driver: `piesss`.

## Zones mapped to PIESSS networks

# L2TPv3 Softwire

# Bandwidth reservation

## Scheduling Neutron ports to physical ports
## Oversubscribed
