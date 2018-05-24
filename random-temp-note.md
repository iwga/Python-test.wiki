### apply a function to element of list
```python
map(str.strip, 'a, b'.split(','))
```

### whenever pass value of dictionary, muse use deep copy because dict is mutable.
see this example here: https://www.peterbe.com/plog/be-careful-with-using-dict-to-create-a-copy

```python
import copy
    first = {'key': ['value']}
    second1 = first.copy()
    second2 = dict(first)
    second3 = copy.deepcopy(first)
    
    second1['key'] is first['key']
    second2['key'] is first['key']
    second3['key'] is first['key']

    second1['key'].append('1')
    second2['key'].append('2')
    second3['key'].append('3')

    (second1['key'],
    second2['key'],
    second3['key'],
    first['key'])
```


### add a topic
```python
import sys
```

### extract from pdf
http://euske.github.io/pdfminer/index.html
http://stanford.edu/~mgorkove/cgi-bin/rpython_tutorials/Using%20Python%20to%20Convert%20PDFs%20to%20Text%20Files.php
https://www.binpress.com/tutorial/manipulating-pdfs-with-python/167
https://github.com/timClicks/slate
https://pythonhosted.org/PyPDF2/
http://stanford.edu/~mgorkove/cgi-bin/rpython_tutorials/tutorials.php

http://www.xpdfreader.com/
and patches to remove pdf protection: https://www.cs.cmu.edu/~dst/Adobe/Gallery/


```python
import pyPdf
pyPdf.PdfFileReader()
pyPdf.PdfFileWriter()

from pdfminer.pdfinterp import PDFResourceManager, PDFPageInterpreter
from pdfminer.converter import TextConverter
from pdfminer.layout import LAParams
from pdfminer.pdfpage import PDFPage
def convert_pdf_to_txt(path):
    rsrcmgr = PDFResourceManager()
    retstr = StringIO()
    codec = 'utf-8'
    laparams = LAParams()
    device = TextConverter(rsrcmgr, retstr, codec=codec, laparams=laparams)
    fp = file(path, 'rb')
    interpreter = PDFPageInterpreter(rsrcmgr, device)
    password = ""
    maxpages = 0
    caching = True
    pagenos=set()
    fstr = ''
    for page in PDFPage.get_pages(fp, pagenos, maxpages=maxpages,    password=password,caching=caching, check_extractable=True):
        interpreter.process_page(page)
 
        str = retstr.getvalue()
        fstr += str
 
    fp.close()
    device.close()
    retstr.close()
    return fstr

# Extracts JPGs from a PDF. Inspired by this StackOverflow post:
# https://stackoverflow.com/questions/2693820/extract-images-from-pdf-without-resampling-in-python

 
import sys
 
with open(sys.argv[1],"rb") as file:
    file.seek(0)
    pdf = file.read()
 
startmark = b"\xff\xd8"
startfix = 0
endmark = b"\xff\xd9"
endfix = 2
i = 0
 
njpg = 0
while True:
    istream = pdf.find(b"stream", i)
    if istream < 0:
        break
    istart = pdf.find(startmark, istream, istream + 20)
    if istart < 0:
        i = istream + 20
        continue
    iend = pdf.find(b"endstream", istart)
    if iend < 0:
        raise Exception("Didn't find end of stream!")
    iend = pdf.find(endmark, iend - 20)
    if iend < 0:
        raise Exception("Didn't find end of JPG!")
 
    istart += startfix
    iend += endfix
    print("JPG %d from %d to %d" % (njpg, istart, iend))
    jpg = pdf[istart:iend]
    with open("jpg%d.jpg" % njpg, "wb") as jpgfile:
        jpgfile.write(jpg)
 
    njpg += 1
    i = iend



```

# How to add external folder to python's site-packages?
put a xxx.pth file under \site-packages\. Put external folder path in xxx.pth file.

