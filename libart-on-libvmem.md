# port of libart to libvmem

`src/examples/libvmem/libart` contains the source code of the port of libart to libvmem. The make process creates 2 different pieces

1. `libart.so`  the shared object which contains the ported libart functions
2. `arttree`    a test program to create, dump and interactively analyze art trees

## The arttree test program

The arttree test program for the libvmem port combines commandline and interactive modes. The command line mode allows for the creation and setup on an art tree. With libvmem, this is of limited use only because of the volatile character of the pmem accesses: when an art tree has been created via command line, then it disappears as soon as the program terminates.

Therefore the arttree test program has been extended with an interactive mode and provides the capability to create and inspect art trees.

In contrast to the arttree_structures program of the libpmemobj port, the interactive arttree of the libvmem port is implemented within the libvmem framework.
The following session snippets shall provide an overview on how the interactive arttree test program can be used.

_**invocation**_

the arttree test program is invoked as follows

    [root@is2k-1 libart]# ./arttree -m i /mnt/pmfs/nvml/examples/andy/libvmem/

Option -m i means to run in interactive mode. The path argument /mnt/pmfs/nvml/examples/andy/libvmem/             defines the location where temporary files are created by libvmem.

_**help information**_

The interactive mode provides help with an overview of the command line usage and the commands available in interactive mode:

    [root@is2k-1 libart]# ./arttree -m i /mnt/pmfs/nvml/examples/andy/libvmem/
    > help
    usage: arttree -m [f|d|g] dir
        -m  mode known modes are
            f fill     create and fill art tree
            i interactive    interact with art tree
        -n insertions number of key-value pairs to insert into the tree
        -s size size of the vmem pool file [minimum: VMEM_MIN_POOL=14680064]
    
    filling an art tree is done by reading key value pairs
    from standard input.
    Both keys and values are single line only.
    arttree 0.1
    Options:
        -h, --help     display this help and exit
    The available commands are:
    fill - create and fill an art tree
    dump - dump an art tree
    help - print help text about a command
    examine - examine art tree structures
    set_output - set output file
    quit - quit arttree structure examiner
    >

For each command of the interactive mode, a more detailed help is available, too:
    > help fill
    create and fill an art tree
    Usage: fill [-n <insertions>] <input_file>
        <insertions> number of key-val pairs to fill the art tree
        <input_file> input file for key-val pairs
    > help dump
    dump all leafs of an art tree
    Usage: dump
    
    This function uses the art_iter() interface to descend
    to all leafs of the art tree
    > help examine
    examine structures of an art tree
    Usage: examine <address> <type>
        <address> address of art tree structure to examine
        <type> input file for key-val pairs
    Known types are
        art_tree
        art_node
        art_node4
        art_node16
        art_node48
        art_node256
        art_leaf
    If invoked without arguments, then the root of the art tree is dumped
    > help set_output
    set_output output redirection
    Usage: set_output [<file_name>]
        redirect subsequent output to specified file
        if file_name is not specified, then reset to standard output
    >

_**creating an art tree**_

An art tree with 300 key-value pairs provided by some input file is created with the fill command

    > fill -n 300 /root/one-million-uuids.txt
    >

_**dumping an art tree**_

The current art tree can be dumped using the dump command. The output can be redirected to some file using set_output command

    > set_output /tmp/art-tree.dump
    > dump
    >

The output file contains the contents of the leafs (i.e. the key value pairs) of the current art tree:

    [root@is2k-1 ~]# wc –l /tmp/art-tree.dump
    300 /tmp/art-tree.dump
    [root@is2k-1 ~]# head -5 /tmp/art-tree.dump
    key len 36 = [00e1134e-ffdb-4f28-ab28-26eff38996db], value len 36 = [00e1134e-ffdb-4f28-ab28-26eff38996db]
    key len 36 = [021bdc77-e013-4baf-9e2d-5764b981bf03], value len 36 = [021bdc77-e013-4baf-9e2d-5764b981bf03]
    key len 36 = [025a9296-48fa-4c3b-bb86-b7df5a2ca0a0], value len 36 = [025a9296-48fa-4c3b-bb86-b7df5a2ca0a0]
    key len 36 = [0297d219-9efc-4361-a273-ee2f06fe1211], value len 36 = [0297d219-9efc-4361-a273-ee2f06fe1211]
    key len 36 = [02c2b0c5-797c-4691-a82b-6baace1444c7], value len 36 = [02c2b0c5-797c-4691-a82b-6baace1444c7]
    key len 36 = [03785ae9-6968-4a83-9d0b-34f7b5855ee3], value len 36 = [03785ae9-6968-4a83-9d0b-34f7b5855ee3]

