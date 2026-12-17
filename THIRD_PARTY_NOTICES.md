# 말랑PDF 제3자 구성요소 고지

말랑PDF는 아래의 제3자 구성요소를 사용합니다. 각 구성요소에는 자체 라이선스와
저작권 고지가 적용됩니다. 별도 표기가 없는 실행 구성요소 경로는
`말랑PDF/_internal/`을 기준으로 합니다. PYZ는 실행 파일 내부의 Python 모듈
아카이브입니다. 원문 파일은 이 문서와 함께 제공하는 배포 ZIP 기준입니다.

## LGPL 구성요소 교체

1. 압축을 모두 푼 뒤 말랑PDF를 종료하고 교체할 파일의 사본을 보관합니다.
2. **img2pdf 0.6.3**은 `말랑PDF/_internal/img2pdf.py`로 들어 있습니다.
   Python 3.12와 현재 호출 API를 지원하는 수정본으로 같은 이름의 파일을 교체합니다.
   이 ZIP에 포함된 그 파일이 배포본의 img2pdf 원본 소스입니다.
   [업스트림 및 릴리스 소스](https://pypi.org/project/img2pdf/0.6.3/#files)
3. **libheif 1.23.0**과 **libde265 1.1.1**의 Windows x64 DLL은
   `말랑PDF/_internal/libheif-75127e764628a95f6db9f5070bfc87cb.dll`과
   `말랑PDF/_internal/libde265-0-aa0625e0aec56a9d4310a2447674dd8a.dll`입니다.
   대체 DLL을 현재 배포본의 파일명으로 복사합니다. 기존과 같은 Windows x64
   아키텍처, ABI, 필요한 내보내기 기호를 사용해야 합니다. libheif를 교체할 때는
   libheif와 libde265의 호환성 및 DLL 종속 이름을 함께 확인합니다.
4. 말랑PDF를 다시 실행해 HEIC를 열고 PDF로 저장해 봅니다. 문제가 생기면 사본을
   같은 위치에 복원합니다.

HEIC 휠은 [pi-heif 1.4.0 Windows x64 CPython 3.12](https://pypi.org/project/pi-heif/1.4.0/#files)입니다.
휠에 동봉된 고지의 라이브러리 소스 링크는 예전 버전을 가리킵니다. 실제 배포 DLL의
버전은 런타임 보고를 따릅니다. 해당 버전의 원본 소스와 라이선스는 아래에 있습니다.

- [libheif 1.23.0 소스](https://github.com/strukturag/libheif/tree/v1.23.0)
- [libde265 1.1.1 소스](https://github.com/strukturag/libde265/tree/v1.1.1)
- [pi-heif 1.4.0 sdist 및 빌드 입력](https://pypi.org/project/pi-heif/1.4.0/#files)
- [pikepdf 10.18.4 소스(MPL-2.0)](https://pypi.org/project/pikepdf/10.18.4/#files)

## 포함 구성요소와 라이선스 원문

| 구성요소 | 버전 | 라이선스 | 포함 위치 | 고지 여부·원문 위치 |
| --- | --- | --- | --- | --- |
| customtkinter | 6.0.0 | MIT · 메타데이터에는 CC0 1.0 표기도 있음 | PYZ, `customtkinter/` | `third-party-licenses/customtkinter/` 원문 |
| darkdetect | 0.8.0 | BSD-3-Clause | PYZ | `third-party-licenses/darkdetect/` 원문 |
| tkinterdnd2 | 0.7.0 | MIT | PYZ, `tkinterdnd2/` | `third-party-licenses/tkinterdnd2/` 원문 |
| pi-heif | 1.4.0 | BSD-3-Clause (Python/C 래퍼), 휠 번들 고지는 LGPL-3.0 | PYZ, `_pi_heif*.pyd` | `third-party-licenses/pi-heif/` 원문 |
| img2pdf | 0.6.3 | LGPL-3.0-or-later | `img2pdf.py` | `third-party-licenses/img2pdf/` 원문 |
| Pillow | 13.0.0 | MIT-CMU | PYZ, `PIL/*.pyd` | `third-party-licenses/Pillow/` 원문 |
| pikepdf | 10.18.4 | MPL-2.0 | PYZ, `pikepdf/_core*.pyd` | `third-party-licenses/pikepdf/` 원문 |
| lxml | 6.1.1 | BSD-3-Clause | PYZ, `lxml/*.pyd` | `third-party-licenses/lxml/` 원문 |
| lxml_html_clean | 0.4.5 | BSD-3-Clause | PYZ | `third-party-licenses/lxml_html_clean/` 원문 |
| packaging | 26.3 | Apache-2.0 OR BSD-2-Clause | PYZ | `third-party-licenses/packaging/` 원문 |
| typing_extensions | 4.16.0 | PSF-2.0 | PYZ | `third-party-licenses/typing_extensions/` 원문 |
| python-dateutil | 2.9.0.post0 | Apache-2.0 OR BSD-3-Clause | PYZ, `dateutil/` | `third-party-licenses/python-dateutil/` 원문 |
| six | 1.17.0 | MIT | PYZ | `third-party-licenses/six/` 원문 |
| olefile | 0.47 | BSD-2-Clause | PYZ | `third-party-licenses/olefile/` 원문 |
| PyInstaller | 6.22.3 | GPL-2.0-or-later with Bootloader Exception · Apache-2.0 (런타임 훅) | EXE 부트로더·런타임 훅 | `third-party-licenses/PyInstaller/` 원문 |
| CPython | 3.12.10 | PSF-2.0 및 동봉된 파생 저작물 고지 | `python312.dll`, 표준 확장, PYZ, `base_library.zip` | `third-party-licenses/Python.txt` |
| tkdnd | 2.10.3 | BSD 계열 tkdnd license.terms | `tkinterdnd2/tkdnd/win-x64/` | `third-party-licenses/TkDND.txt` |
| Tcl | 8.6.15 | Tcl/Tk license.terms | `tcl86t.dll`, `_tcl_data/`, `tcl8/` | `third-party-licenses/Tcl.txt` |
| Tk | 8.6.15 | Tcl/Tk license.terms | `tk86t.dll`, `_tk_data/`, `_tkinter.pyd` | `third-party-licenses/Tk.txt` |
| libheif | 1.23.0 | LGPL-3.0 | `libheif-*.dll` | `third-party-licenses/libheif-LGPL-3.0.txt` |
| libde265 | 1.1.1 | LGPL-3.0 | `libde265-*.dll` | `third-party-licenses/libde265-LGPL-3.0.txt` |
| GCC 런타임 (libgcc·libstdc++) | 미확정 | GPL-3.0-or-later with GCC Runtime Library Exception 3.1 | `libgcc_s_seh-1-*.dll`, `libstdc++-6-*.dll` | `third-party-licenses/GCC-Runtime-Library-Exception.txt` 및 `GPL-3.0.txt` |
| MinGW-w64 winpthreads | 미확정 | MIT 및 BSD 계열 (동봉 COPYING) | `libwinpthread-1-*.dll` | `third-party-licenses/winpthreads.txt` |
| OpenSSL (CPython) | 3.0.16 | Apache-2.0 | `libssl-3.dll`, `libcrypto-3.dll` | `third-party-licenses/OpenSSL.txt` |
| libffi | 3.4.4 | MIT | `libffi-8.dll` | `third-party-licenses/libffi.txt` |
| zlib (Python 및 별도 DLL) | Python 1.3.1, DLL 세부 빌드 미확정 | Zlib | `python312.dll`, `zlib1.dll` | `third-party-licenses/Zlib.txt` |
| bzip2 | 1.0.8 | bzip2-1.0.6 | `_bz2.pyd` | `third-party-licenses/bzip2.txt` |
| XZ Utils liblzma (CPython) | 5.2.5 | Public domain (liblzma) | `_lzma.pyd` | `third-party-licenses/Xz.txt` |
| Expat | 2.7.1 | MIT | `pyexpat.pyd`, `_elementtree.pyd` | `third-party-licenses/Expat.txt` |
| libjpeg-turbo (Pillow) | 3.2.0 | IJG AND BSD-3-Clause AND Zlib | `PIL/_imaging*.pyd` | `third-party-licenses/Pillow/licenses/LICENSE` 원문 |
| Brotli · HarfBuzz · libpng | 1.2.0 · 14.5.0 · 1.6.58, 링크별 세부 미확정 | MIT · Old MIT · Libpng | Pillow Windows 휠 고지의 하위 구성 | `third-party-licenses/Pillow/licenses/LICENSE` 원문 |
| FreeType | 2.14.3 | FTL (이중 라이선스 중 FTL 적용) | `PIL/_imagingft*.pyd` | `third-party-licenses/Pillow/licenses/LICENSE` 원문 |
| Little CMS | 2.19 (고지 2.19.1) | MIT | `PIL/_imagingcms*.pyd` | `third-party-licenses/Pillow/licenses/LICENSE` 원문 |
| libavif | 1.4.2 | BSD-2-Clause 및 하위 코드 고지 | `PIL/_avif*.pyd` | `third-party-licenses/Pillow/licenses/LICENSE` 원문 |
| libwebp | 1.6.0 | BSD-3-Clause | `PIL/_webp*.pyd` | `third-party-licenses/Pillow/licenses/LICENSE` 원문 |
| OpenJPEG · LibTIFF | 2.5.4 · 4.7.2 | BSD-2-Clause 계열 · libtiff | `PIL/_imaging*.pyd` | `third-party-licenses/Pillow/licenses/LICENSE` 원문 |
| zlib-ng · liblzma (Pillow) | 2.3.3 · 5.8.4 (고지) | Zlib · 0BSD (liblzma) | `PIL/_imaging*.pyd` 및 Pillow 휠 고지 | `third-party-licenses/Pillow/licenses/LICENSE` 원문 |
| qpdf | 12.4.2 | Apache-2.0 | `pikepdf.libs/qpdf30-*.dll` | `third-party-licenses/pikepdf/licenses/third-party-licenses/qpdf.txt` |
| OpenSSL · zlib · libjpeg-turbo (qpdf) | 정적 구성의 버전 미확정 | Apache-2.0 · Zlib · IJG/BSD/Zlib | `pikepdf.libs/qpdf30-*.dll` | `third-party-licenses/pikepdf/licenses/third-party-licenses/` 원문 |
| Microsoft Visual C++ Runtime · Windows CRT | 14.42.34438.0 (vcruntime140), 14.51.36247.0 (msvcp140), 10.0.19041.1 (ucrtbase) | Microsoft Distributable Code terms | `VCRUNTIME140*.dll`, `pikepdf.libs/msvcp140-*.dll`, `ucrtbase.dll`, `api-ms-win-*.dll` | `third-party-licenses/pikepdf/licenses/third-party-licenses/microsoft-visual-cpp-runtime.txt` 및 [Visual Studio 재배포 목록](https://learn.microsoft.com/en-us/visualstudio/releases/2022/redistribution) |
| libxml2 · libxslt | 2.11.9 · 1.1.45 | MIT 계열 | `lxml/etree*.pyd` | `third-party-licenses/libxml2.txt`, `libxslt.txt` |
| lxml ElementTree·ISO Schematron 리소스 | lxml 6.1.1 동봉본 | ElementTree Python 계열 라이선스 및 ISO·MIT/BSD 계열 스키마 고지 | `lxml/_elementpath*.pyd`, `lxml/isoschematron/resources/` | `third-party-licenses/lxml/licenses/LICENSES.txt` 및 동봉 RNG·XSL 머리말 |
| Jua | 1.001 | OFL-1.1 | `assets/fonts/Jua-Regular.ttf` | `글꼴_라이선스/OFL_Jua.txt` |
| Gowun Dodum | 2.000 | OFL-1.1 | `assets/fonts/GowunDodum-Regular.ttf` | `글꼴_라이선스/OFL_GowunDodum.txt` |
| Roboto Regular·Medium | 2.137 (2017) | Apache-2.0, © 2011 Google Inc. | `customtkinter/assets/fonts/Roboto/` | `글꼴_라이선스/Roboto-Apache-2.0.txt` |
| CustomTkinter Shapes Font | 0.001 | CustomTkinter 패키지 MIT 고지 참조, 글꼴 별도 표기 미확정 | `customtkinter/assets/fonts/CustomTkinter_shapes_font.otf` | `글꼴_라이선스/CustomTkinter-Shapes.txt` |

customtkinter 6.0.0 동봉 MIT 원문을 아래에 싣습니다. 메타데이터에는 CC0 1.0 표기도 있음.

```text
MIT License

Copyright (c) 2023 Tom Schimansky

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```
