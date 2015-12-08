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
you should get it out. how to calculate the CDF array, you may refer to the paper for details.


Decoding Process
================


