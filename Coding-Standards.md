Formatting on this page has yet to be done (JT 5/2018)
------         
----------        

Here lies rules and pointers about what your code should look like when it resides in this repo!

This doc is meant to be a place where lab members can go to ensure they understand and are following good coding practices. The document, and repo in general, was created in hopes of standardizing and heightening the quality of lab code

## Table of Contents

## Functions
        What is a function?
        Naming
        Required Documentation
        Recommended practices

## Functions

>[happyLab] = write_good_code(you)

## What is a function?

A function operates on input arguments to produce     
       1. A desired effect on underlying file system or data, and/or     
       2. Output arguments

Thus a function.m file should contain one and only one function (sub-functions only when specific to the code above), and from the name and header documentation it should be easy to tell the purpose and idea of the function.

## Naming your functions
#### Rules         
     1. Use snake_case to name your functions.
     2. Function names should generally be of form action_adj_noun.m

#### Good examples:

    - find_lfp_events.m
    - get_head_direction.m

## Required documentation

In each function, immediately below your ONE function declaration should be a thorough comment describing the function purpose, inputs, and outputs.
#### Format

    Repeat the function header. This way, when someone calls help your_function_name the function header is regurgitated with the rest of the header doc.
    PURPOSE: One sentence describing function purpose concisely.
    INPUT: Describe function inputs - their shape, purpose, and maybe a good default or suggestion.
    OUTPUT: Describe function outputs - their shape and purpose.
    Initials, creation date
    "Colgin Lab" at the very bottom
    "EDIT - " followed by initials and edit date for subsequent edits

#### Example

>% function evInds = find_lfp_events(eegData, eegSf, pkThresh, edgeThresh, minDur)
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

Recommended Practices
Spacing between loops, if-else sections, etc

Use a lot of space. That way the code is easier to read.
Comments

    Use %% comments to delimit different "sections" of your function. E.g., parsing inputs vs. generating outputs. Separate into as many "sections" as you need, but only as you need to separate.
    A summative, concise comment is recommended before blocks of code and in-line with confusing code.
    When in doubt, comment.

Structure arrays

As your number of input and output parameters to your function grow, consider consolidating these into structure arrays, Matlab objects that allow you to associate field-value pairs within a single object.
DO

Follow above recommendations, comment and clean your code, and be proud of your code. A good question to ask yourself - would you be proud to distribute this code with any papers you (or others) publish?
DO NOT

Start functions with clear all; close all; etc or read in raw data from hard-coded directories.