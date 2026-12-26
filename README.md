# VEAN — LUNER / WHAT'S ON MY PHONE?

2026년 11월 19일 목요일 17:42를 기준으로 구성한 가상의 캐릭터 휴대폰 콘텐츠.
채영이 확정한 루너의 설정·대화·메모·사진을 반영했다.

## GitHub Pages에 올리기
1. ZIP 압축을 풀고 `index.html`과 `assets/`를 새 GitHub 저장소의 같은 최상위 경로에 올린다. (예: `vean-luner-phone`)
2. Settings → Pages → Build and deployment에서 Deploy from a branch를 선택하고 기본 브랜치의 /(root)를 지정한다.
3. Pages의 공개 주소를 캐릭터 소개 HTML에 연결한다.

사진과 배경화면은 웹 최적화 WEBP 파일이며 원본 사진의 시각적 색감은 별도로 보정하지 않았다. 기존 VEAN 라비 페이지의 멤버 프로필 이미지를 재사용했다. 이미지 메타데이터는 제거했다.

## 음원
음악 앱의 곡 목록은 캐릭터의 감상 기록이며, 보호되는 발매곡이나 앨범 아트는 파일에 포함하지 않았다. 플레이리스트/최근 재생 커버에는 사용자 제공 사진을 사용했다. 곡 정보 화면의 외부 링크는 YouTube Music 검색으로 이동한다.

STUDIO의 〈별의 선율〉 최종 음원은 아직 공개하지 않았다. 사용자가 공개할 최종 음원으로 확정한 MP3를 받으면 `assets/audio/star-melody.mp3`로 추가하고 `index.html` 안의 `PUBLIC_STAR_MELODY_SRC` 값을 `'assets/audio/star-melody.mp3'`로 바꾸면 재생 버튼이 표시된다. 다른 프로젝트와 음성 메모의 파형·파일명은 세계관용 기록이다.

가상의 날짜·시간·날씨·채팅 기록이며 실제 사용자 휴대폰 데이터가 아니다.
카메라, 전화, YouTube는 홈 화면에 표시하되 사적인 콘텐츠는 노출하지 않는다.
시계는 현재 가상 시점과 KST를 표시하고, 파일은 STUDIO로 연결된다.
