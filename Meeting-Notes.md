# Meeting with Gonzales - 23/02/2017

best face recognition: Biologojes? Jones? Biolojones? - i dont know how to spell this
uses ada boost algorithm

Take pretrained model from image net 
It will learn the filters 
Generates sparse vectors 
take out conv layers and then train those specifically for our thing 

Goal : most sparse feature vector 
Learning doesn't matter, extracting good features does 

Extract individual sub images (e.g. eyes, nose, mouth)
all have to be the same size (for pixel data at least)

Sift 
Bag of visual words 
Fisher vector
Use skimage

use Pixelwise normalization: Add all images up / Divide by number of images 

Rgb to bw / just duplicate image on all channels