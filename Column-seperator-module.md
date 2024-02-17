Purpose of Column seperator module is to create a list of Column objects based on the table image

## ColumnsSeparator
1. Class receives a table image, that was previously extracted
2. Image is processed:
   1. Table image is transformed into the binary image
   2. Using [ImageRotator](https://github.com/AdrianC2000/InvoiceScannerApp/wiki/Column-seperator-module/_edit#imagerotator) class binary image skew angle is calculated and fixed
3. Using [ContoursDefiner](https://github.com/AdrianC2000/InvoiceScannerApp/wiki/Column-seperator-module/_edit#contourdefiner) class:
   1. Table's contours are calculated
   2. Table's contours positions are recalculated - single line position is calculated based on the mean coordinates values, so the contours are even and straight
5. Then list of Column objects is prepared and returned:
   1. Column -> list of Position objects (cells in single column)
   2. Position -> starting_x, starting_y, ending_x, ending_y

### Example with images
1. Table image

![2 Extracted table](https://github.com/AdrianC2000/InvoiceScannerApp/assets/56027544/bd2b9808-59ae-4298-b44a-e0d39887e6a5)

2. Binary image and skew fixed

![3 Binary table](https://github.com/AdrianC2000/InvoiceScannerApp/assets/56027544/7ead2813-f011-4a3a-99cc-9289dff7d45d)

3. Original table's contours

![4 Original contours](https://github.com/AdrianC2000/InvoiceScannerApp/assets/56027544/6f9e3be5-860e-45bc-9f9f-c0d3edab1f7c)

4. Fixed table's contours

![5 Fixed contours](https://github.com/AdrianC2000/InvoiceScannerApp/assets/56027544/afd939e4-2e13-4133-ab8a-7b3b7d1f6a91)

5. Extracted list of columns on the image

![6 Table with bounding boxes](https://github.com/AdrianC2000/InvoiceScannerApp/assets/56027544/ec4d402c-809a-41c4-96f8-faab5e30e2e9)

## ImageRotator 
Image rotator receives a table image and fix its skew angle - often scanned invoice are not scanned perfectly straight, so this class fixes this. 
The procedure is as follows:
1. Separate horizontal lines of the table using ContourDefiner 
2. Getting first horizontal lines (so the line above the header row)
3. Calculating first and last points that creates that line (so most left and right points x and y coordinates)
4. Calculating the angle based on those two points and rotating the whole table by that angle

### Example with image

![image](https://github.com/AdrianC2000/InvoiceScannerApp/assets/56027544/08d3860d-5465-4128-9edc-595b4c5c7672)

## ContoursDefiner 
ContoursDefiner is a class that extracts contours from the table image. The contours are extracted as the ndarray. This class also removes the redundant part of the table (in the current approach only rectangular table content is processed because the below part is commonly a table summarization, which right now is not processed). 

Using the cv2 library horizontal and vertical lines are extracted:

`contours, _ = cv2.findContours(table_contours_image, cv2.RETR_TREE, cv2.CHAIN_APPROX_SIMPLE)`

Besides calculating the contours, ContoursDefiner class also calculates fixed contours, so that every cell is a rectangle. Each horizontal and vertical line is separated, and then:
1. For horizontal lines mean y coordinate is calculated
2. For vertical lines mean x coordinate is calculated

### Example with image

1. Extracted contours:

![4 Original contours](https://github.com/AdrianC2000/InvoiceScannerApp/assets/56027544/07a0b176-7a1c-40dd-936b-2a999e4e8b18)

2. Fixed contours (with redundant table's part removed):

![5 Fixed contours](https://github.com/AdrianC2000/InvoiceScannerApp/assets/56027544/52f36f97-4030-4929-ac3c-672f23103565)
