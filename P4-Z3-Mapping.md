# The P4 Spec Grammar
https://p4.org/p4-spec/docs/P4-16-v1.1.0-spec.html#sec-grammar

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

## Table Type Declarations
Each table defines a match-action pair, with the match being an arbitrary key structure. This requires the definition of a custom datatype per table.
For example, an IP table may match on source and destination IP address:
```
@name("ingress.ipv4_fib") table ipv4_fib_0 {
        key = {
            hdr.ipv4.srcAddr         : exact @name("hdr.ipv4.srcAddr") ;
            hdr.ipv4.dstAddr         : exact @name("hdr.ipv4.dstAddr") ;
       }
} 
```
which will result in the following top level Z3 declaration:

```
ma_ipv4_fib_0 = Datatype('ma_ipv4_fib_0')
ma_ipv4_fib_0.declare('mk_ma_ipv4_fib_0',
                      ('key_0', BitVecSort(32)),
                      ('key_1', BitVecSort(32)),
                      ('action', IntSort()))
ma_ipv4_fib_0 = ma_ipv4_fib_0.create()
```
The specific width of each key has to be inferred from the compiler or header declarations. Actions are considered to be enums and are thus defined as integer type (TBD add reference to the control pipeline behavior).

### Match-Action Entries
Each table typically allows the insertion of match-action entries by the control plane. This requires the definition of a new input constant:
```
ipv4_fib_0_m = Const('ipv4_fib_0_m', ma_ipv4_fib_0)
```

# The Control Pipeline

Z3Py allows the definition of macros in Python, which simplifies the translation of P4 programs to Z3.
A P4 control pipeline can be transposed almost identically to z3py. For example, a program in form of:
```
control ingress(inout Headers h, inout Meta m, inout standard_metadata_t sm) {

    @name(".NoAction") action NoAction_0() {
        ...
    }
    @name("ingress.c.a") action c_a_0() {
        ...
    }
    bit<32> key_0;
    @name("ingress.c.t") table c_t {
        ...
    }
    apply {
        ...
    }
}
```
can be expressed as 
```
def ingress():

    def c_a_0():
        ''' Action '''
        ...

    def NoAction_0():
        ''' Action '''
        ...

    key_0 = BitVec('key_0', 32)

    def c_t():
        ''' Table '''
        ...

    def apply():
        ''' Apply Pipeline '''
        ...

    return apply()

```

Each function in the Python program must return a boolean Z3 expression. All expressions are conjugated and returned to the main program. The translation roughly follows the schema of the [P4 control grammar](https://p4.org/p4-spec/docs/P4-16-v1.1.0-spec.html#sec-control).

## assignmentOrMethodCallStatements

The z3py version of a P4 program is constructed as a nested list of function calls. In P4, each assignmentOrMethodCallStatement has the possibility of modifying a header or output value. Each modification affects subsequent operations and must be propagated through all subexpressions. For example, a table may have two different types of actions:
```
action c_a_0() {
    hdr.ipv4.srcAddr = hdr.ipv4.dstAddr;
}
action c_b_0() {
    hdr.ipv4.dstAddr = hdr.ipv4.srcAddr;
}
```
These actions are mutually exclusive and could affect the control flow in different ways. z3py takes this into consideration by introducing the step call:
```
func_chain = apply() # this is the P4 control apply()
 # traverse all function calls and build the expression tree
return step(func_chain, assigns=[], rets=[p4_return])
```
defined as 
```
def step(func_chain, rets, assigns):
    if func_chain:
        rets = list(rets)  # do not propagate the list per step
        next_fun = func_chain[0]
        func_chain = func_chain[1:]
        assigns.append(next_fun(func_chain, rets))
    else:
        assigns.append(True)
    return And(assigns)
```
For every assignmentOrMethodCallStatement or table in the apply body, a function is appended to the function list. The completed version is then traversed using `step()`. steps pops the first function in the list and executes the next procedure. The returned expressions are collected and conjugated.`rets` is a list of modified variables, which are propagated through the subsequent functions.


## Variable and Constant Declaration
Any variables and constants declared in the control function are translated in place. Variables such as 
```
bit<32> key_0;
```
are converted to
```
key_0 = BitVec('key_0', 32)
```
Constants are also directly translated. For example,
```
bit<32> key_0 = 32w0
```
to
```
key_0 = BitVecVal(0, 32)
```

## Instantiation

## Assignments
Control pipelines contain two different types of variable modifications and assignments. They may either modify a locally declared variable or a value that affects future processing state or the output header. In terms of program output, only the latter assignments are relevant to the first-order-logic flow. However, local assignments may indirectly affect control flow and variable output.

### Assignments to output variables


### Assignments to local variables

## Action Declaration
In z3py, each action has two basic arguments and returns a step call. The two arguments are the list of follow-up functions, and the list of variable modification. Each action declaration declares a list of assignments, which are passed to the step function. An example:

```
@name("ingress.c.a") action c_a_0() {
    hdr.ipv4.srcAddr = hdr.ipv4.dstAddr;
}
```
is translated to:
```
    def c_a_0(func_chain, rets):
        ''' This is an action '''
        # this is the list of assignments in this function
        assigns = []

        # this is one assignment block
        new_ret = len(rets)
        prev_ret = new_ret - 1
        rets.append(Const("ret_%d" % new_ret, p4_output))
        update = p4_output.mk_output(hdr.mk_hdr(
            hdr.dstAddr(p4_output.hdr(rets[prev_ret])),
            hdr.dstAddr(p4_output.hdr(rets[prev_ret]))),
            p4_output.egress_spec(rets[prev_ret]))
        assigns.append(rets[new_ret] == update)

        # pass the list of assignments into the step chain
        return step(func_chain, rets, assigns)
```

## Table Declaration


 
## Arithmetic
P4 control pipelines may perform arithmetic and declare constants. Conveniently, z3py allows conventional arithmetic on bitvectors and no conversion is necessary. The addition of two headers in P4:
```
h.h.a + h.h.a;
```
will look like this
```
hdr.a(h) + hdr.a(h)
```
in z3py. 
