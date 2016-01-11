# port of libart to libpmemobj

`src/examples/libpmemobj/libart` contains the source code of the port of libart to libpmemobj.
The make process creates 3 different pieces

1. `libart.so` the shared object which contains the ported libart functions
2. `arttree`   a test program to create and dump art trees
3. `arttree_structures`   a test program to analyze an art tree stored in a pmem file

## libart.so

The compilation of the ported libart creates a shared library libart.so. This can be linked to applications which want to use persistent memory based art trees. The arttree test program is such an application.

## The arttree Test Program

The libpmemobj based port libart is complemented with a test program arttree. This program allows to create an art tree in pmem with almost arbitrary key-value pairs. Almost arbitrary here means that both keys and values must be single-line strings of arbitrary length.

For test purposes we had been using a series of UUID's, where each UUID has a length of 36 bytes stored in a file one-million-uuids.txt below). The arttree program supports three modes of operation via command line option “-m”

    [root@is2k-1 libart]# ./arttree -?
    ./arttree: invalid option -- '?'
    usage: ./arttree -m [f|d|g] file
    -m    mode known modes are
          f     fill create and fill art tree
          d     dump dump art tree
          g     graph dump art tree as a graphviz dot graph
    filling an art tree is done by reading key value pairs
    from standard input.
    Both keys and values are single line only.

To create and fill an new art tree with 100 key-value pairs, we use the following command:

    [root@is2k-1 libart]# ./arttree -m f -n 100 \
              /mnt/pmfs/nvml/examples/andy/arttree.test < \
              $HOME/one-million-uuids.txt

arttree supports two versions to dump the contents of an art tree: an ascii version which shows the key-value pairs stored in the leafs of the art tree and a output of the complete tree structure in for post-processing via the dot program of the graphviz package. The latter graphic dump mode is invoked as follows

    [root@is2k-1 libart]# ./arttree -m g \
               /mnt/pmfs/nvml/examples/andy/arttree.test > graph.out

The implementation of the arttree test program of course is using libart.so but also uses the libpmemobj API directly. We mention this because for debugging purposes, another program has been developed which neither uses libart.so nor the libpmemobj: the arttree_structures analyzer, which is described below.

## The arttree_structures Analyzer

One problem when using libpmemobj is debugging. Currently gdb does not support access to data stored in persistent memory. The reason for this is the special character of the memory mapped files via ext4+dax: the dax part in the ext4 filesystem is designed such that it bypasses the kernel page cache and provides direct access to the underlying hardware (i.e. the persistent memory). The virtual addresses associated with memory mapped files on an ext4+dax filesystem therefore do not have any page mappings associated with them and hence dereferencing such addresses does not work in gdb. Note that this is completely independent on whether a memory mapped file on a ext4+dax filesystem is used indirectly via libpmemobj (or similar) or directly via the mmap() related system calls.

Therefore a tool has been added to the libart port to allow inspection of the objects stored in pmem file: arttree_structures. In contrast to the arttree test program, arttree_structures had been implemented without any reference to libpmemobj API or any other nvml related library. It only uses standard C systemcalls like open(), close() or mmap() to access the persistent memory file.

_**locate the root object**_

In order to use arttree_structures, the location of the PMEM root object must be known. The pmempool utility from the nvml libraries can be used for this purpose:

    [root@is2k-1 libart]# /root/nvml-0.4-rc1/src/tools/pmempool/pmempool \
               info -o /mnt/pmfs/nvml/examples/andy/arttree.test
    POOL Header:
    Signature : PMEMOBJ
    Major : 1
       [most output deleted]
    Heap size : 5099520
    Checksum : 0xd48c94c7 [OK]
    Root object:
    Offset : 0x00000000003e3380
    Size : 24

0x3e3380 is the offset of the root object.

_**commands provided**_

arttree_structures can be run in an interactive mode, accepting commands as shown

    [root@is2k-1]# ./arttree_structures /mnt/pmfs/nvml/examples/andy/arttree.test
    > help
    usage: examine_arttree [--help] <pmem file> <command> [<args>]
    examine_arttree 0.1
    Options:
      -h, --help display this help and exit
    The available commands are:
    art_structures - print information about ART structures
    info - print information and statistics about a art tree pool
    examine - examine data structures from an ART tree
    search - search for a key in the ART tree
    set_root - define offset of root of art tree
    help - print help text about a command
    quit - quit arttree structure examiner
    >

_**examine individual structures**_

