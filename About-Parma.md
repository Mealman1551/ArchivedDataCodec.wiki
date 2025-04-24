# Introduction to Parma

If you've seen the variables `parma_compress` and `parma_decompress` in the Python source code, you might be wondering: what is Parma, and how does (or did) it work?

## What is Parma?

Parma stands for "Parameter Movement Algorithm". It was the first compression algorithm I designed for ADC Archiver. However, it was never actually used because it corrupted files.

## How did Parma work?

Parma attempted to "cut" binary data from archived files and "paste" it into a .txt file. The idea was to remove parameter values and store the data as Unicode, aiming for a unique compression method.

## What went wrong?

Parma never made its way into any public version of ADC Archiver because it caused file corruption and didn't function properly.

## Why is it still in the code?

The variable name remains for historical reasons. I like being reminded of the good times when I was experimenting with creating my own compression algorithm