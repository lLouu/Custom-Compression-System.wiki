# Struct.h

## Basic information
##### Location
headers/common/
##### Size
2 ko

## Content
### struct occurence_tree (typedef occurence)
Alphabetical Binary Search Tree of char occurences
#### char data
The char stocked
#### int occ
The number of occurence of data in the file
#### struct occurence_tree *right
The right member (occurence->right->data > occurence->data)
#### struct occurence_tree *left
The left member (occurence->right->data < occurence->data)

***

### struct Huffman_tree (typedef huffman)
Huffman tree node
#### int size
The size of the tree
#### char data
The char stocked, or 0 if it's not a dead end
#### Huffman_tree* zero
The path which add a 0 to the code
#### Huffman_tree* one
The path which add a 1 to the code

***

### struct node_list (typedef node_list)
A list of huffman trees sorted by size
#### huffman* node
The huffman tree stocked
#### struct node_list* next
The next node

***

### struct char_SLL (typedef char_SLL)
A string store as a Simple Linked List
#### char data
The char stocked
#### struct char_SLL* next
The next char

***

### struct dico (typedef dico)
An Aplphabetical AVL tree of a dictionary
#### char data
The char stocked
#### char_SLL* code
Its corresponding Huffman code
#### struct dico* right
The right member (dico->right->data > dico->data)
#### struct dico* left
The left member (dico->right->data < dico->data)