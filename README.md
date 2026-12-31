<div align="center">

<img src="mascot.png" width="140" alt="말랑PDF의 웃는 서류 마스코트" />

# 말랑PDF

### 아이폰 사진 그대로 쏙, 흩어진 사진은 PDF 한 파일로 📎

설치 필요 없음 · 완전 무료 · Windows 10/11

**[⬇️ 말랑PDF 다운로드](https://github.com/SaintEvilKim/mallang-pdf/releases/latest/download/mallang-pdf.zip)**

**백신 확인 중입니다.** 2026년 12월 31일 바이러스토탈 검사에서 결과를 낸 백신 61개 중 3개(Microsoft, Cylance, APEX)가 말랑PDF 실행 파일을 악성으로 표시했습니다.<br>
잘못 잡은 것인지 확인하고 있으니, 검사 결과를 보고 받을지 정해 주세요. 결과가 나오면 이곳에 적고, 필요하면 고친 버전으로 바꾸겠습니다. [검사 결과](https://www.virustotal.com/gui/file/689e4355f3bbfb075af9680bd6511bc1b9ddf9411e419c714f0b56d12f322c4e)

**Antivirus check in progress.** On December 31, 2026, 3 of the 61 antivirus engines that returned a result on VirusTotal (Microsoft, Cylance, APEX) flagged the Mallang PDF executable as malicious.<br>
We are checking whether this is a false positive. Please look at the scan result before deciding to download. We will post the outcome here and replace the file if needed. [Scan result](https://www.virustotal.com/gui/file/689e4355f3bbfb075af9680bd6511bc1b9ddf9411e419c714f0b56d12f322c4e)

<img src="app.png" width="450" alt="사진을 추가한 말랑PDF 화면" />

</div>

## 이게 뭐예요?

아이폰 HEIC부터 스캔한 JPG까지, 흩어진 사진을 **한 장에 한 쪽씩 PDF 하나**로 묶어 주는 윈도우 프로그램이에요.

- **사진을 끌어다 놓으면 순서대로** · 파일 이름을 1, 2, 10 순으로 정렬해요. 둥근 미리보기를 보면서 순서를 바꾸거나 뺄 수 있어요.
- **원본 크기 또는 A4** · A4는 사진 방향에 맞춰 가로와 세로를 고르고, 비율을 유지해 가운데에 놓아요.
- **사진의 색과 방향을 살려서** · 회전 정보를 반영하고 아이폰 사진의 색 프로필을 유지해요. 재압축이 필요 없는 JPG·PNG는 원본 이미지 데이터를 그대로 넣고, 투명 PNG는 흰 배경에 놓아요.

지원 형식은 JPG, JPEG, PNG, BMP, GIF(첫 장면), TIF·TIFF(첫 쪽), WebP, HEIC·HEIF예요.

## 쓰는 법

1. 압축을 풀고 **말랑PDF** 폴더 안의 **말랑PDF.exe**를 실행해요.
2. 사진을 끌어다 놓거나 **＋ 사진 넣기**를 눌러요. 순서를 바꾸고 싶으면 사진을 선택한 뒤 **위로** 또는 **아래로**를 눌러요.
3. **원본 크기** 또는 **A4에 맞춤**을 고르고 **PDF 만들기 ♥**를 눌러 저장해요.

## 다운로드할 때 참고하세요

- 설치 없이 압축만 풀면 바로 쓸 수 있어요. ZIP 크기는 약 33.8 MB예요.
- 변환은 내 컴퓨터에서 진행돼요. 인터넷 연결, 데이터 수집, 광고가 없어요.

## 왜 만들었나요?

아이폰으로 찍은 서류나 영수증을 보내려는데 사진은 여러 장이고, 제출할 파일은 PDF 하나여야 할 때가 있어요. HEIC 사진을 따로 바꾸는 수고 없이 사진을 한 번에 넣고, 보이는 순서대로 묶으려고 만들었어요.

> 🔧 **기계쟁이의 AI 성장기**

## 만든 방식

Python으로 만들고 img2pdf와 Pillow로 PDF에 사진을 넣어요. pi-heif로 HEIC을 읽고, CustomTkinter로 파스텔 화면을 꾸몄어요. 한글 글꼴 주아와 고운돋움은 SIL Open Font License 1.1로 제공되며, 실행 폴더는 PyInstaller로 묶었어요.

## 저작권 · 라이선스

**저작권 © 2026 Jihyun Kim (김지현). 모든 권리 보유.**

프로그램은 개인 용도는 물론 회사 업무에도 무료로 사용할 수 있습니다. 저작권자의 사전 서면 동의 없이 프로그램을 복제, 재배포, 재업로드, 판매, 수정하거나 마스코트, 아이콘, 디자인, 문구를 가져다 쓰는 것은 금지합니다.

포함된 제3자 오픈소스 구성요소에는 각자의 라이선스가 적용됩니다. 자세한 내용과 이용 허락 문의는 아래를 참고하세요.

[말랑PDF 라이선스](LICENSE) · [제3자 고지](THIRD_PARTY_NOTICES.md) · [GitHub @SaintEvilKim](https://github.com/SaintEvilKim)
