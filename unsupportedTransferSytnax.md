Cornerstone supports most but not all transfer syntaxes.  The list of supported transfer syntaxes can be found [here](https://github.com/chafey/cornerstoneWADOImageLoader/blob/master/docs/TransferSyntaxes.md).  If you attempt to load an image with an unsupported transfer syntax, you should see a message in your web browser debugger console like this:

Image cannot be decoded due to Unsupported transfer syntax 1.2.3.4...

If you get such an error for JPEG2000, you probably forgot to load the JPEG2000 javascript decoder since this is not included and must be loaded separately.