examine can be used to look at individual objects in the pmem object file; the following shows how to dig from the root object down into the art tree nodes:

    [root@is2k-1]# ./arttree_structures /mnt/pmfs/nvml/examples/andy/arttree.test
    > examine 0x00000000003e3380 art_tree_root
    at offset 0x3e3380, struct art_tree_root {
        size 100
        art_node_u { PMEMoid pool_uuid_lo c50052bc940893a5 off 0x3a4f80 = 3821440 }
    };
    > examine 0x3a4f80 art_node_u
    at offset 0x3a4f80, art_node_u {
        type 1 [art_node16]
        tag 0
        art_node16 oid { PMEMoid pool_uuid_lo c50052bc940893a5 off 0x3a5000 = 3821568 }
    };
    > examine 0x3a5000 art_node16
    at offset 0x3a5000, art_node16 {
    at offset 0x7f7e8f68b000, art_node {
        num_children 16
        partial_len 0
        partial [
        ]
    };
    keys [0 1 2 3 4 5 6 7 8 9 a b c d e f ]
    nodes [
        art_node_u oid { PMEMoid pool_uuid_lo c50052bc940893a5 off 0x3afc80 = 3865728 }
        art_node_u oid { PMEMoid pool_uuid_lo c50052bc940893a5 off 0x3a7b80 = 3832704 }
        art_node_u oid { PMEMoid pool_uuid_lo c50052bc940893a5 off 0x3a4400 = 3818496 }
        art_node_u oid { PMEMoid pool_uuid_lo c50052bc940893a5 off 0x3ab380 = 3847040 }
        art_node_u oid { PMEMoid pool_uuid_lo c50052bc940893a5 off 0x3af980 = 3864960 }
        art_node_u oid { PMEMoid pool_uuid_lo c50052bc940893a5 off 0x3ac600 = 3851776 }
        art_node_u oid { PMEMoid pool_uuid_lo c50052bc940893a5 off 0x3b1280 = 3871360 }
        art_node_u oid { PMEMoid pool_uuid_lo c50052bc940893a5 off 0x3ada00 = 3856896 }
        art_node_u oid { PMEMoid pool_uuid_lo c50052bc940893a5 off 0x3b1500 = 3872000 }
        art_node_u oid { PMEMoid pool_uuid_lo c50052bc940893a5 off 0x3a8c00 = 3836928 }
        art_node_u oid { PMEMoid pool_uuid_lo c50052bc940893a5 off 0x3aec80 = 3861632 }
        art_node_u oid { PMEMoid pool_uuid_lo c50052bc940893a5 off 0x3af480 = 3863680 }
        art_node_u oid { PMEMoid pool_uuid_lo c50052bc940893a5 off 0x3acd00 = 3853568 }
        art_node_u oid { PMEMoid pool_uuid_lo c50052bc940893a5 off 0x3a4a80 = 3820160 }
        art_node_u oid { PMEMoid pool_uuid_lo c50052bc940893a5 off 0x3aae00 = 3845632 }
        art_node_u oid { PMEMoid pool_uuid_lo c50052bc940893a5 off 0x3aef80 = 3862400 }
    ]
    };
    > examine 0x3a7b80 art_node_u
    at offset 0x3a7b80, art_node_u {
        type 0 [art_node4]
        tag 0
        art_node4 oid { PMEMoid pool_uuid_lo c50052bc940893a5 off 0x3a7c00 = 3832832 }
    };
    > examine 0x3a7c00 art_node4
    at offset 0x3a7c00, art_node4 {
    at offset 0x7f7e8ef3dc00, art_node {
        num_children 4
        partial_len 0
        partial [
        ]
    };
    keys [3 4 7 d ]
    nodes [
        art_node_u oid { PMEMoid pool_uuid_lo c50052bc940893a5 off 0x3ac000 = 3850240 }
        art_node_u oid { PMEMoid pool_uuid_lo c50052bc940893a5 off 0x3a7d00 = 3833088 }
        art_node_u oid { PMEMoid pool_uuid_lo c50052bc940893a5 off 0x3a7b00 = 3832576 }
        art_node_u oid { PMEMoid pool_uuid_lo c50052bc940893a5 off 0x3a6180 = 3826048 }
    ]
    };
    > examine 0x3a7d00 art_node_u
    at offset 0x3a7d00, art_node_u {
        type 4 [art_leaf]
        tag 0
        art_leaf oid { PMEMoid pool_uuid_lo c50052bc940893a5 off 0x3a7d80 = 3833216 }
    };
    > examine 0x3a7d80 art_leaf
    at offset 0x3a7d80, art_leaf {
        var_string key oid { PMEMoid pool_uuid_lo c50052bc940893a5 off 0x3a7e00 = 3833344 }
        var_string value oid { PMEMoid pool_uuid_lo c50052bc940893a5 off 0x3a7e80 = 3833472 }
    };
    > examine 0x3a7e00 var_string
    at offset 0x3a7e00, var_string {
        len 37 s [14300f5f-5684-43b4-816e-27f3f19e2328]
    };

_**search for a key**_

search can be used perform a lookup in the art tree for a specific key as shown below. Note that for this purpose, the location of the root object must explicitely be defined using the set_root command.

    > set_root 0x3e3380
    > search 14300f5f-5684-43b4-816e-27f3f19e2328
    art_tree_root at off 0x3e3380
    at offset 0x3e3380, art_tree_root {
        size 100
        art_node_u { PMEMoid pool_uuid_lo c50052bc940893a5 off 0x3a4f80 = 3821440 }
    };
    art_node_u at off 0x3a4f80
    art_node16 at off 0x3a5000
    [art_node16] children 16 search key 1 [0 1 ]
    art_node_u at off 0x3a7b80
    art_node4 at off 0x3a7c00
    [art_node4] children 4 search key 4 [3 4 ]
    art_node_u at off 0x3a7d00
    art_leaf at off 0x3a7d80
    var_string at off 0x3a7e00
    var_string at off 0x3a7e80
    key [14300f5f-5684-43b4-816e-27f3f19e2328] found, value [27cefae2-786a-4382-88f8-1c4615f8d833]

