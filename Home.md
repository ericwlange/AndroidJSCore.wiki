## Slated for 3.1.0

- Upgrade to [JavaScriptCore in WebKitGTK 2.13+](https://webkitgtk.org/2016/07/27/webkitgtk2.13.4-released.html), includes support for ECMA6
- Extend more prototype functions for typed arrays (as supported in WebKitGTK 2.13+)
- Enable ability to extract Java `ByteBuffer` from JavaScript `ArrayBuffer` for faster Java<->JavaScript data transfer
- Allow creating a JavaScript `ArrayBuffer` from an existing Java `ByteBuffer` to enable DMA to things like the GPU
