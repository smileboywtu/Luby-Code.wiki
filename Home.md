Luby Transform Fountain Code 
============================

This project is a way to get the Luby Transform Code work. you can easy to apply this algorithm 
in your project or work, but it does not means the encoding and decoding process is easy to 
understand and keep in mind. There comes the wiki, here i will give a brief understanding of this
algorithm existing in the code implementation. If you do not know clearly how this algorithm 
generally work, you may need to refer to paper. Here I just come to the main idea.

Encoding Process
================

``` 
   1. open the transform file and save it in a byte buffer.

   2. split the source bytes into K equal length blocks, if 
      without enough bytes, fill b'0' at end.

   3. each time get a random degree from CDF array, d , and 
      then select d blocks randomly.

   4. make ^ operate within the d blocks and send the seed 
      number of d, block size, total file size out.

   5. loop step 3 and 4 until the decoder decode the source
      file out.
```

The encoder's work flow is nothing special and easy to understand, there should be something
you should get it out: how to calculate the CDF array? you may refer to the paper for details.


Decoding Process
================

The decoding process may not easy as the the encoding process to understand. The confusing part
is the several data structure use in decoding process, which really confuse people.

```
   1. waiting until the package which just contain one source block, if not, 
      just save the package information and continue waiting.

   2. try to eliminate the source graph with certain source block:
      1) if all the source block can be decode, exist
      2) if without enough source package, just receive, use the source 
         block do ^ operation with the coming and existing data package, 
         remove the check between source package and source block.
```

this usually is not enough to make the decode process clear. I will just use the actual data structure
in the python implementation to get you out of the confusion.

```
    eliminated: {}
    checks: {}
     

    

```


