Purpose of Column seperator module is to create a list of Column objects based on the table image

## ColumnsSeparator
1. Class receives a table image, that was previously extracted
2. Image is processed:
   1. Table image is transformed into the binary image
   2. Using [ImageRotator](https://github.com/AdrianC2000/InvoiceScannerApp/wiki/Column-seperator-module/_edit#imagerotator) class binary image skew angle is calculated and fixed
3. Using [ContourDefiner](https://github.com/AdrianC2000/InvoiceScannerApp/wiki/Column-seperator-module/_edit#contourdefiner) class:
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

## ContourDefiner 
