# MP3 decoder dependencies

This directory contains native Windows x64 extensions from official PyPI wheels:

- miniaudio 1.71, by Irmen de Jong (MIT): https://pypi.org/project/miniaudio/1.71/
- miniaudio C / dr_mp3, by David Reid (public domain or MIT, distributed here under the public-domain option): https://github.com/mackron/miniaudio
- CFFI 2.1.1 (MIT): https://pypi.org/project/cffi/2.1.1/

The bundled `.pyd` files are CPython 3.11 and 3.12 / Windows x64 binaries from
those wheels, unchanged. License texts are included beside this notice.
`__init__.py` uses only MP3 decoding; no audio devices or network are initialized.
The user does not need pip, ffmpeg, or an external conversion service.
Windows native extension loading was not executable in the Linux development
session. The same dr_mp3 streaming calls were tested with miniaudio 1.71 on Linux.
