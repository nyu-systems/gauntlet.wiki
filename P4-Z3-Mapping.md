# The P4 Spec

# Global Declarations
## Headers
For each header declaration in the source P4 program, the compiler must emit a global Z3 datatype. The datatype is a union of bitvectors, which corresponds to size of the individual header fields. For example, the standard ethernet and ip header combination: 
```
header ethernet_t {
    bit<48> dstAddr;
    bit<48> srcAddr;
    bit<16> etherType;
}
header ipv4_t {
    bit<4>  version;
    bit<4>  ihl;
    bit<8>  diffserv;
    bit<16> totalLen;
    bit<16> identification;
    bit<3>  flags;
    bit<13> fragOffset;
    bit<8>  ttl;
    bit<8>  protocol;
    bit<16> hdrChecksum;
    bit<32> srcAddr;
    bit<32> dstAddr;
}
```
is transformed into:

```ethernet_t = Datatype('ethernet_t')
ethernet_t.declare('mk_ethernet_t',
                   ('dstAddr', BitVecSort(48)),
                   ('srcAddr', BitVecSort(48)),
                   ('etherType', BitVecSort(16)))
ethernet_t = ethernet_t.create()

ipv4_t = Datatype('ipv4_t')
ipv4_t.declare('mk_ipv4_t',
               ('version', BitVecSort(4)), ('ihl', BitVecSort(4)),
               ('diffserv', BitVecSort(8)), ('totalLen', BitVecSort(16)),
               ('identification', BitVecSort(16)), ('flags', BitVecSort(3)),
               ('fragOffset', BitVecSort(13)), ('ttl', BitVecSort(8)),
               ('protocol', BitVecSort(8)), ('hdrChecksum', BitVecSort(16)),
               ('srcAddr', BitVecSort(32)), ('dstAddr', BitVecSort(32)))
ipv4_t = ipv4_t.create()

```

Per defined header, z3py must declare a global input constant and boolean that indicates if the header is valid: 
```
ethernet = Const('ethernet', ethernet_t)
ethernet_valid = Const('ethernet_valid', BoolSort())
ipv4 = Const('ipv4', ipv4_t)
ipv4_valid = Const('ipv4_valid', BoolSort())
```
## P4 Program Outputs
Each P4 program has the capability to modify header- and metadata. This is expressed as a return datatype, which contains all the possible variables that can be modified in the course of a control run.
Example:
```
p4_output = Datatype('p4_output')
p4_output.declare('mk_output',
                  ('ethernet_t', ethernet_t), ('ipv4_t', ipv4_t),
                  ('ingress_metadata_t', ingress_metadata_t),
                  ('egress_spec', BitVecSort(9)))
p4_output = p4_output.create()
```
This datatype describes the emitted packet, the explicit metadata, and the implicit metadata.

## Model Metadata

### Intrinsic Metadata
[TBD]
Per backend model, P4 defines different types of metadata information. For example, the V1model defines metadata as:
```
struct standard_metadata_t {
    bit<9>  ingress_port;
    bit<9>  egress_spec;
    bit<9>  egress_port;
    bit<32> clone_spec;
    bit<32> instance_type;
    ...
    bit<32> packet_length;
    ...
}
```
As these values may influence forwarding behavior, they have to be considered in the model. [TBD] Decide which fields are really relevant for model checking. 
Currently, only `ingress_port` and `egress_spec` are defined for z3py programs. 
```
ingress_port = BitVec("ingress_port", 16)
```

### Custom Metadata
Users may add their own metadata in the form of a P4 metadata type:
```
struct ingress_metadata_t {
    bit<12> vrf;
    bit<16> bd;
    bit<16> nexthop_index;
}
```
In z3py, this is simply converted into another datatype declaration:
```
ingress_metadata_t = Datatype('ingress_metadata_t')
ingress_metadata_t.declare('mk_ingress_metadata_t',
                           ('vrf', BitVecSort(12)), ('bd', BitVecSort(16)),
                           ('nexthop_index', BitVecSort(16)))
ingress_metadata_t = ingress_metadata_t.create()
```


# The Control Pipeline

## Actions
## Tables