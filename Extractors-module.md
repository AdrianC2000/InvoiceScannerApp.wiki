Extractors module consists of 2 extractors:
1. **KeyDataExtractor**- class for extracting key data, like currency, invoice ID, buyer and seller info etc
2. **TableExtractor**- class for table extraction from the invoice

## KeyDataExtractor
KeyDataExtractor module consists of 3 extractors:
1. **BlocksExtractor**- class for extracting blocks of texts 
2. **KeyValuesExtractor**- class for extracting key values - invoice number, currency, and listing date
3. **PersonValuesExtractor**- class for extracting person values - name, address, and NIP number

### BlocksExtractor
Using page.blocks annotation supplied by Google Vision OCR API blocks of text are extracted, and then for each block:
* rows are extracted - each row is assigned its text and its position 
* position is calculated
So the class produces a BlockPosition object with block rows and position.

### KeyValuesExtractor

### PersonValuesExtractor

## TableExtractor
The table extractor is much simpler. Currently, the application only supports reading contoured tables - borderless tables are not supported. 
Because of that, table extraction is a simple task - using the cv2 library morphological closure is applied, and after that, the outer contours of each element with borders are found:
``` 
# Morphological closure
close = cv2.morphologyEx(255 - thr, cv2.MORPH_CLOSE, cv2.getStructuringElement(cv2.MORPH_ELLIPSE, (3, 3)))
# Finding outer contours
contours, _ = cv2.findContours(close, cv2.RETR_EXTERNAL, cv2.CHAIN_APPROX_NONE)
```
Then, the biggest contoured object is classified as a table - this approach is far from perfect and will be reconsidered with the attempt to handle borderless tables. 