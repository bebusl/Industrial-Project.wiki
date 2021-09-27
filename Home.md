Welcome to the Industrial-Project wiki!

## commit convention
커밋 시 커밋 메시지는 아래 내용과 같이 작성해주세요
1. 커밋헤더 : [Tag]: [커밋내용](#issue number)
  - 관련 이슈가 있는 경우 issue number달아줄 것.
2. 커밋 본문 : 헤더와 한줄 띄어서 구분. 상세한 내용 작성

|      TAG  |  설명   |
|--------|---------------|
| Feat |     새로운 기능을 추가한 경우      |
|      Fix   |       버그를 고친 경우     |
|   Design     |    CSS 등 사용자 UI 디자인 변경        |
|   !BREAKINGCHANGE     |    커다란 API변경의 경우        |
|   !HOTFIX     |    급하게 치명적인 버그 고쳐야하는 경우        |
|   Style     |      코드 포맷 변경, 세미 콜론 누락, 코드 수정이 없는 경우 |
|   Refactor     |    프로덕션 코드 리팩토링    |
|   Comment     |       필요한 주석 추가 및 변경     |
|   Docs     |      문서 수정  |
| Test | 테스트 추가, 테스트 리팩토링|
|Chore | 빌드 태스크 업데이트 or 패키지 매니저 설정|
|Rename | 파일/폴더명 수정 |
|Remove |파일 삭제만 |