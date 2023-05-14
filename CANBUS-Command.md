# CANBUS COMMANDS

The firmware communicates with other nodes in the network through specific preset commands.

## How to check an output

To control an output just send a message with the id of the node to be controlled in the data: [0, X, 1] where the first number (0) indicates the function (in this case control of an output) the second (X) the channel to check and the third (1) the status (0 = Off, 1 = On)

## Output status return

When an output changes state, the node transmits a message on the network with the node ID and as data an array of 4 bytes: [1, X, 1, 0] where the first number (1) indicates the function (in this case the status of an output) the second (X) the channel and the third (1) the status of the channel.

## Get the status of all outputs

To obtain a global state of all outputs just send the message with the node id and as data an array composed of 1 byte: [2] where this byte stands for the function [2 = global state]

The node will reply with a message composed of 7 bytes: [2, X, X, X, X, X, X] where the Xs indicate, in ascending order, the status of each channel.