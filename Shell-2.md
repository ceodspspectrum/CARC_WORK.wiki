Read and Write Variable using shell

`#!/bin/sh
echo "What is your name?"
read PERSON
echo "Hello, $PERSON"`

**Defining Variables**
'variable_name=variable_value
echo $variable_name`

**Read-only Variables**
For variables whose value can't be modified
NAME="Manis"
readonly NAME
NAME="Bhatarai"