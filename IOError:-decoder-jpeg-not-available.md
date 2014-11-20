´´´ File "/usr/local/lib/python2.7/dist-packages/PIL/Image.py", line 415, in _getdecoder
    raise IOError("decoder %s not available" % decoder_name)
IOError: decoder jpeg not available
´´´

***

http://stackoverflow.com/questions/8915296/python-image-library-fails-with-message-decoder-jpeg-not-available-pil



***

`# install libjpeg-dev with apt`
`sudo apt-get install libjpeg-dev`

`# reinstall pillow`
`pip install -I pillow`