The wc command verifies that the dump covers all key-value pairs of the current art tree, and each line shows a single key-value pair.

Reset the output channel of the interactive arttree test program to standard output using the set_output command without argument:

    > set_output
    >

_**inspecting the nodes of the art tree**_

Detailed information about the nodes and structures in the current art tree is available using the examine command. Without arguments, examine will show the contents of the current art tree’s root object:

    > examine
    art_tree 0x7fa53e00e670 {
        size=300;
        root=0x7fa53e014e80;
    }
    >

The root object provides a handle to the root art_node of the current art tree

    > examine 0x7fa53e014e80 art_node
    art_node 0x7fa53e014e80 {
        type=art_node16;
        num_children=16;
        partial_len=0;
        partial=[];
    }
    >

The root art_node is of the art_node16 with all children in use; it does not contain a partial key. Looking at the art_node16 shows:

    > examine 0x7fa53e014e80 art_node16
    art_node16 0x7fa53e014e80 {
    art_node 0x7fa53e014e80 {
        type=art_node16;
        num_children=16;
        partial_len=0;
        partial=[];
    }
        key[0]=0;
        child[0]=0x7fa53e0147c0;
        key[1]=1;
        child[1]=0x7fa53e014640;
        key[2]=2;
        child[2]=0x7fa53e014580;
        key[3]=3;
        child[3]=0x7fa53e0144c0;
        key[4]=4;
        child[4]=0x7fa53e014880;
        key[5]=5;
        child[5]=0x7fa53e014d00;
        key[6]=6;
        child[6]=0x7fa53e014700;
        key[7]=7;
        child[7]=0x7fa53e014b80;
        key[8]=8;
        child[8]=0x7fa53e014340;
        key[9]=9;
        child[9]=0x7fa53e014dc0;
        key[10]=a;
        child[10]=0x7fa53e014ac0;
        key[11]=b;
        child[11]=0x7fa53e014940;
        key[12]=c;
        child[12]=0x7fa53e014c40;
        key[13]=d;
        child[13]=0x7fa53e014f40;
        key[14]=e;
        child[14]=0x7fa53e014400;
        key[15]=f;
        child[15]=0x7fa53e014a00;
    }
    >

The children of the art_node 16 are art_node objects; the hhild at index 10 with key ‘a’ looks like

    > examine 0x7fa53e014ac0 art_node
    art_node 0x7fa53e014ac0 {
        type=art_node16;
        num_children=14;
        partial_len=0;
        partial=[];
    }
    > examine 0x7fa53e014ac0 art_node16
    art_node16 0x7fa53e014ac0 {
    art_node 0x7fa53e014ac0 {
        type=art_node16;
        num_children=14;
        partial_len=0;
        partial=[];
    }
        key[0]=1;
        child[0]=0x7fa53e011ac0;
        key[1]=2;
        child[1]=0x7fa53e011f40;
        key[2]=3;
        child[2]=0x7fa53e0119c0;
        key[3]=4;
        child[3]=0x7fa53e00f921;
        key[4]=5;
        child[4]=0x7fa53e011440;
        key[5]=6;
        child[5]=0x7fa53e01b101;
        key[6]=7;
        child[6]=0x7fa53e011240;
        key[7]=8;
        child[7]=0x7fa53e0114c0;
        key[8]=9;
        child[8]=0x7fa53e0150e1;
        key[9]=a;
        child[9]=0x7fa53e011f00;
        key[10]=b;
        child[10]=0x7fa53e017741;
        key[11]=c;
        child[11]=0x7fa53e019f00;
        key[12]=e;
        child[12]=0x7fa53e0168e1;
        key[13]=f;
        child[13]=0x7fa53e015f81;
    }
    >

Here, the reference to the child at index 8 looks a little strange with the 1 set in the lowest bit of the address: this indicates that this address points to a leaf – which can be accessed when the lowest bit is cleared:

    > examine 0x7fa53e0150e0 art_leaf
    art_leaf 0x7fa53e0150e0 {
        key_len=36;
        key=[a9f14237-f1f8-4dd5-92a5-51778452a982];
        val_len=36;
        value=[a9f14237-f1f8-4dd5-92a5-51778452a982];
    }
    >

