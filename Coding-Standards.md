# Welcome to the Colgin Lab Coding Standards Doc

Here lie rules and pointers about what your code should look like when it resides in this repo!

This doc is meant to be a place where lab members can go to ensure they understand and are following good coding practices. The document, and repo in general, was created in hopes of standardizing and heightening the quality of lab code

# Table of Contents

[//]: # (This is a comment in Markdown.)
[//]: # (The following links go to user-content-sectionlinkname because that is how the Markdown)
[//]: # (   translates inline html names I guess. Need to look a little more into this.)


* [Functions](#user-content-f)
  * [What is a function?](#user-content-f-wiaf)
  * [Naming](#user-content-f-n)
  * [Required Documentation](#user-content-f-rd)
  * [Recommended practices](#user-content-f-rp)

<a name="f"></a>
# Functions

`[happyLab] = write_good_code(you)`


<a name="f-wiaf"></a>
## What is a function?

A function operates on input arguments to produce 
 1. a desired effect on underlying file system or data, and/or 
 2. output arguments to be subsequently used/manipulated, and/or
 3. graphs!

Thus a function.m file should contain one and only one function, and from the name and header documentation it should be easy to tell the purpose and idea of the function. [Avoid sub-functions when possible with MATLAB code]. 

<a name="f-n"></a>
## Naming your functions

### Rules
1. Use **snake\_case** to name your functions.
2. Function names should generally be of int the form projectName\_action\_adj\_noun.m

### Good examples: 
* gammaProj\_find\_lfp\_events.m
* corrProj\_get\_head\_direction.m

<a name="f-rd"></a>
## Required documentation

In each function, immediately below your ONE function declaration should be a thorough comment describing the function purpose, inputs, and outputs.

### Format
1. Repeat the function header. This way, when someone calls `help your_function_name` the function header is regurgitated with the rest of the header doc.
2. PURPOSE: One sentence describing function purpose concisely.
3. INPUT: Describe function inputs - their _shape_, _purpose_, and maybe a good default or suggestion.
4. OUTPUT: Describe function outputs - their _shape_ and _purpose_. 
5. Initials, creation date
6. "Colgin Lab" at the very bottom
7.  "EDIT - " followed by initials and edit date for subsequent edits


### Example
```matlab
% function evInds = find_lfp_events(eegData, eegSf, pkThresh, edgeThresh, minDur)
%
% PURPOSE: 
%  To get the edge indices for oscillatory events that meet the criteria specified. 
%
% INPUT: 
%      eegData = eeg time series (filtered in range of interest)
%        eegSf = eeg sampling frequency (in Hz)
%     pkThresh = event peak detection threshold in standard deviations (suggestion: 2)
%   edgeThresh = event edge detection threshold in standard deviations (suggestion: 1)
%       minDur = minimum duration for an event in seconds; suggestion = 3 x average cycle length
%                 For Slow Gamma (25 - 50 Hz)
%                          Average frequency = 40 Hz
%                     Average cycle duration = 25 ms
%                       Three cycle duration = 75 ms 
%                           suggested minDur = 0.075
%
%                 For Fast Gamma (65 - 100 Hz)
%                          Average frequency = 80 Hz
%                     Average cycle duration = 12.5 ms
%                       Three cycle duration = 37.5 ms 
%                           suggested minDur = 0.0375
%
%
% OUTPUT: 
%      evInds = n x 2 matrix containing the indices for the edges of each event detected
%               evInds(:,1) = start indices
%               evInds(:,2) = end indices
% 
%
% JBT 11/2016
% Colgin Lab
%
% EDIT - CDR 04/2018
```

<a name="f-rp"></a>
##  Recommended Practices

### Spacing between loops, if-else sections, etc
Use a lot of space. That way the code is easier to read.

### Comments

1. Use %% comments to delimit different "sections" of your function. E.g., parsing inputs vs. generating outputs. Separate into as many "sections" as you need, but only as you need to separate.
2. A summative, concise comment is recommended before blocks of code and in-line with confusing code.
3. When in doubt, comment.

### Structure arrays
As your number of input and output parameters to your function grow, consider consolidating these into _structure arrays_, Matlab objects that allow you to associate field-value pairs within a single object.

### DO
Follow above recommendations, comment and clean your code, and be proud of your code. A good question to ask yourself - would you be proud to distribute this code with any papers you (or others) publish?

### DO NOT
Start functions with `clear all; close all; etc` or read in raw data from hard-coded directories.


