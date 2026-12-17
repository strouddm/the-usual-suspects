# proposal notes:

## *Is this a continuous metric variable? We need a continuous ?*

It's not so we'll will use KSSLR6MAX as the Y variable (continuous 0 to 24). Let's verify this is ok.

## *Make sure you're using a single time snapshot or factoring out time*

We will use 2024 data:  
https://www.samhsa.gov/data/system/files/media-puf-file/nsduh-2024-ds0001-info-codebook_v1.pdf

## *This is unbalanced — what will you do to adjust? Is it an issue?*

Yes, the sample is unbalanced (~2k Veterans vs. 46k non-Veterans).  It's not a fundamental problem since OLS doesn't require balance groups.  However, Veteran's as a group are generally demographically unique (older, male, etc) that could confound the comparison.  We address this with the demographic controls. 

