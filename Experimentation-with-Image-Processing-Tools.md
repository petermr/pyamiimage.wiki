## Image
For our tests we used a sample biosynthetic pathway image from our corpus. 
![Test Image](https://github.com/petermr/pyamiimage/blob/main/assets/documentation/biosynth_path_1.png)

As shown in the tests below, we often use a cropped image to better see the effects each of the tools and transformation have, and also to start from a simple test case.

## Useful transformation on images
We experimented with a few image transformations and some of them seemed to be be useful for our data extraction.

### Invert
In a grayscale image, inverting converts high pixel intensity values to low intensity values and vice versa. That means, if we feed a black on white image to the invert function, we get a white on black image as shown below. 

![Inverted Image](https://github.com/petermr/pyamiimage/blob/main/assets/documentation/biosynth_path_1_inverted.png)

Inverting is often useful as it is easier to work to high values(denoted as pixel activation) in the objects of interest in an image rather than low intensity values. 

### Thresholding
 Thresholding converts a grayscale image into a binary image. All pixel intensity values below a given threshold is set to 0 (black/off) and all pixel intensity values above a given threshold is set to 1 (white, on). This removes all the gray pixels from the image.

![Binary Image](https://github.com/petermr/pyamiimage/blob/main/assets/documentation/biosynth_path_1_binary.png)

Thresholding is often used to sharpen the image, and in images containing diagrams it is particularly useful to deal with binary pixel values.

### Skeletonize
Skeletonizing transforms the thick lines and bodies in an image to single pixel width lines or 'skeleton'
![Skeletonized Image](https://github.com/petermr/pyamiimage/blob/main/assets/documentation/biosynth_path_1_skeletonize.png)

In our use case, it turned out to be useful to have single pixel lines for arrows to generate graphs from.

### Tesseract-HOCR
Tesseract is an OCR (Optical Character Recognition) Tool that can be used to extract words from images. For extracting the location of words in an image we use HOCR output from tesseract when running in on this image:
![](https://github.com/petermr/pyamiimage/blob/main/assets/documentation/biosynth_path_1_cropped_arrows_removed.png)

The output is in html format. Each of the recognized word islands is grouped into paragraphs denoted by the tag <ocr-par> which are divided into lines using the tag <ocr-line>, and the lines are separated into words given by the tag <ocr-word>. Each of tags is associated with bounding box coordinates given by the title attribute of the span class. 

```
<html xmlns="http://www.w3.org/1999/xhtml" xmlns="http://www.w3.org/1999/xhtml" xml:lang="en" lang="en" xml:lang="en">
 <head>
  <title></title>
  <meta http-equiv="Content-Type" content="text/html;charset=utf-8" />
  <meta name="ocr-system" content="tesseract v5.0.0-alpha.20210811" />
  <meta name="ocr-capabilities" content="ocr_page ocr_carea ocr_par ocr_line ocrx_word ocrp_wconf" />
 </head>
 <body>
  <div class="ocr_page" id="page_1" title="image &quot;C:\Users\chakr\projects\pyamiimage\test\resources\biosynth_path_1_cropped_arrows_removed.png&quot;; bbox 0 0 1512 315; ppageno 0">
   <div class="ocr_carea" id="block_1_1" title="bbox 684 37 843 65">
    <p class="ocr_par" id="par_1_1" lang="eng" title="bbox 684 37 843 65" xml:lang="eng">
     <span class="ocr_line" id="line_1_1" title="bbox 684 37 843 65; baseline -0.006 -5; x_size 28; x_descenders 6; x_ascenders 7">
      <span class="ocrx_word" id="word_1_1" title="bbox 684 38 804 60; x_wconf 93">Isomerase</span>
      <span class="ocrx_word" id="word_1_2" title="bbox 812 37 843 65; x_wconf 91">(?)</span>
     </span>
    </p>
   </div>
   <div class="ocr_carea" id="block_1_2" title="bbox 333 70 1242 236">
    <p class="ocr_par" id="par_1_2" lang="eng" title="bbox 333 70 1242 236" xml:lang="eng">
     <span class="ocr_line" id="line_1_2" title="bbox 333 70 1214 102; baseline -0.006 -6; x_size 28; x_descenders 6; x_ascenders 7">
      <span class="ocrx_word" id="word_1_3" title="bbox 333 74 471 102; x_wconf 76">Isopentenyl</span>
      <span class="ocrx_word" id="word_1_4" title="bbox 479 73 623 102; x_wconf 96">diphosphate</span>
      <span class="ocrx_word" id="word_1_5" title="bbox 895 70 1060 99; x_wconf 82">Dimethylallyl</span>
      <span class="ocrx_word" id="word_1_6" title="bbox 1069 70 1214 98; x_wconf 96">diphosphate</span>
     </span>
     <span class="ocr_line" id="line_1_3" title="bbox 437 105 1163 136; baseline 0.003 -6; x_size 33; x_descenders 6; x_ascenders 6">
      <span class="ocrx_word" id="word_1_7" title="bbox 437 108 497 136; x_wconf 96">(IPP;</span>
      <span class="ocrx_word" id="word_1_8" title="bbox 506 108 545 136; x_wconf 95">Cs)</span>
      <span class="ocrx_word" id="word_1_9" title="bbox 997 105 1116 133; x_wconf 84">(DMAPP;</span>
      <span class="ocrx_word" id="word_1_10" title="bbox 1125 105 1163 132; x_wconf 96">Cs)</span>
     </span>
     <span class="ocr_line" id="line_1_4" title="bbox 1076 174 1242 202; baseline -0.006 -6; x_size 29; x_descenders 7; x_ascenders 6">
      <span class="ocrx_word" id="word_1_11" title="bbox 1076 174 1242 202; x_wconf 91">Hemiterpenes</span>
     </span>
     <span class="ocr_line" id="line_1_5" title="bbox 454 208 1218 236; baseline -0.004 -3; x_size 27; x_descenders 5; x_ascenders 7">
      <span class="ocrx_word" id="word_1_12" title="bbox 454 212 565 233; x_wconf 92">Head-tail</span>
      <span class="ocrx_word" id="word_1_13" title="bbox 573 211 730 233; x_wconf 96">condensation</span>
      <span class="ocrx_word" id="word_1_14" title="bbox 1084 208 1218 236; x_wconf 70">(Isoprenes)</span>
     </span>
    </p>
   </div>
   <div class="ocr_carea" id="block_1_3" title="bbox 568 280 732 308">
    <p class="ocr_par" id="par_1_3" lang="eng" title="bbox 568 280 732 308" xml:lang="eng">
     <span class="ocr_line" id="line_1_6" title="bbox 568 280 732 308; baseline 0 -6; x_size 28; x_descenders 6; x_ascenders 7">
      <span class="ocrx_word" id="word_1_15" title="bbox 568 281 621 303; x_wconf 96">GPP</span>
      <span class="ocrx_word" id="word_1_16" title="bbox 630 280 732 308; x_wconf 96">synthase</span>
     </span>
    </p>
   </div>
  </div>
 </body>
</html>
```

## Arrows
To deal with arrows in the image, we started out with a cropped sample image with just the arrows as shown below:
![](https://github.com/petermr/pyamiimage/blob/main/assets/documentation/biosynth_path_1_cropped_text_removed.png)

From here to applied inverting, thresholding and skeletonizing to get this image:
![](https://github.com/petermr/pyamiimage/blob/main/assets/documentation/arrow_invert_threshold_skeletonize.png)

The lines in the image are single pixel wide. Feeling this skeleton into a tool that converts skeletons to graphs. Now we have a list of nodes and edges that we can work with to detect arrows. Plotting the nodes and edges with matplotlib gives us the following network:

![](https://github.com/petermr/pyamiimage/blob/main/assets/documentation/biosynth_path_1_arrow_network_detected.png)

This image shows where it has detected nodes and edges. Each of the edges have been given a different color for distinction. Notice how turns are not considered as nodes and is simply a continuation of the edge. 

## Words
We used the cropped image with arrows removed as shown in [Tesseract-HOCR](https://github.com/petermr/pyamiimage/wiki/_new#tesseract-hocr) to generate the hocr output. Using the HOCR output we can detect boxes around individual words as shown here:
![](https://github.com/petermr/pyamiimage/blob/main/assets/documentation/biosynth_path_1_bbox_around_words.png)

## Tesseract settings
Tesseract works best with plain text. By default tesseract attempts to guess the layout of the document and process it based on that. For example, on seeing columns of text, it may assume that the texts are in a columns and process it vertically. We can change the settings in tesseract depending on our use case.

### Consider this image:
![](https://github.com/petermr/pyamiimage/blob/main/test/resources/biosynth_path_8.jpeg)
  
### Here is an example of tesseract running on default settings:
![](https://github.com/petermr/pyamiimage/blob/main/assets/documentation/biosynth_8_pretweak.svg)
  
### Here is the same image output from tesseract running on sparse text detection settings (--psm 12)
![](https://github.com/petermr/pyamiimage/blob/main/assets/documentation/biosynth_8.svg)
  
Notice how the OCR words much better in the areas surrounding the complex arrows. Tesseract is not designed to account for graphics primitives hence the arrrows can throw off tesseract's OCR in it's default settings.